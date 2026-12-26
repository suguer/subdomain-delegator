# 用 test.cn 走一遍：两种子域管理方式

## 人和两种凭据

v1 中 A、B、C 各是一个登录 user，也各自对应一个个人 tenant；tenant 是个人空间，不是公司组织。A 的 tenant 拥有 `test.cn`；B/C 不加入 A 的 tenant，而是通过 grant 获得各自子树的管理权。

- **平台 API key**：证明调用平台 API 的人是谁，并受平台 grant 限制。B 的平台 API key 不会直接登录阿里云。
- **DNS provider 凭据**：让平台服务器替用户调用阿里云、Cloudflare、DNSPod 等外部 DNS API。它跟着 domain 或 child delegation 绑定，不给被授权人看明文。

## A 先接入主域

A 登录平台，添加自己的阿里云 DNS connection，平台验证能管理 `test.cn` 后加密保存；然后把 `test.cn` 添加为自己 tenant 的根域。A 的阿里云凭据是以后管理父 zone 的凭据。

A 建两条 grant：`ai.test.cn → B`、`auto.test.cn → C`。每条 grant 都要选择发布模式，所以可以一条用 direct、另一条用 ns delegation。

## 模式一：direct，子记录仍在 A 的 DNS 平台

假设 `ai.test.cn` 选 `direct`：

1. 不改 `test.cn` 的 NS。
2. B 登录平台或用 B 自己的平台 API key 请求创建 `www.ai.test.cn A 192.0.2.10`。
3. 平台检查 B 是否仍持有 `ai.test.cn` grant；通过后，服务器使用 A 绑定的阿里云 connection，在原来的 `test.cn` zone 写入这条记录。
4. 记录继续由阿里云权威 DNS 回答。阿里云看到的调用身份是 A，不会知道是 B 通过平台提交的。

| 谁 | direct 模式能做什么 | 实际用于 DNS 的凭据 |
|---|---|---|
| A | 管 `test.cn` apex 和未授权子树；管理/撤销 grant；不能经平台绕过 grant 改 `ai.test.cn` | A 的阿里云 connection |
| B | 只管 `ai.test.cn` 及其后代 | 请求身份是 B 的平台登录/API key；DNS 调用用 A 的阿里云 connection |
| C | 只管 `auto.test.cn` 及其后代（如果该 grant 也选 direct） | 请求身份是 C 的平台登录/API key；DNS 调用用 A 的阿里云 connection |

**特点：**简单，不改 NS；应用层隔离依赖平台。B/C 不需要自己的 provider key 来改 A 授出的 direct 子树。A 若直接绕过平台登录阿里云，阿里云仍允许 A 改任何记录，这是 direct 模式的边界。

## 模式二：ns delegation，子区交给 B/C 自己的 DNS 平台

这里文档默认把“自己的解析平台”解释为 **B/C 自己的外部 DNS provider 账号**，例如 B 的 Cloudflare、C 的 DNSPod；不是本平台自建的权威 DNS。这个解释是待确认、可推翻假设。

假设 `auto.test.cn` 选 `ns_delegation`：

1. C 在平台绑定自己的 DNS provider connection。平台验证 C 的凭据能在该 provider 创建/管理 `auto.test.cn` child zone，并从 provider 取得 NS targets。
2. 平台将已有 `auto.test.cn` 记录复制/核对到 C 的 child zone。发现冲突时暂停，不会直接覆盖。
3. 平台使用 **A 的阿里云凭据**，在父区 `test.cn` 创建 `auto.test.cn NS <C provider 给出的 nameservers>`。所以，父区 NS 记录由 A 的阿里云账号创建；不是 C 的凭据写父区。
4. 如果启用 DNSSEC，C 的 child zone/provider 提供 DS，平台仍用 **A 的阿里云凭据**在父区写 DS；v1 默认 DNSSEC 关闭。NS 在 `auto.test.cn` 子区内部时，还要处理父区要求的 glue。
5. 观察父区 NS/DS 和 child authority 查询结果；等 NS TTL（规划默认 300 秒，实际以 provider 为准）并验证后，才把 grant 标为稳定 ns 模式。
6. C 登录平台或用 C 的平台 API key 管 `api.auto.test.cn`。平台通过 grant 后，用 **C 自己的 DNS provider connection** 写 C 的 child zone。A 的 connection 只管父区委派记录。

| 谁 | ns 模式能做什么 | 实际用于 DNS 的凭据 |
|---|---|---|
| A | 管 `test.cn` 和 `auto.test.cn` 的父区 NS/DS 委派；暂停/撤销 grant | A 的阿里云 connection 写父区 NS/DS |
| C | 管被授权的 `auto.test.cn` child zone 记录 | C 的平台 API key 认证平台；C 自己的 provider connection 写 child zone |
| B | 若自己的 `ai.test.cn` grant 选 direct，就按上节方式管理；若选 ns，则按同样流程绑定 B provider | 由每条 grant 的模式决定 |

**特点：**子区数据落在 C 自己的 DNS provider，DNS 权威边界更清楚；需要 A 和 C 两边的凭据与 provider 都支持 zone/NS 操作。A 的 NS 改动会经历 DNS 缓存传播，所以切换不能立即完成。因为 child zone 属于 C 的 provider 账号，C 也能绕过本平台直接登录该 DNS 平台改记录；平台只能限制经本平台 UI/API 发出的操作。撤销后旧 NS 缓存窗口内，部分解析器仍可能看到 C provider 的回答。

## 两种模式怎么切换

- **direct → ns：**先用 B/C provider 建 child zone、拷贝并核对记录，再用 A provider 加父区 NS（获准启用时加 DS），等 TTL 并验证委派生效。切换成功前保留 direct 路径；失败可回滚。确认 child authority 生效后再清理父区 shadow records。
- **ns → direct：**先从 B/C child zone 把记录同步到 A 的父 zone并确认一致；DNSSEC 开启时先用 A provider 删除 DS、等 DS TTL，再删 NS、等 NS TTL；复查后再把 grant 标为 direct。等待期间两边记录要保持一致。
- **撤销 direct grant：**B/C 的平台写权立即停；已发布记录留在 A 的父 zone，默认归 A 管理。
- **撤销 ns grant：**B/C 经平台的写权立即停；平台先将 child records 回迁到 A 的父 zone并验证；DNSSEC 开启时先用 A 凭据清 DS、等 DS TTL，再清 NS、等 NS TTL 后完成撤销。B/C 的 provider child zone 默认保留但解绑；物理删除要 A 再确认。

NS TTL 是递归 DNS 缓存更新的等待因素。切换/撤销时不能只删除数据库 grant 或 NS 行就说完成；要保留旧服务路径到 TTL 窗口结束、查询验证通过。DNSSEC 若开启，还必须让 DS 与 child zone 签名状态一致，否则验证型解析器可能返回失败。

## 默认假设清单

- ns delegation 指向 grantee B/C 自己的外部 provider account/zone；不是平台自建权威 DNS。
- direct 使用 A 的 connection 写父 zone；ns 用 B/C connection 写 child zone、A connection 写父区 NS/DS。
- 两种模式都按 grant 配置并可异步切换；NS TTL 默认 300 秒，DNSSEC 默认关闭。
- ns 撤销先回迁数据、后删 NS/DS，B/C child zone 默认不物理删除。

这些是文档默认值，主人可推翻。Go 1.26、SQLite 和 v1 user/tenant 一对一个人空间关系保持不变。

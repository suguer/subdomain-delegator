---
status: draft
---

# 子域名授权与 DNS 管理：需求规格

## 1. 目标与明确结论

让用户 A 把自己控制的主域（例：`test.cn`）接入本平台，再把 `ai.test.cn` 授权给用户 B、把 `auto.test.cn` 授权给用户 C。A 管主域及未授权子树；B/C 通过网页或 API 管理各自被授权的子树。两种入口走同一身份、授权和记录服务。

**两种模式都支持，按每条 grant 单独选择：** `direct` 继续用根域 owner A 的 provider connection 在 `test.cn` zone 写子域记录；`ns_delegation` 用 grantee B/C 自己的外部 DNS provider connection 管理子区，并由 A 的 provider connection 在父区写入/移除 NS（可选 DS）。两种模式都不要求平台自建权威 DNS。

**默认解释（待主人确认、可推翻）：**“自己的解析平台”指被授权人 B/C 自己拥有/管理的外部 DNS provider 账号和 zone，而不是本平台自建权威 DNS。B 提供子区 provider connection；A 的 connection 只负责父区 `test.cn` 的 NS/DS。若主人所指是平台自建权威 DNS，应替换该默认解释并重做凭据/运维边界。

已确认技术约束：Go 1.26 + SQLite，不引入 MySQL。

## 2. 角色、资源和授权边界

- **用户/租户**：user 是可登录的人；tenant 是该 user 的个人资源空间，不是组织。v1 严格一对一：每个 user 恰有一个 tenant，每个 tenant 恰有一个 user；一个 tenant 不能加其他 user，一个 user 不能加入其他 tenant。组织成员/RBAC 暂不做，未来需增加 membership/role 模型。
- **域名 owner**：把自己的根域接入平台并绑定 provider connection 的 tenant。例：A owns `test.cn`。
- **grant**：owner 将一个严格位于根域下的子树授予另一 tenant。例：A grants `ai.test.cn` to B。
- **platform API key**：用户调用本平台 API 的 bearer credential，只识别平台用户/限制平台权限；不是阿里云等 DNS 凭据。
- **DNS provider credential**：用户在平台保存的外部 provider 凭据，用于平台代表域名 owner 调外部 DNS API；不发给 grant recipient。
- **默认访问规则（待确认假设）**：A 可管理 `test.cn` apex 与未授予的名称；active grant 内只有 grantee B/C 可改记录。A 可管理 grant、provider 连接和撤销；grant 活跃期间 A 的普通记录写也不能绕过 grant 子树限制。撤销后子树控制权回到 A。
- 授权检查先由服务端解析已认证 actor，再加载 domain/grant/policy/provider binding；客户端不能用 tenant/domain/grant ID 扩大权限。UI 与 API 必须调用同一 application service。

## 3. 功能需求

### 3.1 用户、域名和 grant

- FR-1：注册 user 时创建唯一个人 tenant，登录后从 user 映射 tenant；所有 API key、provider connection、domain、grant 和审计事件都有 tenant 归属。客户端提供的 tenant ID 不构成身份或授权证明。
- FR-2：A 能创建根域 `test.cn`，绑定其本人有权使用的 provider connection。系统需通过 provider 返回的 zone 列表或获批的等价验证确认该 connection 可管理该 zone。
- FR-3：domain owner 能把 `ai.test.cn` 等严格位于 `test.cn` 内的子树授权给另一个有效 tenant，并为每条 grant 选择 `direct` 或 `ns_delegation`，设置/更新/暂停/恢复/撤销。v1 不允许 active subtree 重叠；切换模式是异步状态迁移，不能瞬时改字段。
- FR-4：v1 同一个 active subtree 只可授予一个 grantee tenant。拒绝跨 tenant 重叠 grant；`ai.test.cn.evil`、`badtest.cn` 等名称不能被误判为 `test.cn` 的子域。
- FR-5：A 不能在 active grant 下以 owner 身份绕过隔离改写 B/C 子树；owner 的 grant 管理操作必须单独鉴权并审计。
- FR-6：grant 撤销立即阻止 grantee 经本平台 UI/API 后续写操作。`direct` 默认保留现有 RRset 并归还 A 管理；`ns_delegation` 默认先把 B 子区记录快照/同步到 A 的父区 provider，验证后先移除 DS 并等待 DS TTL，再移除 NS 并等待 NS TTL 后完成回收。B provider zone 默认保留但解绑；物理删除必须 owner 明确确认并对账。平台不能阻止 B 直接登录其自己的 DNS provider 修改 child zone；旧 NS 缓存过期前这类外部修改仍可能被部分解析器看到。

### 3.2 用户自带 provider 凭据（BYO）

- FR-7：用户能为本人账户录入一个或多个 provider connection。每条 connection 指定 provider 类型及所需凭据；测试连接通过后才能绑定 domain。
- FR-8：完整凭据在传输中走 TLS；静态凭据以 AEAD 加密后存 SQLite，主加密密钥仅从服务外 secret 配置注入，不能存入 SQLite。密文、secret、AccessKey Secret 不得出现在普通 API 返回、日志、审计或错误中。
- FR-9：用户只能查看/验证/轮换/吊销自己的 provider connections。轮换先验证新凭据，再原子切换 active version；旧密钥按配置退役。吊销立即停止使用该 connection；绑定它的 domain 进入 provider unavailable/paused，不能静默切换到其他用户凭据。
- FR-10：DNS provider adapter registry 根据服务端保存的 provider type 实例化适配器。适配器必须验证凭据、列举/确认 zone、读取或比较目标记录、幂等 upsert/delete RRset，并声明能力/类型限制。平台不接受用户提交任意 endpoint、provider 插件代码或任意凭据引用。
- FR-11：**默认适配器顺序（待主人确认假设）**：首批 Alibaba Cloud DNS（阿里云 DNS）、Cloudflare、Tencent Cloud DNS/DNSPod；下一批候选 Huawei Cloud DNS、AWS Route 53。先按官方 API 和用户目标区覆盖面实现；每家 provider 的记录类型、TTL、批量和凭据粒度差异必须声明并测试。添加 provider 只新增适配器、凭据 schema、能力声明和 contract tests，不改授权核心。
- FR-12：[`lego` DNS provider 文档](https://go-acme.github.io/lego/dns/) 可作为多 provider registry/配置方式的参考；它面向 ACME DNS-01 challenge 的记录呈现/清理，不直接等价于本系统完整 RRset CRUD、zone 选择和 grant 权限 API。需实现本系统自己的 CRUD adapter 接口，或逐家证明封装能力满足契约。
- FR-12a：`ns_delegation` grant 必须绑定 grantee tenant 自己的 active provider connection，并在该 provider 上创建/确认精确 child zone；父区 NS/DS 只能通过 domain owner A 的 provider connection 创建、更新、删除。worker 不得混用两侧凭据。
- FR-12b：授权人和 owner 都不能任意指定 NS target/DS。NS targets 必须由 grantee provider 对 child zone 返回并验证；若启用 DNSSEC，DS 必须由 child provider/zone 生成并在父区 provider 写入。Nameserver 在子区内时还要检测 provider 对 glue 的要求。
- FR-12c：切换 `direct → ns_delegation`：先在 B provider 建 child zone，复制/对账当前 RRsets，再在 A provider 写 NS（及获批 DS），监测委派生效；至少等待父区 NS TTL 与已知缓存窗口后标记稳定。切换期间同时保留旧路径并可回滚；只有验证新权威路径后才清理父区 shadow records。
- FR-12d：切换 `ns_delegation → direct`：导出 B child zone RRsets，先通过 A provider 写入/对账父区记录，再移除 DS 并等待 DS TTL、移除 NS 并等待 NS TTL；保留 B zone 至缓存过期且解析验证完成，最后按 retention policy 解绑/可选删除。任何阶段失败都保持 `transitioning/failed` 且不报告切换成功。

### 3.3 DNS 记录与安全隔离

- FR-13：A 可管理 `test.cn` apex 及未授予子树；B 只能管理 `ai.test.cn` 及其后代；C 只能管理 `auto.test.cn` 及其后代。两模式下 API scope 不变。默认记录类型 A、AAAA、CNAME、TXT、MX、SRV、CAA；NS/DS/SOA 由 grant lifecycle service 管理，不允许 grantee 作为普通记录写入。
- FR-14：每次记录操作都先规范化 FQDN（IDNA ASCII、小写、去尾点、验证 label），再按 label 边界验证 root domain 和 actor scope。请求只能使用 grant 的相对 owner（`@` 表示 grant apex），不接受能越权的任意绝对名称。
- FR-15：**默认 policy 假设（待确认）**：TTL 60–86400 秒；每个 grant 最多 1000 个 RRset、每个 RRset 最多 20 个值；wildcard 禁用；CNAME 目标只能指向已接入的自有根域，CNAME apex 禁止；CNAME owner 与其他数据类型互斥。策略对 root owner 与 grant 可以分别配置，默认 owner 可调高自己的限制。
- FR-16：provider 侧同一 DNS zone 可能存在 A/B/C 同名或类型冲突。写入前必须读取/比较 provider 当前 RRset 与本平台记录版本；若发现平台外变更或 owner/grant 冲突，返回 conflict 并要求显式 adopt/resolve，不能盲目覆盖或删除。
- FR-17：修改/删除用 record version/ETag 条件写入；重复请求有幂等 key。provider API 超时或结果不确定时先 read-after-write 对账，再决定重试，避免重复新增或误删。
- FR-18：UI 和 API 的 create/read/update/delete/list、grant/key/connection 管理都必须调用同一授权逻辑。未经授权的查询不能泄露记录是否存在、其他租户 ID、连接信息或 provider 错误原文。

### 3.4 审计和密钥

- FR-19：平台 API key 独立于 provider credentials。API key 仅认证平台请求并受用户角色/域名/grant scope 限制；provider 凭据只供 server-side adapter 调用外部 DNS 服务。
- FR-20：平台 API key 随机签发，仅存 peppered hash，明文只在签发/轮换时返回一次；支持过期、轮换、立即吊销和 last-used。默认旧 key 与新 key 最多重叠 24 小时（待确认假设）。
- FR-21：用户 provider credential 使用独立加密/轮换生命周期；不能使用 API key hash 存储逻辑，也不能把 provider secret 返回给被授权用户。
- FR-22：审计记录 actor、tenant、domain、grant、record、动作、结果、request ID、时间和脱敏差异；记录 grant 创建/变更/撤销、凭据录入/轮换/吊销、冲突和 provider 发布。默认保留 365 天；DNS 值仅存脱敏摘要，不存来源 IP（待确认假设）。

## 4. DNS 发布模式比较

| 维度 | `direct`：调用 owner provider API | `ns_delegation`：委派到 grantee 自己的外部 provider（推荐解释，待确认） |
|---|---|---|
| `ai.test.cn` 如何生效 | A 的 provider connection 在原 `test.cn` zone 写 `ai.test.cn`/其下 RRset；不改 NS | B 在自己的 provider connection 创建/管理 `ai.test.cn` child zone；A 的 provider connection 在 `test.cn` 写 NS（DNSSEC 开启时也写 DS） |
| B/C 使用什么凭据 | B/C 的平台 login/API key 认证请求；后端用 A 的 provider credential 写记录 | B/C 的平台 login/API key 认证；后端用 B/C 自己的 provider credential 写 child zone。父区 NS/DS 仍用 A credential |
| 隔离与冲突 | 所有写入用 A credential；平台逻辑隔离并检测外部改动/冲突 | provider zone 边界更清楚；B 的 provider 账号独立，A 的账号只控制父区 delegation。B 可绕过平台直接改自己 zone，平台无法阻止 |
| 撤销 grant | 停止 B 经平台写入，现有记录留在 A zone 并归 A 管理 | 停止 B 的平台写入；先把 child RRsets 同步回 A zone，再移除 DS 并等待 DS TTL、移除 NS 并等待 NS TTL，最后解绑 B zone。不能只删 grant 行 |
| 切换成本 | 不改父区委派，切换到 NS 时需复制记录与等待传播 | 要改父区 NS/DS，涉及双边凭据、数据同步、TTL 等待和回滚；切回 direct 也要先复制 child records 到父区 |
| 适用条件 | 子域记录继续放在 owner 的 DNS provider zone，平台只做授权代调 | grantee 有自己的 provider account，并接受创建 child zone、父区 NS 改动和 TTL 切换 |

两种模式都纳入 v1 grant 的 `publish_mode`。**待确认、可推翻假设：** `ns_delegation` 的“自己的解析平台”指 B/C 自己的外部 provider account/zone；不指本平台运营的权威 DNS。模式切换使用异步迁移状态机，等 TTL/验证后才宣告 stable；具体默认 NS TTL、传播等待上限和 DNSSEC 开关见假设清单。

## 5. API 契约（v1 建议）

网页 session 与 API key 都解析成同一 `Actor{user_id,tenant_id}`；v1 通过唯一 `tenants.owner_user_id` 将 user 映射到个人 tenant。API key 属于单一 user/tenant，可以可选绑定一条 domain/grant scope，但其有效权限不得超过该 user 当前权限。所有响应使用 request ID，不回传 provider 凭据。

### 用户与 provider connection

| 方法/路径 | 用途 | 权限 |
|---|---|---|
| `POST /api/v1/provider-connections` | `{provider,display_name,credentials}` 录入并验证 | 当前用户本人 |
| `GET /api/v1/provider-connections` | 列出本人连接（仅脱敏字段） | 当前用户本人 |
| `POST /api/v1/provider-connections/{id}/validate` | 重新验证 | connection owner |
| `POST /api/v1/provider-connections/{id}/rotate` | `{credentials}` 验证后切换 | connection owner |
| `DELETE /api/v1/provider-connections/{id}` | 吊销/解绑 | connection owner；有 domain binding 时先暂停并确认迁移 |

### 根域、grant 与记录

| 方法/路径 | 用途 | 权限 |
|---|---|---|
| `POST /api/v1/domains` | `{fqdn,provider_connection_id}` 接入根域 | 本人 connection 可管理该 provider zone |
| `GET /api/v1/domains` | 列出本人 owned/granted domains | 已登录 actor |
| `POST /api/v1/domains/{id}/grants` | `{subdomain,grantee_user_id,policy}` 创建 grant | root owner |
| `PATCH /api/v1/grants/{id}` | 更新 policy/暂停/恢复 | root owner；敏感变化审计 |
| `POST /api/v1/grants/{id}/mode-transitions` | `{target_mode,grantee_provider_connection_id?,dnssec_mode?}` 请求 direct/ns 切换 | root owner；ns mode 需要 grantee connection；异步返回 transition ID |
| `GET /api/v1/grants/{id}/mode-transitions/{transition_id}` | 查看准备、NS 发布/移除、TTL 等待、验证、回滚状态 | owner 与 grantee（脱敏） |
| `DELETE /api/v1/grants/{id}` | 撤销并选择 `retain` 或显式 cleanup | root owner；ns mode 执行安全退场流程后完成 |
| `GET /api/v1/domains/{id}/records` | 列出自己当前 scope 内记录 | owner 或 grant grantee；按 scope 过滤 |
| `POST /api/v1/domains/{id}/records` | 创建 RRset | owner 或 grant grantee；owner 受 active grant 排除规则约束 |
| `PUT /api/v1/domains/{id}/records/{record_id}` | 带 `If-Match` 更新 | 同上且记录在 actor scope 内 |
| `DELETE /api/v1/domains/{id}/records/{record_id}` | 带 `If-Match` 删除 | 同上且记录在 actor scope 内 |
| `GET /api/v1/changes/{id}` | 查询 provider 同步状态 | 原操作 actor 或 domain owner |

创建 grant 后，B 的记录请求例：`POST /api/v1/domains/{test-domain-id}/records`，Bearer 为 B 的 platform API key，body `{ "owner":"www", "scope":"ai.test.cn", "type":"A", "ttl":300, "values":["192.0.2.10"] }`。实际 API 可把 scope 放到 grant ID 路由；服务端始终从 grant ID 查权威 scope，不信任 body 的 scope。

grant create/update API body 增加 `publish_mode: "direct" | "ns_delegation"`。`ns_delegation` 还需 `grantee_provider_connection_id`（必须属于 grantee tenant），可选 `dnssec_mode`；由 server 查出 owner connection，客户端不能传入 owner credential ID 覆盖它。模式切换是异步 operation，不以 PATCH 即时替换生效值。统一错误码另含 `mode_transition_in_progress`、`delegation_not_ready`、`ns_validation_failed`、`ds_mismatch`、`provider_zone_mismatch`。

## 6. 非功能与验收标准

- NFR-1：Go 1.26 + SQLite；默认 driver `modernc.org/sqlite`、迁移工具 `pressly/goose`，实现时锁定兼容版本。启用外键、WAL、busy timeout；单机单实例、同进程 outbox worker 是待确认部署假设。
- NFR-2：凭据加密主密钥在 SQLite 外；支持 key version 和主密钥轮换。数据库备份中 provider secret 仍为密文。
- NFR-3：provider credentials 最小权限化；适配器使用固定 provider endpoint、超时、限速和重试预算。不能用任意 URL 形成 SSRF。
- AC-1：A 接入 `test.cn` 后创建 `ai.test.cn→B` 与 `auto.test.cn→C`；grant 记录含 owner、grantee、scope 和状态，名字按 label 边界验证。
- AC-2：A 可创建/改 `test.cn` apex 和未授权名称；B 可改 `ai.test.cn` 与其后代；C 可改 `auto.test.cn` 与其后代。B/C 互相访问、访问根域或其他子树均在 UI 和 API 被拒。
- AC-3：A 在有效 grant 内对 B/C 子树的普通记录写也被拒；A 可查看/变更/撤销 grant。direct revoke 后记录留在 A zone；ns revoke 把 child records 同步回 A zone、验证后先移除 DS 并等待 DS TTL，再移除 NS 并等待 NS TTL 后完成，B provider zone 默认保留。
- AC-4：direct 记录写入只通过 A 绑定的 provider connection；ns child 记录写入通过对应 grantee B/C 的 connection，父区 NS/DS 通过 A connection。B/C platform API key 只认证平台请求，不被当作 DNS provider 凭据。
- AC-5：不同用户的 provider connection 互不可读；用户 A 以外不能读取 A 的阿里云 secret。密文可恢复为 provider 调用所需凭据，但明文不出现在 DB、日志、审计和 API 响应。
- AC-6：provider 外部人工变更或记录冲突不被静默覆盖；ETag 冲突、超时、重复投递和重试具有可预期结果并可审计。
- AC-7：同一动作从 UI 和 API 得到相同允许/拒绝结果；负向测试覆盖越权列举、越权 record ID、绝对名绕过、大小写/尾点、grant 重叠、撤销竞态。
- AC-8：首批 provider 各自通过凭据校验、zone 选择、RRset create/update/delete、冲突对账和凭据轮换 contract tests；不支持的 RR type 明确返回 `type_forbidden`。
- AC-9：grant mode=direct 时只用 A connection 写父 provider zone；mode=ns_delegation 时只用 B/C connection 写 child zone、A connection 写 parent NS/DS。跨 tenant connection ID 伪造被拒。
- AC-10：direct→ns 与 ns→direct 测试都验证双边同步、NS/DS 状态、TTL 等待、传播验证、失败回滚和未完成状态不误报 stable。
- AC-11：ns grant revoke 立即阻止 B/C 经平台写；DNSSEC 开启时先清 DS 并等 DS TTL，再清 NS 并等 NS TTL；旧 NS TTL 内 child zone 保持服务；已发布数据不因删 grant 丢失。文档/API 明示 grantee 可在自有 provider 控制台绕过平台，旧缓存窗口也可能继续命中 child zone。

## 7. 默认假设待确认清单

1. 两种模式都支持，模式按 grant 选择/切换：direct 用 A connection 写父 zone；ns_delegation 用 B/C connection 写 child zone、A connection 写父区 NS/DS。
2. v1 严格一个 user 对一个个人 tenant，tenant 只有这一名 user；不做组织成员/RBAC。A 对 granted subtree 的普通写入也被拒，只有 grant 管理操作可变更授权。
3. 初始 provider：Alibaba Cloud DNS、Cloudflare、Tencent Cloud DNS/DNSPod；后续 Huawei Cloud DNS、AWS Route 53。是否需要首版覆盖其他 provider 待确认。
4. default RR types A/AAAA/CNAME/TXT/MX/SRV/CAA；TTL 60–86400；1000 RRsets/grant、20 values/RRset；wildcard off；CNAME 仅指向已接入自有域且禁止 apex。
5. 凭据用服务外主密钥 + AEAD 加密存 SQLite；key rotation 旧 platform API key 最多重叠 24 小时；审计留 365 天、DNS 值摘要脱敏且不存来源 IP。
6. Go 1.26 + SQLite 单机单实例、同进程异步 worker；默认 `modernc.org/sqlite` + `pressly/goose`。
7. “自己的解析平台”默认指 grantee B/C 的外部 provider account，不是平台自建 DNS。ns 撤销时先同步 child records 回 A，再清 DS/等 DS TTL、清 NS/等 NS TTL；B child zone 默认保留。B 可绕过平台直接改自己的 provider，旧 NS TTL 内可能仍被解析器看到。
8. NS TTL 默认 300 秒；切换至少等待 provider 上实际 TTL 与两次独立权威查询确认，最长等待/超时策略需在实现前确认。DNSSEC 默认 off；启用后 DS 由 B child zone 提供、A provider 写父区；撤销/切回时先移除 DS 并等待 DS TTL，再移除 NS 并等待 NS TTL。
9. grant mode switch 需要双边 provider connection active；NS target/glue 由 B provider 返回；child zone 创建需 B 凭据权限满足。

## 8. 实施拆解

1. **决策与 provider 合约**：确认“自己的解析平台”解释、NS/DNSSEC 默认值、切换/revoke 规则和首批 provider；冻结 parent-provider 与 child-provider adapter capabilities、双边凭据 contract 和错误契约。
2. **用户与加密凭据**：用户/tenant、platform API key、provider connection CRUD、AEAD 加密/验证/轮换/吊销、审计。
3. **域名与 grant**：根域 owner connection + grantee child connection；实现两种 mode、重叠检查、模式状态机和撤销清理。
4. **授权核心**：统一 actor resolver、IDNA/FQDN canonicalization、root owner/grantee scope 判断；UI/API 共用；先覆盖负向测试。
5. **provider adapter 与记录管理**：实现双边 zone CRUD/read/write、record version/conflict、outbox、重试、NS/DS 发布验证。
6. **模式迁移与验收**：实现 direct↔ns 的双向记录同步、TTL/传播观察、rollback；对照 AC-1 到 AC-11 验收 UI/API 和 DNS 实际解析。

本规格保持 `draft`，仅为规划文档；实现需主人批准后再分派。

# 子域名授权与 DNS 管理：实施拆解

状态：Go 1.26 + SQLite、user/tenant 1:1 个人空间已锁定。两种 grant mode 都纳入 v1；“自己的解析平台”默认指 grantee 的外部 provider，待主人确认但不阻塞本次规划。当前仅规划，不启动代码或派发。

## 阶段 0：冻结双模式的可推翻假设与 provider 契约

- v1 硬需求：`direct` / `ns_delegation` 都是 grant mode，支持每条 grant 配置和异步切换。
- [ ] 按当前默认假设推进：ns 模式由 grantee B/C provider 管 child zone，owner A provider 管父区 NS/DS；不采用平台自建权威 DNS。
- [ ] 确认 DNSSEC 默认 off；若启用，验证双方 provider 的 DS/NS/glue 能力。
- [ ] 冻结 direct↔ns 迁移顺序、grant revoke 数据回迁、DS TTL 后 NS TTL 等待、传播验证和失败回滚规则。
- [ ] 确认首批 provider 及各 provider 能力；无支持的操作要拒绝，不可模拟成功。
- 交付：`REQUIREMENTS.md`、`DATA-MODEL.md` 两侧 connection / mode state / outbox 契约一致。

## 阶段 1：用户、tenant 与 platform API key

- [ ] user 注册事务创建唯一个人 tenant；v1 一个 user 对应一个 tenant、tenant 仅一名 user。
- [ ] platform API key 签发、hash 校验、scope 收窄、过期、轮换/吊销/限速。
- [ ] 统一 actor resolver：网页 session 和 API key 都解析同一个 user/tenant。
- 验收：B key 不能冒充 A；grant recipient tenant 与 root owner tenant 明确区分；UI/API 对同一操作授权结果一致。

## 阶段 2：provider registry 与 BYO 凭据

- [ ] 定义 adapter contract：credential validation、zone discovery/create、RRset read/upsert/delete、NS/DS read/write、capabilities、error mapping。
- [ ] provider connection AEAD encryption、external master key、AAD tenant binding、rotation/revoke/audit。
- [ ] 落首批 Aliyun DNS、Cloudflare、DNSPod adapter；每家分别声明 child zone creation、NS targets、DS、glue、TTL capabilities。
- [ ] 使用 mock/sandbox contract tests，不把真实 AccessKey/Secret 放入源码/日志。
- 验收：connection 只能由 owner tenant 管理；跨 tenant ID 不可读；换 mode 选择的 connection owner 正确；secret 永不返回。

## 阶段 3：domain/grant 与共享权限核心

- [ ] Domain 保存 owner tenant 和 parent provider connection；grant 保存精确 scope、grantee、`publish_mode`、mode version/state。
- [ ] direct grant 不需要 grantee provider connection；ns grant 必须选 grantee-owned connection。
- [ ] 实现 IDNA/FQDN canonicalization、label-boundary check、overlap detection、existing RRset transfer/conflict workflow。
- [ ] owner scope 排除 active grants；grantee scope 严格限于其 grant；模式切换中按冻结规则暂停相关写入。
- 验收：A/B/C 访问边界符合 AC-1/2；UI/API/worker 共用同一授权 service。

## 阶段 4：direct DNS 记录路径

- [ ] A connection 操作父 provider zone 中 grant owner_fqdn 下的 RRsets。
- [ ] 实现 read-before-write、observed hash、ETag/version、幂等 upsert/delete、provider 外部修改冲突。
- [ ] direct revoke 立即阻止 grantee 写入，已发布记录保留并归 owner scope。
- 验收：不需要 NS 变更；所有记录通过 A connection 发布；平台冲突不盲覆盖。

## 阶段 5：ns delegation 与异步模式切换

- [ ] 用 B/C connection 创建/确认 child zone、获取 NS/DS/glue 信息并同步现有 RRsets。
- [ ] 用 A connection 在 parent zone 发布/更新 NS 和获批 DS；观察权威 DNS 状态与实际 TTL。
- [ ] 实现 `direct → ns_delegation` 和 `ns_delegation → direct` 状态机：copy、verify、publish/remove parent delegation、propagate wait、rollback。
- [ ] ns grant 下，子区 record CRUD 用 grantee connection；parent NS/DS lifecycle 只能用 owner connection。
- [ ] ns revoke：阻止 grantee 经平台写、child records 回迁到 parent、read-back、先移除 DS 等 TTL、再移除 NS 等 TTL、解绑 grantee zone；可选物理清理由 owner 确认。
- [ ] UI/API 明示：ns mode 下 grantee 可在自有 provider 控制台绕过平台；撤销后旧 NS 缓存 TTL 窗口内仍可能看到 child provider 变化。
- 验收：切换未完成不报 stable；provider 失败可重试/回滚；TTL 内两侧副本保持一致；NS/DS 不由普通记录 API 写。

## 阶段 6：SQLite outbox、审计、界面与验收

- [ ] outbox operation 覆盖 record CRUD、child zone prepare、record sync、parent NS/DS publish/remove、delegation verify、rollback/revoke。
- [ ] event 绑定 `mode_version`、transition ID、目标 connection；worker 执行前再次校验授权和 connection tenant。
- [ ] UI 展示 grant mode、两侧 provider、transition 状态、NS/DS、TTL 预计等待、冲突和回滚结果。
- [ ] 验收 `REQUIREMENTS.md` AC-1 至 AC-11；分别从 UI/API 与 DNS 查询验证两种模式。
- [ ] 检查 secret 脱敏、SQLite 单实例限制、备份恢复、provider credential/API key 独立轮换。

## 依赖顺序

```text
冻结双模式契约
  -> user/tenant/API key + provider credential/adapter
  -> domain/grant + shared authorization
  -> direct record path
  -> ns child zone + parent NS/DS + mode state machine
  -> outbox/reconcile + UI + end-to-end DNS acceptance
```

实现分派仍需使用主人批准的统一需求分支名。当前不建分支、不写代码、不派发 worker。

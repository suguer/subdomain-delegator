# 子域名授权与 DNS 管理：数据模型

约束：Go 1.26 + SQLite。每条 grant 独立选择 `direct` 或 `ns_delegation`。direct 由域名 owner 的 provider connection 在父 zone 写记录；ns_delegation 由 grantee 的 provider connection 管 child zone，owner 的 connection 在父 zone 发布 NS/DS。平台不默认自建权威 DNS。

## 1. User 与 tenant 的关系

### v1 关系结论

**v1 中一个 user 是一个个人 tenant 的唯一成员和 owner：每个 user 恰有一个 tenant，每个 tenant 恰有一个 user；不支持一个 tenant 多 user，也不支持一个 user 加入多个 tenant。** tenant 是个人资源空间，不是公司或组织。未来团队模型须新增 `tenant_memberships(user_id, tenant_id, role, status)`，不能把 v1 owner 关系解释为组织 RBAC。

```mermaid
erDiagram
    USERS ||--|| TENANTS : "v1 一对一个人空间"
    TENANTS ||--o{ PROVIDER_CONNECTIONS : owns
    TENANTS ||--o{ DOMAINS : owns
    DOMAINS ||--o{ GRANTS : has
    TENANTS ||--o{ GRANTS : "owner / grantee"
    GRANTS ||--o| GRANT_DELEGATIONS : "only ns mode"
    GRANTS ||--o{ PLATFORM_API_KEYS : "optional key scope"
    DOMAINS ||--o{ RECORDS : stores
    GRANTS o|--o{ RECORDS : authorizes
    RECORDS ||--o{ RECORD_VALUES : contains
    GRANTS ||--o{ CHANGE_EVENTS : transitions
    DOMAINS ||--o{ CHANGE_EVENTS : publishes
    TENANTS ||--o{ AUDIT_EVENTS : actor_or_owner
```

白话：A、B、C 是三个 user，注册后分别有个人 tenant A、tenant B、tenant C。tenant A 拥有 `test.cn` 和 A 在阿里云的 provider connection。`ai.test.cn → B` 是 `test.cn` 下的一条 grant，owner tenant 是 A、grantee tenant 是 B；`auto.test.cn → C` 同理。direct grant 用 A 的阿里云凭据在父 zone 写记录；ns grant 用 C 自己的 DNS provider connection 管 `auto.test.cn` child zone，再用 A 的凭据在父 zone 写 NS（启用 DNSSEC 时还写 DS）。C 的平台 API key 只证明“这是 C”，不是 DNS 凭据。

### 权限判定顺序

1. 登录 session/platform API key 识别 `user_id`；API key 必须属于该 user。
2. 通过唯一 `tenants.owner_user_id = user_id` 取得 actor tenant。请求体的 tenant ID 不能作为身份依据。
3. 若 actor tenant 是 domain owner：可管理 domain、父 provider connection 和 grants；记录写入不得落在 active grant 子树内。
4. 否则要求 actor tenant 是该 domain 下唯一 active grant 的 grantee，且规范化 owner 位于 `scope_fqdn`。
5. 按 grant mode 选 provider：direct → `domains.provider_connection_id`（owner）；ns → `grant_delegations.child_provider_connection_id`（grantee）。ns 的父 NS/DS 变更始终使用 domain owner connection。
6. UI、API 和 worker 共用同一个授权 service；worker 执行延迟事件前再次检查 grant 状态、mode version 和 connection owner。

## 2. 表与字段

每张表下面说明用途、写入者、读取者和关系。SQLite FK/唯一约束和应用层授权都必须存在；不能用外部 ID 或 DNS 名称代替授权判断。

### `users`

**用途/访问：**保存平台登录身份和状态，不保存 DNS 凭据或记录。注册服务在同一事务创建 user 与 tenant；认证服务读取；用户只读写自己的非敏感 profile，管理员/认证服务可暂停账户。

| 字段 | 约束/说明 |
|---|---|
| `id` | PK，随机 UUID/等价标识 |
| `email` | 规范化、唯一登录标识 |
| `password_hash` / `auth_subject` | hash 或身份服务 subject；不存明文密码 |
| `status` | `active` / `suspended` |
| `created_at`, `updated_at` | UTC |

### `tenants`

**用途/访问：**代表个人资源空间，隔离 provider connections、domains、API keys 和 grants。注册服务创建；user 只能读取自己的 tenant；授权跨用户通过 grant 连接两个 tenant，不把 grantee 加入 owner tenant。

| 字段 | 约束/说明 |
|---|---|
| `id` | PK |
| `owner_user_id` | FK `users.id`，`UNIQUE NOT NULL`；v1 一人一 tenant。注册事务同时创建，tenant 创建失败则 user 不置 active |
| `name`, `status` | 展示名；`active` / `suspended` |
| `created_at`, `updated_at` | UTC |

### `provider_connections`

**用途/访问：**保存一个 tenant 自带 DNS provider 账号的类型、脱敏状态和 AEAD 密文。connection owner 可创建/验证/轮换/吊销并查看脱敏元数据；adapter 在授权服务许可后短暂解密调用；其他 tenant 永远不可读。domains 指向 owner connection，ns grant delegation 指向 grantee connection。

| 字段 | 约束/说明 |
|---|---|
| `id`, `tenant_id` | PK、FK；凭据只属于 tenant |
| `provider_type`, `display_name` | adapter registry key 与用户标签 |
| `credential_ciphertext`, `credential_nonce` | AEAD 密文；不存明文 |
| `credential_key_version`, `credential_schema_version` | 外部主密钥与字段 schema 版本 |
| `status` | `unvalidated` / `active` / `rotation_pending` / `revoked` / `invalid` |
| `last_validated_at`, `last_error_code` | 脱敏验证状态 |
| `created_at`, `updated_at`, `revoked_at` | UTC |

默认 AES-256-GCM；主密钥只在外部 secret config，不入 SQLite/备份。AAD 绑定 connection ID、tenant ID、provider type、schema version。credential rotation 先验证新密文再原子激活；吊销会阻断以它为目标的写操作。

### `domains`

**用途/访问：**保存 root DNS zone 的平台归属和父 provider 绑定。A 创建 `test.cn`，指向 A tenant 的 connection；domain owner 管理 connection binding。grantee 不能改 owner 或父 connection。两种 grant mode 都从这条父 connection 出发。

| 字段 | 约束/说明 |
|---|---|
| `id`, `owner_tenant_id` | PK、FK `tenants.id` |
| `fqdn` | 规范化唯一 root FQDN |
| `provider_connection_id` | FK；必须属于 owner tenant 且 active |
| `provider_zone_ref` | provider 返回的 zone ID，不能由客户端伪造 |
| `status` | `active` / `provider_unavailable` / `suspended` / `deleting` / `deleted` |
| `created_at`, `updated_at`, `deleted_at` | UTC |

模式属于 grant 而非 domain；同一个 `test.cn` 可同时有 direct 与 ns grants。

### `grants`

**用途/访问：**把 domain owner tenant 的一个 DNS 子树授权给 grantee tenant，并定义发布 mode。owner 创建/更改/暂停/撤销；grantee 只读自己收到的 grant 信息并在 scope 内改记录；授权 service 每次请求都实时检查状态和 mode。

| 字段 | 约束/说明 |
|---|---|
| `id`, `domain_id` | PK、FK |
| `owner_tenant_id`, `grantee_tenant_id` | 两端 FK；owner 必须等于 domain owner，且两 tenant 不同 |
| `scope_fqdn` | 规范化子树 FQDN，严格在 domain 下 |
| `publish_mode` | `direct` / `ns_delegation`，每 grant 独立选择 |
| `target_mode` | nullable；切换期间保存目标，stable 后清空 |
| `status` | `active` / `suspended` / `transitioning` / `failed` / `revoked` |
| `mode_version` | 每次切换递增；过期 worker event 不得发布 |
| `transition_id` | nullable；关联本次切换 outbox/audit |
| `policy_json`, `policy_version` | type、TTL、quota、wildcard/CNAME policy |
| `existing_records_action` | 建 grant/切换时明确 `transfer` / `cleanup_confirmed` 等决策 |
| `created_by_user_id`, `created_at`, `updated_at`, `revoked_at` | actor 与 UTC |

active grant 的 scope 不得重叠。切换期间 API 可按策略暂停写，不能把 `publish_mode` 直接覆盖成新值；稳定后才原子更新 desired/active mode。

### `grant_delegations`

**用途/访问：**只为 `ns_delegation` grant 保存 child provider zone、NS/DS 期望与观测状态、TTL 和迁移进度。grantee connection owner 提供/验证 child connection；grant owner 可查看状态；worker 读写迁移字段。父区 NS/DS 的 provider connection 不重复存于此表，而从 domain 取得 owner connection。

| 字段 | 约束/说明 |
|---|---|
| `grant_id` | PK/FK `grants.id`；仅 ns mode 有一行 |
| `child_provider_connection_id` | FK `provider_connections.id`；必须属于 `grantee_tenant_id` |
| `child_provider_zone_ref` | grantee provider 创建/确认的 child zone ID |
| `desired_ns_json`, `observed_ns_json` | provider 返回的目标 NS 与父区实际观察到的 NS |
| `dnssec_mode` | 默认 `off`；启用时 child DNS provider 产出 DS，父 provider 写 DS |
| `desired_ds_json`, `observed_ds_json` | DS 期望/观测；不把 DS 当普通用户记录 |
| `parent_ns_ttl`, `parent_ds_ttl` | 用于传播窗口/缓存等待；以 provider 实际返回值为准 |
| `state` | `provisioning_child` / `syncing_records` / `publishing_parent_ds` / `publishing_parent_ns` / `propagating` / `active` / `syncing_to_parent` / `removing_parent_ds` / `waiting_ds_ttl` / `removing_parent_ns` / `waiting_ns_ttl` / `draining` / `failed` |
| `transition_id`, `last_error_code`, `updated_at` | 幂等迁移关联与脱敏状态 |

每次进入 ns mode 都要验证 child zone 正确覆盖 grant FQDN，NS target 可解析/可查询；NS 位于 child zone 内时按 provider 要求处理 glue。DNSSEC 默认关闭，开启须先验证 DS 链和 provider 能力。

### `platform_api_keys`

**用途/访问：**认证对本平台的 API 请求，不是 DNS provider credential。用户创建/轮换/吊销并看脱敏 metadata；认证服务读取 hash。key 只可缩小本人权限，不能因为 scope 字段伪造成为 owner/grantee。

| 字段 | 约束/说明 |
|---|---|
| `id`, `user_id`, `tenant_id` | PK、FK；tenant 必须是 user 唯一 tenant |
| `key_prefix`, `secret_hash`, `hash_version` | 随机 secret 的 peppered hash；secret 明文仅签发时显示 |
| `scope_kind`, `scope_id` | `tenant` / `domain` / `grant`，可选收窄范围 |
| `status`, `expires_at`, `last_used_at` | 生命周期和审计字段 |
| `rotated_from_id`, `created_at`, `revoked_at` | 轮换链与 UTC |

### `records` 与 `record_values`

**用途/访问：**`records` 保存一个 RRset 的平台期望状态/外部 provider 观测；`record_values` 保存 RRset 值。record service 只允许 owner 的未授予 scope 或对应 grantee grant 操作；worker 按 grant mode 选择发布 connection。ns mode 下记录是 child provider zone 的镜像/期望状态，不表示记录写在父 provider zone。

| 字段 | 约束/说明 |
|---|---|
| `records.id`, `domain_id`, `owner_tenant_id`, `grant_id` | PK/FK；B/C 行关联 grant |
| `owner_fqdn`, `type`, `ttl` | 规范化 DNS owner、type、TTL |
| `provider_connection_id`, `provider_zone_ref`, `provider_record_ref` | 最近一次目标 provider/zone/record 引用；secret 不入行。direct 指 owner connection；ns 指 grantee connection |
| `version`, `provider_observed_hash` | 条件写版本、外部读取 hash |
| `status` | `pending` / `published` / `conflict` / `failed` / `deleted` |
| `created_by_user_id`, `created_at`, `updated_at`, `deleted_at` | actor 与 UTC |
| `record_values.id`, `record_id`, `ordinal`, `value`, `created_at` | child rows；ordinal unique；值按 DNS type 规范化 |

唯一活动 RRset 为 `(domain_id, owner_fqdn, type)`。provider 侧外部冲突需 read/compare，不能由本地唯一约束代替。

### `change_events`

**用途/访问：**事务 outbox，保证记录期望状态、grant mode transition 与 provider side effect 能重试。API service/grant service 创建；worker 读取并更新状态；用户只能经 scope-filtered changes API 看脱敏状态。

| 字段 | 约束/说明 |
|---|---|
| `id`, `domain_id`, `grant_id`, `record_id` | PK 与关联对象 |
| `operation` | `record_upsert/delete`、`create_child_zone`、`sync_child_records`、`publish_parent_ns/ds`、`remove_parent_ns/ds`、`verify_delegation`、`mode_rollback` 等 |
| `provider_connection_id` | 本次调用目标：direct/parent NS 用 owner connection；child RRset/zone 用 grantee connection |
| `mode_version`, `aggregate_version`, `transition_id` | 防旧任务覆盖新模式/记录 |
| `payload` | 最小规范化操作值，不含 credential |
| `status`, `attempt_count`, `next_attempt_at`, `last_error_code` | 重试/死信；错误脱敏 |
| `created_at`, `updated_at`, `completed_at` | UTC |

### `audit_events`

**用途/访问：**追加保存认证、凭据、授权、记录、NS/DS 和 mode switch 安全事件。应用服务创建；owner 与 grantee 按资源 scope 读脱敏事件；普通用户/worker 不可修改历史。

| 字段 | 约束/说明 |
|---|---|
| `id`, `occurred_at`, `actor_user_id`, `actor_tenant_id` | PK、时间、执行者 |
| `action`, `outcome`, `reason_code`, `request_id` | 稳定事件/结果字段 |
| `domain_id`, `grant_id`, `record_id`, `provider_connection_id` | 被操作对象 |
| `mode_from`, `mode_to`, `transition_id` | 切换与委派事件关联 |
| `before_summary`, `after_summary` | 脱敏差异，不含 key/secret |

默认保留 365 天（待确认假设）；DNS 值只存脱敏摘要，不存 source IP。

## 3. 发布路径和状态机

### direct

记录授权通过后，worker 用 `domains.provider_connection_id` 在父 provider zone upsert/delete `owner_fqdn` RRset。grantee 不接触 owner credential；provider 无法区分 A/B/C，所以平台要对账外部变更。撤销 grant 立即封锁 B/C，记录保留在父 zone 并归 owner 管理。

### ns_delegation

1. B/C 的 provider connection 创建/确认 `scope_fqdn` child zone，读取其 NS target；A 的 provider connection 始终负责父 zone。
2. 将现有 RRsets 从父 zone 复制/核对到 child zone，遇冲突暂停并要求处理。
3. A connection 在父 zone 写 `scope_fqdn NS <child targets>`；DNSSEC 开启后同时写 child zone 给出的 DS。worker 轮询 DNS 权威观察值，状态为 `propagating`。
4. 等待父区实际 NS TTL（默认假设 300 秒）并完成多次解析验证后，grant mode 才标记 stable `ns_delegation`。模式稳定后 B/C 的记录写入走 grantee connection，A connection 只改父区 NS/DS。
5. 切回 direct：先从 child zone 完整同步 RRsets 到父 zone并验证一致；DNSSEC 开启时先移除父区 DS、等待 DS TTL，再移除 NS、等待 NS TTL；复查后标 stable direct。切换任一阶段失败要保留可服务路径、状态为 failed/rollback，不能报告成功。

TTL 等待不是权威服务器变更的替代验证；必须同时查询 parent delegation 和 child authority。实际 DNS 缓存可超过 TTL，过渡期间保留两边一致副本。

### ns grant revoke

先原子阻断 grantee 平台写入并取消未执行的 child write；快照 child RRsets → 同步到 parent zone → read-back 验证 → DNSSEC 开启时由 owner connection 移除 DS 并等待 DS TTL → 移除 NS 并等待 NS TTL → 验证 parent zone 回答 → 标记 revoked/records 归 owner。B child zone 默认保留但解绑；物理删除需额外 owner 确认。同步/NS 清理失败时 grant 仍为 `transitioning/failed`，owner 可重试/回滚，不能直接删 grant 状态行。

## 4. SQLite 索引与运行约束

- Go 1.26；默认 `modernc.org/sqlite` + `pressly/goose`；启用外键、WAL、busy timeout。单机单实例、同进程 worker 为待确认假设。
- 唯一/查询索引：users email；tenants owner_user_id unique；domains fqdn unique；grants(domain_id,status,scope_fqdn)、grants(grantee_tenant_id,status)；connections(tenant_id,status)；records(domain_id,owner_fqdn,type,status)；delegations(state,updated_at)；events(status,next_attempt_at,created_at)；audit(tenant_id,occurred_at)。
- grant mode transition 与 record mutations 使用短 SQLite transaction + version checks；provider API 网络调用必须在 transaction 外。
- 每连接启用 foreign_keys；provider master encryption key 在外部；SQLite 备份保存密文，需单独保护外部密钥。

## 5. 待确认假设（可推翻）

- “自己的解析平台”指 grantee B/C 自己的外部 DNS provider account/zone；平台不运行权威 DNS。
- NS grant child zone/记录由 grantee provider connection 管；父区 NS/DS 由 owner connection 管。
- 两种 mode 都进入 v1；grant 可按目标 mode 异步切换，不做即时字段切换。
- DNSSEC 默认 off；ns mode 首版至少支持 NS，DS 自动维护仅在两侧 provider 都具备能力且主人接受后启用。
- 默认 NS TTL 300 秒；切换等待实际 TTL 且做权威查询；传播最长超时和 rollback 细节在实现前冻结。
- ns revoke 先同步 child records 回父 zone，再移除 DS/NS；默认保留 grantee provider child zone，数据失败时不删 grant 行。
- provider 首批 Aliyun DNS、Cloudflare、DNSPod；Go 1.26 + SQLite 单机进程内 worker。

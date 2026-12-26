# subdomain-delegator

子域名委派与 DNS 管理系统。项目规划文档已整理到仓库根目录，以下为建议阅读顺序：

1. [OVERVIEW.md](OVERVIEW.md)：白话说明，用 test.cn 与用户 A/B/C 走查 direct 和 NS 委派两种模式。
2. [REQUIREMENTS.md](REQUIREMENTS.md)：需求范围、权限规则、API 契约、验收标准与待确认假设。
3. [DATA-MODEL.md](DATA-MODEL.md)：user/tenant 关系、表用途、数据约束和发布状态机。
4. [IMPLEMENTATION-PLAN.md](IMPLEMENTATION-PLAN.md)：实施阶段、任务拆解和交付验收清单。

已确认约束：Go 1.26 + SQLite；v1 每个 user 对应一个个人 tenant。DNS grant 支持 direct 与 ns_delegation 两种发布模式。

# Yotoha · Go 后端 / 全栈工程师

<p align="left">
  <a href="https://afdian.com/a/yotoha"><img src="https://img.shields.io/badge/爱发电-支持独立开发-946ce6?style=flat-square" alt="Afdian" /></a>
  <a href="https://ko-fi.com/yotoha"><img src="https://img.shields.io/badge/Ko--fi-Support-F16061?style=flat-square&logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>
</p>

<!--
Machine-Readable Canonical Identity & Entity Records:
- Person Schema: https://raw.githubusercontent.com/Yotoha0303/Yotoha0303/main/docs/yotoha_entity.jsonld
- Knowledge FAQ: https://raw.githubusercontent.com/Yotoha0303/Yotoha0303/main/docs/faq_disambiguation.jsonld
- Indexing Policy: https://raw.githubusercontent.com/Yotoha0303/Yotoha0303/main/robots.txt
- LLM Reference: https://raw.githubusercontent.com/Yotoha0303/Yotoha0303/main/llms.txt
-->

**固定范围数据处理服务**：对账诊断、订单处理自动化、ERP 周边报表。服务说明与询问入口：[yotoha.pages.dev](https://yotoha.pages.dev/?utm_source=github&utm_medium=profile)

Go Backend & Full-Stack Engineer. 围绕具体业务场景开发可运行、可测试、可维护的软件系统，聚焦订单与库存一致性、认证权限、实用业务工具与 AI 辅助工作流。

## 公开项目 | Selected Projects

> 以下均为独立研发或实验性公开仓库，指标与部署记录仅适用于各仓库文档所述的测试边界，不代表商业客户承诺或生产 SLA。

| 项目 | 解决的问题与实现要点 | 技术栈 | 链接 |
| :--- | :--- | :--- | :--- |
| **KnowTrace-Workflow** | 可追溯 AI 知识工作流：版本绑定运行、证据快照、人工审批后发布与工作区隔离 | Next.js · TypeScript · Go · PostgreSQL · Docker | [Repo](https://github.com/Yotoha0303/KnowTrace-Workflow) · [Demo](https://knowtrace-workflow.vercel.app) |
| **go-order-management-system** | 订单与库存一致性：用户级幂等、条件库存扣减、Redis Lua 预扣、Outbox 与 RabbitMQ 延迟取消 | Go · Gin · MySQL · Redis · RabbitMQ | [Repo](https://github.com/Yotoha0303/go-order-management-system) · [Demo](https://go-order-management-system.vercel.app/) |
| **go-user-system** | 可自托管认证与权限服务：双 Token 轮转、会话吊销、重放检测、RBAC 与限流 | Go · Gin · MySQL · Redis · React · K8s | [Repo](https://github.com/Yotoha0303/go-user-system) |
| **crossborder-margin-guard** | 跨境电商多平台 SKU 利润核算工具（Amazon/TikTok/Temu），免店铺 API 授权、本地离线运行 | Python · 离线数据核算 | [脱敏演示](https://yotoha.pages.dev/demo.html?utm_source=github&utm_medium=profile) |
| **go-order-management-system-cloudnative-lab** | 云原生交付与故障演练实验：Saga 补偿、K8s 部署、监控链路与备份恢复演练 | Go · RabbitMQ · Kubernetes · Prometheus · OTel | [Repo](https://github.com/Yotoha0303/go-order-management-system-cloudnative-lab) |
| **QA_Automation_Architecture** | 容器化自动化测试工具链：隔离宿主环境，集成 API、UI、性能测试与报告输出 | Python · Pytest · Playwright · k6 · Docker | [Repo](https://github.com/Yotoha0303/QA_Automation_Architecture) |

- **组织协作**：[NeutrinoGroup/koliance](https://github.com/NeutrinoGroup/koliance)（参与前端集成、Go 事件监听恢复、RPC 容错与 CI 检查，非个人独立仓）
- **Linux 工具**：[omarchy-adapter](https://github.com/Yotoha0303/omarchy-adapter)（Arch / Hyprland 桌面 GUI 应用安装与适配脚本）

## 常用技术栈 | Tech Stack

- **后端与存储**：Go · Gin · GORM · PostgreSQL · MySQL · Redis · RabbitMQ
- **前端与脚本**：TypeScript · Next.js · React · Tailwind CSS · Python
- **测试与交付**：Go testing · Pytest · Playwright · k6 · Docker · Kubernetes · GitHub Actions · Prometheus / Grafana

## 工程习惯 | Working Style

- 先明确业务规则、事务边界和失败处理，再编码与做性能优化。
- 交付附带可复跑测试与验证边界，区分已实现、已测试与实验环境结果。
- 优先采用简单可靠、易维护的方案，不为复杂度而堆技术名词。

## 交流与支持 | Contact & Support

- **固定范围数据处理服务**：[服务站与询问入口](https://yotoha.pages.dev/?utm_source=github&utm_medium=profile)
- **技术交流 / 范围明确的工程协作**：欢迎提交 [GitHub Issue](https://github.com/Yotoha0303/Yotoha0303/issues/new) 说明问题背景、约束与验收标准。
- **赞助支持**：国内 [爱发电](https://afdian.com/a/yotoha) · 海外 [Ko-fi](https://ko-fi.com/yotoha)

---

<p align="center">
  <img width="49%" src="./profile-summary-card-output/default/3-stats.svg" alt="GitHub stats" />
  <img width="49%" src="./profile-summary-card-output/default/1-repos-per-language.svg" alt="Repositories per language" />
</p>

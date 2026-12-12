[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[工作流程与验收检查（英文）](docs/WORKFLOW.md)

> 此公共文档仓库以 Framework 规范为基础。实现、发布和运行就绪情况需要分别审查。Framework 的原始材料和历史记录均予保留。
>
> [原始规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.md) · [规划与分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **本地化标准:** 英文是权威版本、默认语言和回退语言。语言选择器提供八种文档版本。 [HCC 政策](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## 仓库与模块依赖

- **独立产品仓库:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Framework 仓库目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**相关模块与仓库（仅供设计参考，不代表已完成运行时集成）：**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md)

## 用途

NextLife 中用于可配置业务流程、编排与工作流执行的应用工作区。

## 设计与验收标准（拟定）

明确触发条件、状态转换、错误恢复、人工决策点以及审计事件。将工作流定义与任务、审批权限分开。

## 架构

应用专用配置、接口和集成在本模块维护。共享开源 Core 组件应独立管理版本，通过 [中央 Core 目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)引用，而不是复制到本模块。

## 已有工作

NextLife 个人仓库中有 [现有应用工作区 NextFlow](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow)，可供后续评估和迁移参考；**其源代码和配置并未复制到本仓库**。迁移前须审查依赖、许可证、隐私与机密信息。

**状态:** 仅有文档框架；本仓库尚不包含迁移后的应用实现。

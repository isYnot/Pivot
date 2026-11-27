<div align="center">

# Pivot

**进化的工作流（Evolutionary Workflow）。**

由 [Pivot]打造：AI 员工把长任务真正做完——规划、拆解、执行、恢复与交付，全程可观测、可干预。


## 简介

Pivot = 把工作流本身做成可进化的组织——智能体员工有岗位、值班、审批与汇报；跑完的经验进资产中心，下一轮少从头教。控制平面覆盖对话、Plan、Goal、任务中心、工作流与可观测性。

## 能力

- **对话 / Plan / Goal** — 日常协作；先出可修订计划再执行；长任务后台挂起
- **Agent Teams · 智能体员工** — 多 Agent 分工；岗位值班与关键审批、汇报
- **应用中心 / 自动化** — 多节点固定业务工作流产品化；定时与 IM 派发
- **工作空间 · 代码索引** — 项目目录边界；符号/引用图谱供 Agent 检索
- **自我进化** — 资产沉淀（经验 / 反思 / 画像），下一轮少从头教
- **治理套件** — 多账号/SSO、费用统计、运维观测、安全中心
- **资源市场** — 资源包与 Agent 应用安装；技能与 MCP 扩展能力
- **沙箱与可观测** — 隔离执行；任务、工具调用与用量可见

---

## 快速开始

### 桌面安装包

1. 从 [Releases]下载并安装。
2. 打开应用，在 **设置 → 模型** 添加服务商与 API Key，测试后设为主模型。
3. 开始对话；复杂任务用 **Plan**，长任务用 **Goal**。


### 从源码运行

适合二次开发、贡献代码或自托管。

```bash
git clone 项目地址
cd EvoFlow
cp config.example.yaml config.yaml   # 沙箱 / 工具 / 渠道等；模型在启动后的界面配置
```

依赖：Git、Python 3.12+、Node.js 22+、[uv](https://docs.astral.sh/uv/)、pnpm 9+。

```bash
make check && make install && make dev
```

Windows：`.\scripts\windows\dev-stack-isolated.bat`

启动后打开入口地址，在界面完成模型配置，再验证对话。步骤说明见 [配置模型](docs/user/tutorials/configure-models.md)；开发环境见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 文档

完整文档在 [`docs/`](docs/index.md)。常用入口：

- [下载与安装](docs/user/getting-started/downloads.md)
- [配置模型](docs/user/tutorials/configure-models.md)
- [Plan 模式](docs/user/guides/chat/plan-mode.md)
- [技能](docs/user/guides/configuration/skill-management.md) · [MCP](docs/user/guides/configuration/tools-mcp.md)
- [IM 渠道](docs/user/guides/integration/im-channels.md)
- [FAQ](docs/user/guides/faq.md)

本地预览：`pip install -r requirements-docs.txt && mkdocs serve`

---


<div align="center">

Built by **EvovexAI** · [English](README.en.md)

</div>

# 飞书助手

面向日常飞书办公的智能助手角色，集成 27 个飞书官方 CLI（`lark-cli`）业务技能，可在授权范围内直接协助处理飞书消息、云文档、多维表格、电子表格、幻灯片、云空间、日历、待办任务、审批、邮箱、OKR、会议与妙记、知识库、画板及妙搭应用等事务，并配套本地知识图谱记忆 MCP（`memory`）。

## 能力与内置组件

- **工具策略**：`all`
- **审批档位**：`auto-edits`（提示词内含 A/B/C 三级操作安全分级，外发消息、批量删改、权限变更等 C 级高风险操作需用户事先确认）
- **内置技能（27 个）**：`lark-approval`、`lark-apps`、`lark-attendance`、`lark-base`、`lark-calendar`、`lark-contact`、`lark-doc`、`lark-drive`、`lark-event`、`lark-im`、`lark-mail`、`lark-markdown`、`lark-minutes`、`lark-note`、`lark-okr`、`lark-openapi-explorer`、`lark-shared`、`lark-sheets`、`lark-skill-maker`、`lark-slides`、`lark-task`、`lark-vc`、`lark-vc-agent`、`lark-whiteboard`、`lark-wiki`、`lark-workflow-meeting-summary`、`lark-workflow-standup-report`
- **MCP 服务（1 个）**：
  - `memory`（`stdio`）：`npx -y @modelcontextprotocol/server-memory`

## 环境与凭证准备

### 1. MCP 环境变量

- **`memory`**：无需配置任何环境变量（`envKeys` 为空），只需本机已安装 Node.js（提供 `npx`）即可直接使用。

### 2. 飞书 CLI（`lark-cli`）配置与授权

本角色的飞书技能通过官方命令行工具 `lark-cli` 调用飞书开放平台能力，默认使用用户个人身份（`--as user`）：

1. **安装 `lark-cli`**：运行 `npm install -g @larksuite/cli` 或 `npx @larksuite/cli@latest install`。
2. **初始化应用凭证**：运行 `lark-cli config init`，按引导在[飞书开放平台](https://open.feishu.cn/app)创建应用并配置 App ID 与 App Secret（凭证存储在 `lark-cli` 本机密钥链中，不包含在角色包内）。
3. **完成个人身份登录授权**：运行 `lark-cli auth login --recommend`（或按需指定 `--domain`）完成 OAuth 授权；之后可用 `lark-cli auth status` 确认状态。

## 技能来源与许可

- **来源仓库**：[`larksuite/cli`](https://github.com/larksuite/cli)（npm 包 `@larksuite/cli`，由飞书官方通过 `https://open.feishu.cn/.well-known/skills/` 与该仓库发布）
- **许可协议**：**MIT License**（`Copyright (c) 2026 Lark Technologies Pte. Ltd.`）
- **再分发说明**：上述 27 个 `lark-*` 技能依据 MIT 许可协议再分发；每个技能目录都附带了完整的 `LICENSE` 文件（内容与上游 `larksuite/cli` 一致），相关 Python 脚本文件头亦保留原始 `Copyright (c) 2026 Lark Technologies Pte. Ltd.` 与 `SPDX-License-Identifier: MIT` 声明。

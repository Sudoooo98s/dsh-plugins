# Multi-agent Team — DeepSeek Harness 插件

一个高性能多智能体协作 bundle：**总指挥**拆解目标、派发任务，**开发 / 产品经理**在共享任务看板上自主协作、相互委派，最终由总指挥汇总结果。

## 三个角色预设

| 预设 id | 名称 | 职责 | 加载的工具 |
|---|---|---|---|
| `team-lead` | 总指挥 (Team Lead) | 拆解目标、派发任务、汇总结果 | `subagent`（可派发）+ `team_task_*` 共享看板 + `send_message`/`list_agents`/`wait_agent` + `todo_write` |
| `developer` | 开发 (Developer) | 读写文件、跑命令与测试、再委派 | `bash` + `fs` + `fs_search` + `subagent` + `team_task_*` + `todo_write` |
| `product-manager` | 产品经理 (Product Manager) | 需求澄清、调研、写规格、再委派 | `web_search`/`web_fetch` + `fs` + `subagent` + `team_task_*` + `todo_write` |

每个预设都启用了深度委派（`maxDepth: 4`，宿主默认 `1`），并把新会话的 Team 模式（共享任务看板）默认打开（`defaultEnabled: true`，`maxTasks: 256`）。

## 安装

### 方式一：本地目录（推荐，无需发布）

```bash
git clone https://github.com/Sudoooo98s/dsh-plugins.git
```

然后在 DeepSeek Harness 中，插件管理器执行 `install_bundle`，`target` 填：

```
<克隆目录>/packages/multi-agent-team
```

（即本插件的目录绝对路径。）

### 方式二：npm 打包

```bash
cd packages/multi-agent-team
npm pack
```

得到 `dsh-plugins-multi-agent-team-1.0.0.tgz` 后，通过插件管理器安装该 tgz 所在目录。

## 使用

1. 安装后**开一个全新会话**，在预设选择器（输入框下方芯片，或「设置 → 默认预设」）中选择 **总指挥 (Team Lead)**。
2. 直接描述目标，例如：「做一个 TODO 应用，开发负责实现，产品经理负责出需求与验收清单」。
3. 总指挥会通过 `subagent` 派发 `developer` / `product-manager`，把任务记到共享看板（`team_task_*`），用 `send_message` 交接、`wait_agent` 等待结果，最终汇总。

## 自主性边界（诚实说明）

- 本 bundle **不创建后台常驻进程**，也没有定时轮询循环：各 agent 只在被触发时行动（root 被用户触发，子 agent 被 `subagent`/`send_message` 触发）。
- 共享任务看板用于协作与进度可见，是**协调辅助**，不能强制执行职责隔离或自动回收任务所有权。
- **「codex / opencode 充当角色」**：本版本未内置 codex/opencode 的独立 CLI 后端，角色由 `spawn`（进程内子 agent）+ 角色预设实现替代。

## 目录结构

```
multi-agent-team/
├── package.json         # bundle 清单（dsh.bundle.patch 指向 cordis.patch.yml）
├── cordis.patch.yml     # 三个预设 + agent-team 覆盖的实际定义
├── icon.svg             # 插件图标
├── locale/
│   ├── en.json          # 英文标题/描述
│   └── zh.json          # 中文标题/描述
└── README.md
```

## License

MIT
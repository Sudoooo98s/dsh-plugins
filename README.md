# DeepSeek Harness 插件合集

收录我为 [DeepSeek Harness](https://github.com) 开发的插件 bundle，每个插件位于 `packages/` 下的独立目录。

## 插件列表

| 插件 | 目录 | 说明 |
|---|---|---|
| [多智能体团队](packages/multi-agent-team/README.md) | `packages/multi-agent-team` | 总指挥派活、开发/产品经理自主协作的多角色预设 |

## 安装

每个插件都是 DeepSeek Harness bundle，装法都一样：

1. 打开 DeepSeek Harness 侧边栏的 **插件** 页 → 点 **添加插件**。
2. 在输入框填「安装地址」（三选一）：
   - **GitHub 直装**（monorepo 子目录）：`https://github.com/Sudoooo98s/dsh-plugins.git#path:packages/<插件目录名>`
   - **本地目录**：先 `git clone` 本仓库，再把 `<克隆目录>/packages/<插件目录名>` 的绝对路径填进去
   - **npm 包名**：插件发布到 npm 后直接填包名

例如安装「多智能体团队」：

```
https://github.com/Sudoooo98s/dsh-plugins.git#path:packages/multi-agent-team
```

各插件的完整说明见其自身 README。

## License

各插件分别声明其许可证，默认 MIT。
# REA 手游代码与资源恢复 · Codex Skill

从自有或授权的手游构建中分析和导出代码、图片、动画、音频与关卡，保留来源证据并验证结果。支持本地构建，也支持先按游戏名从 APKPure 查找 Android 构建。

## 安装

解压 ZIP，将整个 `rea-mobile-game-recovery` 文件夹复制到 Codex 用户级技能目录：设置了 `CODEX_HOME` 时使用其下的 `skills`；否则使用 `~/.codex/skills`。请勿只复制 `SKILL.md`，或多嵌套一层同名目录。已有同名 skill 时先备份，再替换。

安装后的结构应为：

```text
skills/
└── rea-mobile-game-recovery/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── assets/icon.svg
    ├── references/recovery-workflow.md
    └── README.md
```

在 Codex 新建会话；若技能列表尚未刷新，重启 Codex。用下面的提示词调用：

```text
使用 $rea-mobile-game-recovery，分析我提供的 game.apk，恢复代码、图片、动画、音频和关卡。输出放在当前工作区。
```

也可以提供本地构建目录、XAPK、IPA、WebGL 或微信小游戏构建。只提供游戏名时，将核对发行商、包名和版本后查找可下载的 Android 构建。

## 依赖与边界

- 这是技能指令包，不包含 REA、游戏构建或第三方导出软件。其他人可复制安装，但仍需自己的 Codex 环境与相应工具权限。
- 用户指定目录优先。Windows 默认依次尝试 `D:\REA\游戏名\`、`E:\REA\游戏名\`、`F:\REA\游戏名\`，D/E 盘不存在或不可写时自动尝试 F 盘；三者都不可用时回退到当前工作区的 `REA/游戏名/`。macOS/Linux 默认使用工作区；WSL 核实挂载后按 D → E → F 顺序尝试，均不可用时回退到 WSL 工作区。
- 技能先检查当前环境的 REA MCP/CLI。缺少 REA 时依据 [官方安装说明](https://github.com/morluto/rea) 配置；官方当前入口是 `npx rea-agents setup`，选择 Codex。需要 Node.js/npm，实际版本要求以官方说明为准。安装位置应在待分析项目之外。
- 资源导出依赖目标引擎、格式和本机工具。反编译结果、元数据与有依据的行为重建会分别标注，不保证恢复原始源码或完整可运行工程。
- 输入样本、配置和日志留在实际分析环境，不随本技能包分发。分析默认只读、离线；下载构建和安装依赖需要网络。

## 分享

把完整 ZIP 发给其他人，对方按上面的步骤安装即可。安装该 ZIP 不需要访问原始 ChatGPT skill 链接。本包未发布到在线技能市场。

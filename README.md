# zcode-deepseek-eye

为 DeepSeek 等不具备视觉能力的模型"借一双眼睛"：收到图片时自动委派视觉子 Agent 读图并回报；若主模型本身支持视觉，则不触发子 Agent，避免额外开销。

仅适配 ZCode，请勿用于其他智能体。



## 怎么装（二选一）

### 方式 A：说一句话（推荐，全平台）

1. 安装 skill（二选一）：
   - **让 AGENT帮你装**：请帮我安装这个skill `https://github.com/50kg/zcode-deepseek-eye` ；
   - **手动装**：把仓库里 `skills/setup-vision-helper/` 文件夹复制到 `~/.zcode/skills/`（Windows：`C:\Users\你的用户名\.zcode\skills\`）；
2. 在 ZCode 设置里添加两个模型：主模型（deepseek）+ 一个支持图片的模型（qwen3-vl-flash 或 其他），各自填好 API Key；
3. **完全退出 ZCode 再重开**（不是新开窗口）；
4. 新会话里选择 "DeepSeek"，然后输入：**`帮我配置视觉助手`**，按提示选一下眼睛模型；
5. 再重启一次，贴张图试试，测试没问题后本skill可以移除，不影响配置结果；

想删的时候，新会话输入 **`删除视觉助手`** 就行。

### 方式 B：全手动

如果你不想装 skill 也不想跑脚本，手动也能配：

1. 在 ZCode 设置里添加主模型 + 眼睛模型（填好 API Key）；
2. 设置 → **Subagents** 新建一个子代理：
   - 名称：`vision-helper`
   - 模型：选你的**眼睛模型**（不要选"跟随主模型"）
   - 系统提示词：`你是视觉助手。用 Read 工具读取图片路径，描述图片内容并回答问题，最后用文字总结返回。`
3. 把 `templates/agents-rule.md.snippet` 里的内容追加到 `~/.zcode/AGENTS.md`（没有这个文件就新建一个）；
4. 重启 ZCode，贴图测试。

**手动配好之后，贴图时照样会自动调 vision-helper**——只要子代理和 AGENTS.md 规则都在就行。skill 只是"自动帮你配"的工具，手动配完就不用跑它了。

## 常见问题

- **眼睛选错了？** 重跑一遍配置换个模型就行。
- **花了谁的钱？** 视觉调用走你自己的 API Key，项目本身不存任何密钥。
- **配完一定要完全退出 ZCode 再重开**（不是新开窗口）。配置、子代理、规则都是启动时读取的，不重启看不到效果。
- **删除视觉助手后还是会调用子代理** 清理配置文件 ≠ 清理旧会话的上下文。旧会话里 agent 还带着"图片要交给 vision-helper"的旧规则和历史记忆，必须开全新会话或手动描述不使用vision-helper子agent

## 目录结构

```
zcode-deepseek-eye/
├── README.md                 # 本文件
├── LICENSE
├── templates/                # 手写配置用的模板
│   ├── vision-helper.md.tpl
│   └── agents-rule.md.snippet
└── skills/
    └── setup-vision-helper/
        └── SKILL.md          # "帮我配置视觉助手" / "删除视觉助手"
```

## License

MIT

# 钟馗捉虫 (`zhongkui-bug-hunter`)

> 专治 AI 编程工具修 Bug「按下葫芦浮起瓢、下游贴膏药、自己改完自己夸」的 4 岗独立隔离捉虫 Skill。

---

## 核心特性

1. **4 岗严格闭环（支持 Subagent 物理隔离）**：
   - **岗位 1 · 病症提炼员（只读）**：剥离情绪与噪音，锁定触发路径、预期、实际异常与关联数据流。
   - **岗位 2 · 根因分析师（只读）**：第一性原理溯源调用链与边界（空值、并发、断网、极限数值），输出根治方案（多方案时先交用户拍板）。
   - **岗位 3 · 代码修复员（可写）**：只在公共源头精准修复，最小改动，不扩散需求。
   - **岗位 4 · 审查与结果复核员（只读独立裁判）**：**白盒代码/隐患审查**（自动识别语言跑静态检查/单测）+ **黑盒结果复核**（对照原始病症核验回归）。
2. **三条工程铁律**：
   - **严禁下游打补丁**：拒绝 `try/catch` 吞错、加 `sleep` 容差或 UI 层 `if` 特判掩盖上游缺陷。
   - **严禁兜底假数据与猜词**：不私自填补 Mock 数据或默认值掩盖空值问题。
   - **最多打回 2 轮熔断机制**：发现明显代码错误或遗漏直接自动打回重修；连续 2 轮未通过或涉及业务取舍时，立即停手把证据与风险清单交给用户拍板，绝不死循环烧 Token。
3. **跨语言 & 跨工具通用**：
   - 不绑定具体编程语言（Python / TypeScript / Go / Rust / Swift / Java 等皆可自动适配）；
   - 在支持多 Agent 的工具（Antigravity、Claude Code、Codex、WorkBuddy 等）中自动拉起独立子 Agent 隔离对抗；单线程工具中按 4 阶段强制反证执行。

---

## 安装方法

将本仓库中的 `SKILL.md` 放入对应 AI 编程工具的 Skill 目录即可使用：

```bash
# 示例：安装到通用 ~/.agents/skills/ 目录
mkdir -p ~/.agents/skills/zhongkui-bug-hunter
curl -fsSL https://raw.githubusercontent.com/neopandat/zhongkui-bug-hunter/main/SKILL.md -o ~/.agents/skills/zhongkui-bug-hunter/SKILL.md
```

也可直接 `git clone` 到你的工具 `skills/` 目录下（如 `~/.claude/skills/`、`~/.codex/skills/`、`~/.gemini/config/skills/` 等）。

---

## 怎么触发

日常改错别字或小样式无需唤醒；遇到复杂、偶发或反复复发的疑难 Bug 时，直接说：

- `叫钟馗来查一下这个问题`
- `用钟馗捉虫流程彻底排查这个报错`

---

## License

[MIT](LICENSE)

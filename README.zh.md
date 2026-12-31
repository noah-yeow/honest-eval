# honest-eval（AI 防自欺回测与实验验证 Skill）

面向「AI + 规则 + 模板 + 脚本」混合系统的**防自欺回测与实验验证**技能包，适用于 Claude Code、Codex、Antigravity、Cursor 等支持 `SKILL.md` 规范的 AI 编程助手。

**语言:** [English](README.md) | 中文

---

## 为什么需要它？

改完一个 AI 技能、工作流模板、审稿提示词或检查脚本后，很容易掉进“测试全绿、实战翻车”的自欺陷阱：
- 拿测试代码零点几秒塞假数据跑全绿，却从没让干净的 AI 从零照着说明书真做一遍实验；
- 只拿历史错题测审稿人，不配正常好稿，结果上线后疯狂误报；
- 反复看着同一批考题调提示词，实际上只是让模型背了答案；
- 照搬大厂建几百条大题库，两周后维护不动直接烂尾。

`honest-eval` 把**历史回测**、**隔离沙盒盲测实验**和**元验证**浓缩成一份轻量 Skill + 一页极简实战模板，开箱即用。

## 核心内容

1. **考「干活方」（盲测沙盒实验）**：隔离沙盒从零盲测重跑（彻底剥离旧报告、git 历史、历史记忆和检查器源码）、过程轨迹复核、分切片守底线 + 日常负例，并强制交付 4 项过程账（耗时、改错轮数、说明书卡点、开盒对照差异）。
2. **考「抓错方」（历史回测成对考）**：先做错误分诊（代码能判的别花大模型判）、错题与好稿成对二元考并分开报 **真错抓出率（TPR）** 与 **好稿放行率（TNR）**、`Train / Dev / 冻结 Test` 三切防背答案、遮蔽事后结局、异构裁判隔离。
3. **考「验证本身」（突变与前向元实验）**：主动往好样本里埋“格式工整、深层逻辑翻车”的典型真错（突变注入实验）、防过约束体检、锁定版本后的新任务前向对照，以及小样本不吹统计显著性的底线。
4. **可持续的维护尺子**：单个微题库严格封顶 **20–30 条（60 秒扫完）**、分账汇报不混报，以及用不上就精简退场的退出线。

---

## 仓库结构

```text
skills/
├── honest-eval/                        # 英文版 Skill（适合英文工作流）
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── templates/eval-run-template.md  # 极简实战模板（英文）
└── honest-eval-zh/                     # 中文版 Skill（适合中文工作流）
    ├── SKILL.md
    ├── agents/openai.yaml
    └── templates/eval-run-template.md  # 极简实战模板（中文）
```

> 安装时按你的主要工作语言**二选一**即可（`honest-eval` 或 `honest-eval-zh`），避免双份同时触发。

---

## 安装使用

### 方式一：使用 Skills CLI（支持 Claude Code / Codex / Cursor 等）

```bash
# 安装中文版
npx skills add noah-yeow/honest-eval --skill honest-eval-zh

# 安装英文版
npx skills add noah-yeow/honest-eval --skill honest-eval
```

### 方式二：手动复制

克隆本仓库后，把 `skills/honest-eval-zh`（或 `skills/honest-eval`）复制到你所用工具的 skills 目录即可：
- **Claude Code**：`~/.claude/skills/honest-eval-zh` 或项目内 `.claude/skills/honest-eval-zh`
- **Codex / 通用 Agent Skills**：`~/.agents/skills/honest-eval-zh` 或项目内 `.agents/skills/honest-eval-zh`

---

## 极简实战模板

每次开跑回测或实验，直接复制附带的一页式模板填写即可：
- 中文模板：[`skills/honest-eval-zh/templates/eval-run-template.md`](skills/honest-eval-zh/templates/eval-run-template.md)
- 英文模板：[`skills/honest-eval/templates/eval-run-template.md`](skills/honest-eval/templates/eval-run-template.md)

## 使用示例

- “帮我给新改的审稿提示词设计一次历史回测：用 12 条历史错题+好稿成对测 TPR/TNR，并设计 2 个隐蔽突变实验。”
- “给这份新工作流模板做一次干净的盲测沙盒实验：挑一道真实历史原题，剥离旧报告和检查器源码，交给我 4 项过程账。”

## 许可证

[MIT](LICENSE)

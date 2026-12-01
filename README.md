# interactive-explainer

一个 WorkBuddy / CodeBuddy 技能（skill）：把"解释代码或概念"的回答渲染成**可点击的 tab 交互图**，而不是一大段纯文字。点标签切换主题，点开就能看到「作用 → 代码 → 逐项解释 → 实测 → 为什么」的完整讲解。

适合初学者，也适合任何人想把多层信息组织成可切换视图的场景。

## 效果

用户问“这段代码是干什么的”“讲透为什么”“做个能点的图”时，助手会输出一个 HTML widget：

- 顶部一排 tab（3–6 个），点击切换
- 每个 tab 内有固定六块：作用、签名/代码、逐项解释、关键代码、实测结果、为什么
- 颜色跟随 IDE 主题，宽度自适应，内容多时内部滚动

每个 tab 的实测结果必须是**真实跑出来的**，不许编；“为什么”块要给场景、错误做法对照或生活类比，不能只扔结论。

## 安装

把本仓库放到 skills 目录下（任选其一）：

| 范围 | 路径 |
|---|---|
| 用户级（所有项目可用，推荐） | `~/.workbuddy/skills/interactive-explainer/` |
| 项目级（团队共享） | `<项目>/.workbuddy/skills/interactive-explainer/` |

CodeBuddy 用户把 `.workbuddy` 换成 `.codebuddy` 即可。

克隆方式：

```bash
# 用户级
git clone https://github.com/cqz-111/interactive-explainer.git ~/.workbuddy/skills/interactive-explainer

# 项目级
git clone https://github.com/cqz-111/interactive-explainer.git <项目>/.workbuddy/skills/interactive-explainer
```

重启会话后技能自动生效，不需要额外配置。

## 用法

装好后正常提问即可，技能会根据触发条件自动启用。典型问法：

- “解释这段代码”
- “这个函数是干什么的”
- “为什么用队列不直接 yield，讲透一点”
- “把这段做成交互图”
- “把这个脚本的每一步展开讲”

也可以显式点名：`用 interactive-explainer 解释 xxx`。

## 目录结构

```
interactive-explainer/
├── SKILL.md                           必需：触发条件 + 完整工作流
├── assets/
│   └── tab-explainer-template.html    可复制的 HTML widget 骨架
└── references/
    └── content-patterns.md            每块内容的写作范式与常见错误
```

SKILL.md 是入口，保持精简；模板和写作范式按需加载，避免占用上下文。

## 自定义

想调整图的风格或内容结构，改这两处即可：

- `SKILL.md` 的 “Workflow” 段：改 tab 切法、内容块顺序、触发条件
- `assets/tab-explainer-template.html`：改 CSS 配色、布局、渲染逻辑

改完立刻生效（新开会话或重新触发技能）。

## 校验

用 skill-creator 自带的脚本检查结构是否合规：

```bash
python <skill-creator>/scripts/quick_validate.py <本目录>
```

通过会返回 `Skill is valid`。

## 许可

MIT，见 [LICENSE](LICENSE)。

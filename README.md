# Agent Design Router

> 给 AI Agent 的前端设计需求调度器：判断一个设计需求该交给哪个设计 Skill，本机缺这个 Skill 就先装上，再给承接者下达防同质化的执行要求。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill Version](https://img.shields.io/badge/version-1.3.1-green)](#)

## 解决什么问题

市面上的前端设计 Skill 有很多，能力高度重叠。用户只说「做个页面」「这个界面不好看」时，Agent 不知道该用哪个，最后往往退回模型自己的默认审美，做出来的页面都差不多。

本 Skill 是一份调度规则（`SKILL.md`）：

- **调度表**：按「任务性质（新建 / 改进 / 评审 / 动效）× 界面性质（营销页 / 产品界面 / 信息型长页 / 单组件）」点名 1 个主承接者。
- **缺失自动安装**：承接者没装时，从下表的上游仓库安装，然后再移交。
- **执行要求**：先出设计简报、避开被用滥的默认组合、对比类页面的写法、交付前截图验证。

## 调度的设计 Skill

| Skill | 用途 | 上游 |
|---|---|---|
| `frontend-design` | 单组件从零新建，先锁视觉方向 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) |
| `ui-ux-pro-max` | 产品界面、信息型长页从零新建，设计数据库 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `design-taste-frontend` | 营销页从零新建，反模板 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `impeccable` | 改进与评审，带子命令 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| `qiaomu-design` | 没有视觉方向时定方向，风格试衣间 | [joeseesun/qiaomu-design](https://github.com/joeseesun/qiaomu-design) |
| `emil-design-eng` | 动效与组件手感 | [emilkowalski/skills](https://github.com/emilkowalski/skills) |

不需要提前装全。Router 只在点名某个 Skill 且发现它缺失时才安装那一个，安装前会先告诉你。

## 安装

**方式 A：让 Agent 帮你装**

对你的 Agent（Claude Code / Codex / Proma 等）说：

> 帮我安装一个 skill：design-router。仓库地址 https://github.com/Shane0315/agent-design-router

**方式 B：手动安装**

```bash
git clone https://github.com/Shane0315/agent-design-router.git ~/.claude/skills/design-router
```

Codex 等其他 harness 换成各自的全局技能目录，文件夹名保持 `design-router`。

## 使用

装好后直接提设计需求即可，例如：

- 「帮我做一个咖啡品牌的落地页」
- 「这个后台的设置页太乱了，帮我改改」
- 「做一个三款相机的选购对比页」

Agent 会先输出一行判定，例如：

> 🎯 判定：改进已有 × 产品向 → 交给 `impeccable` audit

## License

[MIT](LICENSE)。被调度的各个设计 Skill 遵循各自仓库的许可证。

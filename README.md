<div align="center">

# 前夫/前妻.skill

> *“结束了，但 TA 的说话方式还刻在你脑子里；你想要一个更干净、更清醒的告别方式。”*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://python.org)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-green)](https://agentskills.io)

<br>

前夫/前妻分开了，但你还记得 TA 的语气？<br>
你不想再被旧聊天拉回去，却又总被记忆撞上？<br>
你需要的是**更强的边界**，而不是再一次心软。<br>

**把复杂的情绪收束成一个可控的 Skill：帮助你清理、归档、断舍离。**

<br>

提供前夫/前妻（也可用于前伴侣）的聊天记录 + 主观描述<br>
生成一个**高度贴近 TA 的数字人格 Skill**<br>
用于回忆、梳理与边界训练——而不是纠缠

[数据来源](#支持的数据来源) · [安装](#安装) · [使用](#使用) · [模式](#模式) · [效果示例](#效果示例) · [详细安装说明](INSTALL.md) · [**English**](README_EN.md)

</div>

---

## 支持的数据来源

> 目前还是前夫/前妻.skill 的 beta 版本，后续会有更多来源支持，请多多关注！

| 来源 | 消息记录 | 备注 |
|------|:-------:|------|
| 微信（全自动） | ✅ SQLite | Windows / macOS，只需微信桌面端登录 + 提供 TA 的微信名，全自动解密提取 |
| iMessage（全自动） | ✅ SQLite | macOS 用户，提供手机号或 Apple ID 即可，全自动读取 |
| 图片 / 截图 | ✅ | 手动上传 |
| 直接粘贴文字 | ✅ | 手动输入 |

---

## 安装

### OpenClaw（推荐）

> **推荐使用 [OpenClaw](https://openclaw.io)**，配合微信 / Telegram 等消息软件的消息转发功能，可以直接在聊天窗口和前夫/前妻的数字人格对话，体验更沉浸。

```bash
git clone https://github.com/titanwings/ex-skill ~/.openclaw/workspace/skills/create-ex
```

### Claude Code

> Claude Code 从 **git 仓库根目录** 的 `.claude/skills/` 查找 skill。请在正确的位置执行。

```bash
# 安装到当前项目（在 git 仓库根目录执行）
mkdir -p .claude/skills
git clone https://github.com/titanwings/ex-skill .claude/skills/create-ex

# 或安装到全局（所有项目都能用）
git clone https://github.com/titanwings/ex-skill ~/.claude/skills/create-ex
```

### 依赖（可选）

```bash
pip3 install -r requirements.txt
```

> 微信自动采集支持 Windows 和 macOS，桌面端微信保持登录即可；iMessage 需要 macOS。详见 [INSTALL.md](INSTALL.md)

---

## 使用

在 OpenClaw 或 Claude Code 中输入：

```
/create-ex
```

按提示输入前夫/前妻称呼、基本信息（性别、年龄、星座）、性格标签（MBTI、依恋风格），然后导入聊天记录。所有字段均可跳过，仅凭描述也能生成。

完成后用 `/{slug}` 和 TA 对话。

### 管理命令

| 命令 | 说明 |
|------|------|
| `/list-exes` | 列出所有前夫/前妻 Skill |
| `/{slug}` | 和 TA 对话 |
| `/move-on {slug}` | 删除一个 Skill（彻底放下） |
| 说「追加记录」 | 导入更多聊天记录，增量更新人格 |
| 说「这不对，TA 不会这样」 | 纠正行为，写入 Correction 层 |
| 说「查看版本历史」 | 查看所有版本 |
| 说「回滚到 v2」 | 回滚到历史版本 |

> `/move-on` 是删除的温柔别名：不是为了留住谁，而是帮你认真告别。

---

## 模式

> 所有模式都以**保护你的情绪边界**为目的。它们只作用于你的输入与输出，不会追踪、骚扰或影响任何他人。

| 模式 | 目的 | 行为特征 |
|------|------|---------|
| **回忆模式** | 低强度回忆与复盘 | 允许柔和对话、保留情绪起伏 |
| **理性模式** | 明确边界、减少反刍 | 回答更克制、减少情绪勾连 |
| **坟前模式**（情感断舍离） | 强力断联与归档 | 自动归档过往、屏蔽触发词、输出最少化、提示你转向当下 |

> **“坟前模式”仅为情绪隐喻**，表示“把过往埋入档案、停止反复挖掘”。本项目不支持也不鼓励任何形式的伤害、威胁或仇恨言论。

---

## 效果示例

> 输入：`男 31，摩羯座，INTJ，回避型依恋，在一起六年，离婚八个月`

**深夜又想起 TA**

```
你              ❯ 我是不是还没放下

前夫/前妻.skill  ❯ 你只是还在整理过去，不代表你要回去。
```

**翻到以前的照片**

```
你              ❯ 还记得那次旅行吗

前夫/前妻.skill  ❯ 记得。但那段已经结束了，我们都该往前走。
```

**吵架模式**

```
你              ❯ 你是不是又开始冷处理

前夫/前妻.skill  ❯ 我需要空间。
                 ❯ 现在不谈。
```

**坟前模式（情感断舍离）**

```
你              ❯ 开启坟前模式

前夫/前妻.skill  ❯ 已为你归档过往记录并降低触发提醒。
                 ❯ 如果你愿意，我们把注意力放回今天。
```

---

## 功能特性

### 生成的 Skill 结构

每个前夫/前妻 Skill 由两部分组成，共同驱动输出：

| 部分 | 内容 |
|------|------|
| **Part A — Relationship Memory** | 关系记忆：你们去过的地方、共同的梗、冲突模式、重要时间线 |
| **Part B — Persona** | 6 层性格结构：核心模式 → 身份 → 表达风格 → 情感行为 → 冲突边界 → 雷区 |

运行逻辑：`收到消息 → 检查核心模式 → 调取关系记忆 → 判断当前情绪状态 → 用 TA 的方式输出`

**Persona 的 6 层结构：**

| 层级 | 内容 |
|------|------|
| **Layer 0 — 核心模式** | 最高优先级硬规则，TA 最本质的行为模式，任何情况下不得违背 |
| **Layer 1 — 身份** | 星盘解读（日/月/升/金/火/水）+ MBTI 认知功能 + 九型 + 依恋风格 |
| **Layer 2 — 表达风格** | 口头禅、高频词、招牌 emoji、不同状态下的说话方式 |
| **Layer 3 — 情感行为** | 如何表达在乎、不满、道歉、说“喜欢” |
| **Layer 4 — 冲突与边界** | 冲突触发链、冷战模式、和解信号、硬边界 |
| **Layer 5 — 雷区** | 不喜欢什么、什么时候会消失、消失前的预兆、重新出现的方式 |

### 支持的标签

**依恋风格**：安全型 · 焦虑型 · 回避型 · 混乱型（恐惧回避型）

**关系特质**：话少但在乎 · 高冷装 · 行动派 · 需要空间 · 道歉困难户 · 占有欲强 · 情绪化 · 理性到冷漠 · 嘴硬心软 · 只读不回 · 已读乱回 …

**星盘**：完整支持太阳/月亮/上升/金星/火星/水星 × 12 星座解读

**MBTI**：支持 16 型 + 8 种主导认知功能（Fi/Fe/Ti/Te/Ni/Ne/Si/Se）+ 九型人格 1-9 + 翼型

**性别与关系**：支持所有性别认同与关系类型，包括非二元、同性关系

### 进化机制

- **追加记录** → 自动分析增量 → merge 进 Persona，不覆盖已有结论
- **对话纠正** → 说「TA 不会这样」→ 写入 Correction 层，立即生效
- **版本管理** → 每次更新自动存档，支持回滚到任意历史版本
- **多前夫/前妻支持** → 无数量上限，每个独立存储，互不干扰

### 边界与安全

- 仅用于**自我情绪管理与回顾**，不用于追踪、骚扰或影响任何他人
- 所有模式都不输出威胁、仇恨或伤害性内容
- 若情绪长期失控，建议寻求专业帮助（心理咨询/支持系统）

---

## 项目结构

本项目遵循 [AgentSkills](https://agentskills.io) 开放标准，整个 repo 就是一个 skill 目录：

```
create-ex/
├── SKILL.md              # skill 入口（官方 frontmatter）
├── prompts/              # Prompt 模板
│   ├── intake.md         #   对话式信息录入（含星盘/MBTI/依恋解读表）
│   ├── chat_analyzer.md  #   聊天记录分析
│   ├── persona_analyzer.md #  综合分析，输出结构化人格数据
│   ├── persona_builder.md #   persona.md 六层结构模板
│   ├── merger.md         #   增量 merge 逻辑
│   └── correction_handler.md # 对话纠正处理
├── tools/                # Python 工具
│   ├── wechat_decryptor.py   # 微信 PC 端数据库解密
│   ├── wechat_parser.py      # 微信 / iMessage 聊天记录提取
│   ├── skill_writer.py       # Skill 文件管理
│   └── version_manager.py    # 版本存档与回滚
├── exes/                 # 生成的 Skill（gitignored）
├── docs/PRD.md
├── requirements.txt
└── LICENSE
```

---

## 注意事项

- **聊天记录质量决定 Skill 质量**：真实聊天记录 + 主观描述 > 仅手动描述
- 建议优先导入：**冲突记录** > **日常闲聊** > **甜蜜时期**（冲突最能暴露真实性格）
- 微信全自动采集：Windows / macOS，桌面端微信保持登录，提供微信名即可
- iMessage 全自动采集：macOS，提供手机号或 Apple ID 即可
- 支持 LGBT+，性别字段支持所有性别认同与代词
- 可以建任意多个前夫/前妻，没有数量限制
- 目前还是一个 demo 版本，如果有 bug 请多多提 issue！

---

## 推荐的聊天记录导出工具

> 自动解密功能目前仍在完善中，可能存在一些小 bug。如果自动解密失败，可以先用以下开源工具手动导出聊天记录，再粘贴或导入到本项目中使用。

以下工具为独立的开源项目，本项目不包含它们的代码，仅在解析器中适配了它们的导出格式：

| 工具 | 平台 | 说明 |
|------|------|------|
| [WeChatMsg](https://github.com/LC044/WeChatMsg) | Windows | 微信聊天记录导出，支持多种格式 |
| [PyWxDump](https://github.com/xaoyaoo/PyWxDump) | Windows | 微信数据库解密导出 |
| [留痕](https://github.com/greyovo/留痕) | macOS | 微信聊天记录导出（Mac 用户推荐） |

> 工具信息来自 [@therealXiaomanChu](https://github.com/therealXiaomanChu)，感谢各位开源作者，一起助力赛博永生！

---

## Star History

<a href="https://www.star-history.com/?repos=titanwings%2Fex-skill&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=titanwings/ex-skill&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=titanwings/ex-skill&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/image?repos=titanwings/ex-skill&type=date&legend=top-left" />
 </picture>
</a>

---

<div align="center">

MIT License © [titanwings](https://github.com/titanwings)


</div>

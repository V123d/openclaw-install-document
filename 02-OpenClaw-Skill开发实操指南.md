# OpenClaw Skill 开发实操指南

> **Skill 是什么？** OpenClaw 的技能（Skill）就像手机里的 APP——每个 Skill 给 AI 助手增加一种新能力。比如装了"Gmail Skill"，AI 就能帮你收发邮件；装了"GitHub Skill"，它就能帮你管代码仓库。
>
> **核心特点：** Skill 本质上是一个用自然语言（英文）写的 Markdown 文件，告诉 AI "怎么做某件事"。不需要传统的编程基础！

---

## 📋 目录

1. [理解 Skill 的基本结构](#一理解-skill-的基本结构)
2. [必备热门 Skill 推荐](#二必备热门-skill-推荐)
3. [从哪获取 Skill](#三从哪获取-skill)
4. [如何安装新的 Skill](#四如何安装新的-skill)
5. [如何制作自己的 Skill](#五如何制作自己的-skill)
6. [发布你的 Skill 到社区](#六发布你的-skill-到社区)
7. [安全注意事项](#七安全注意事项)

---

## 一、理解 Skill 的基本结构

> **这一段能让你了解：** Skill 到底长什么样，核心文件是什么。

一个 Skill 就是一个文件夹，最核心的文件就一个：`SKILL.md`。

```
my-awesome-skill/
├── SKILL.md           ← 核心文件，用自然语言写的指令
├── scripts/           ← 可选，辅助脚本（Python/JS/Shell 等）
│   ├── fetch_data.py
│   └── process.sh
└── resources/         ← 可选，参考资料、模板等
    └── template.json
```

### `SKILL.md` 文件格式

```markdown
---
name: "我的技能名称"
description: "一句话说明这个技能干什么"
---

# 技能指令

你是一个 XXX 助手。当用户让你做 YYY 时，你应该：

1. 首先检查 ZZZ...
2. 然后执行 AAA...
3. 最后返回 BBB...

## 注意事项
- 不要做 CCC...
- 如果遇到 DDD 情况，应该 EEE...
```

> **关键点：** `---` 之间是 YAML 元数据（名称和描述），下面是纯自然语言指令。AI 会按照你写的指令去执行任务。

---

## 二、必备热门 Skill 推荐

以下是社区公认最实用的 Skill，按用途分类：

### 🔥 通用生产力（强烈推荐安装）

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **Capability Evolver** | ClawHub 下载量最高！让 AI 自动学习和优化自身能力 | `clawhub install capability-evolver` |
| **Self-Improving Agent** | ClawHub 星标最高！记录错误和用户偏好，越用越聪明 | `clawhub install self-improving-agent` |
| **GOG (Google Workspace)** | 统一管理 Gmail、日历、Drive、Docs、Sheets | `clawhub install gog` |
| **Summarize** | 总结网页、PDF、文档、音频内容 | `clawhub install summarize` |
| **Tavily Web Search** | AI 优化的网页搜索，返回结构化搜索结果 | `clawhub install tavily-search` |

### 🛠️ 开发者工具

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **GitHub** | 完整 GitHub CLI 集成，管理 Issues、PR、Repos | `clawhub install github` |
| **AutoCode Reviewer** | 自动审查 PR 代码，检测问题和风格违规 | `clawhub install autocode-reviewer` |
| **TestGenius** | 自动生成单元测试代码 | `clawhub install testgenius` |
| **BugHunter** | 智能 Debug 辅助 | `clawhub install bughunter` |
| **GitMaster** | 自动化 Git 工作流（分支、Rebase、Cherry-pick） | `clawhub install gitmaster` |
| **DocWizard** | 从代码自动生成 README 和 API 文档 | `clawhub install docwizard` |

### 🌐 浏览器与自动化

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **AgentBrowser** | 浏览器自动化，导航网页、填表、抓取数据 | `clawhub install agentbrowser` |
| **WACLI** | "瑞士军刀"命令行工具，多用途自动化 | `clawhub install wacli` |
| **Casual Cron** | 用自然语言创建定时任务（比如"每天早上8点发邮件"） | `clawhub install casual-cron` |

### 📝 知识管理

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **2nd Brain** | 个人知识库，自动捕获和检索信息 | `clawhub install 2nd-brain` |
| **BrainDB** | 给 AI 持久化语义记忆，跨会话记住信息 | `clawhub install braindb` |
| **Fast.io** | 持久文件存储和 RAG 检索，解决 AI "失忆"问题 | `clawhub install dbalve/fast-io` |
| **Session Logs** | 搜索分析历史对话日志 | `clawhub install session-logs` |

### 📧 通讯与社交

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **Agent Mail** | 给 AI 一个专属邮箱 | `clawhub install agent-mail` |
| **AA (Auto Answer)** | 自动回复 Gmail 邮件 | `clawhub install aa` |
| **Humanizer** | 将 AI 写作风格改写成更自然的人类风格 | `clawhub install humanizer` |

### 🎮 生活娱乐

| Skill 名称 | 功能说明 | 安装命令 |
|------------|---------|---------|
| **Agent RPG** | 把 AI 变成角色扮演游戏主持人 | `clawhub install agent-rpg` |
| **Diet Tracker** | 饮食记录和营养分析 | `clawhub install diet-tracker` |
| **Fasting Tracker** | 间歇性断食追踪 | `clawhub install fasting-tracker` |

---

## 三、从哪获取 Skill

### 官方渠道

| 渠道 | 说明 | 地址 |
|------|------|------|
| **ClawHub（官方技能市场）** | 最大的 Skill 平台，5400+ 技能 | 通过 `clawhub` CLI 命令访问 |
| **awesome-openclaw-skills** | GitHub 上的精选 Skill 索引，分类清晰 | [github.com/VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) |
| **OpenClaw 官方仓库** | 内置的核心 Skill | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |

### 社区渠道

| 渠道 | 说明 |
|------|------|
| **GitHub 搜索** | 搜索 `openclaw skill` 关键词，大量个人开发的 Skill |
| **Reddit r/openclaw** | 社区讨论和 Skill 分享 |
| **OpenClaw Discord** | 官方 Discord 社区，有 #skills 频道 |

---

## 四、如何安装新的 Skill

### 方法一：ClawHub CLI 安装（最简单）

1. **搜索 Skill（可选）：**
   ```bash
   clawhub search <关键词>
   ```

2. **安装 Skill：**
   ```bash
   clawhub install <skill-slug>
   ```
   例如：
   ```bash
   clawhub install tavily-search
   clawhub install clawhub/autocode-reviewer
   clawhub install xixihhhh/nano-banana-2-skill
   ```

3. **重启 OpenClaw 使 Skill 生效：**
   ```bash
   # Skill 安装后可能需要重启网关
   openclaw restart
   ```

> Skill 默认安装到 `~/.openclaw/skills/` 目录。

### 方法二：用 npx 安装（DigitalOcean 等环境）

```bash
npx clawhub install <skill-slug>
```

### 方法三：手动安装

1. 从 GitHub 下载或克隆 Skill 仓库
2. 将整个 Skill 文件夹复制到 `~/.openclaw/skills/` 目录
3. 重启 OpenClaw

### 方法四：对话式安装（适合不想敲命令的用户）

直接在聊天中告诉你的 AI 助手：

> "请帮我从 ClawHub 安装一个叫 summarize 的 Skill"

OpenClaw 会自动执行安装命令。

---

## 五、如何制作自己的 Skill

> **这一节适合：** 想让 AI 完成特定私有任务的用户。比如"每天自动爬取某个网站的数据并发报告"。

### 第 1 步：明确你的 Skill 要解决什么问题

**这一步能干什么：** 想清楚需求，避免跑偏。

问自己几个问题：
- 这个 Skill 的输入是什么？（用户的一句话命令？一个文件？）
- 处理过程是什么？（调 API？执行脚本？计算数据？）
- 输出是什么？（一段文字回复？一个文件？一条消息？）

**示例：** 我想做一个"每日新闻摘要" Skill
- 输入：用户说"给我今天的新闻摘要"
- 处理：调用新闻 API，获取今日头条
- 输出：整理成表格回复给用户

### 第 2 步：创建 Skill 文件夹

```bash
mkdir -p ~/.openclaw/skills/daily-news-digest
cd ~/.openclaw/skills/daily-news-digest
```

### 第 3 步：编写核心文件 `SKILL.md`

```bash
touch SKILL.md
```

用文本编辑器打开，写入内容：

```markdown
---
name: "Daily News Digest"
description: "自动获取每日新闻摘要并以表格形式呈现"
---

# Daily News Digest Skill

当用户请求今日新闻或新闻摘要时，按以下步骤执行：

## 触发条件
- 用户提到"新闻"、"news"、"今日头条"、"新闻摘要"等关键词

## 执行步骤
1. 调用 NewsAPI（https://newsapi.org）获取今日中文头条新闻
2. 提取每条新闻的：标题、来源、发布时间、摘要
3. 整理成 Markdown 表格格式
4. 最多展示 10 条新闻
5. 在末尾附上"数据来源：NewsAPI"

## 输出格式示例
| # | 标题 | 来源 | 时间 |
|---|------|------|------|
| 1 | XXX大事件 | 新华社 | 10:00 |

## 注意事项
- 如果 API 调用失败，告知用户并建议稍后重试
- 不要编造新闻，只展示 API 返回的真实数据
- 优先展示重要度高的新闻
```

### 第 4 步：（可选）编写辅助脚本

如果 Skill 需要复杂逻辑（比如调用 API），可以写辅助脚本：

```bash
mkdir scripts
```

创建 `scripts/fetch_news.py`：

```python
#!/usr/bin/env python3
"""从 NewsAPI 获取今日新闻的辅助脚本"""

import json
import sys
from urllib.request import urlopen, Request
from datetime import datetime


def fetch_top_headlines(api_key: str, country: str = "cn") -> list[dict]:
    """获取指定国家的头条新闻
    
    Args:
        api_key: NewsAPI 的 API 密钥
        country: 国家代码，默认 cn（中国）
    
    Returns:
        新闻列表，每项包含 title, source, publishedAt, description
    """
    url = f"https://newsapi.org/v2/top-headlines?country={country}&apiKey={api_key}"
    req = Request(url, headers={"User-Agent": "OpenClaw-News-Skill/1.0"})
    
    try:
        with urlopen(req) as response:
            data = json.loads(response.read().decode())
            return data.get("articles", [])[:10]
    except Exception as e:
        print(f"Error fetching news: {e}", file=sys.stderr)
        return []


if __name__ == "__main__":
    api_key = sys.argv[1] if len(sys.argv) > 1 else "YOUR_API_KEY"
    articles = fetch_top_headlines(api_key)
    print(json.dumps(articles, ensure_ascii=False, indent=2))
```

然后在 `SKILL.md` 中引用这个脚本：
```markdown
## 辅助脚本
如果需要获取实时新闻数据，运行以下脚本：
`python3 scripts/fetch_news.py <API_KEY>`
```

### 第 5 步：测试你的 Skill

1. 确保 Skill 文件夹在 `~/.openclaw/skills/` 路径下
2. 重启 OpenClaw：
   ```bash
   openclaw restart
   ```
3. 在聊天中测试：发送"给我今天的新闻摘要"
4. 观察 AI 是否按照你写的指令执行
5. 根据测试结果调整 `SKILL.md` 中的指令

> [!TIP]
> **调试技巧：** 如果 AI 行为不符合预期，通常是 `SKILL.md` 里的指令不够明确。把指令写得更具体（就像给一个新同事写操作文档那样），AI 的执行效果就会越好。

### 第 6 步：迭代优化

Skill 开发是一个迭代过程：
1. **写指令** → 测试 → 发现问题 → **改指令** → 再测试
2. 常见优化方向：
   - 让触发条件更精准
   - 让错误处理更完善
   - 让输出格式更美观
   - 加入边界情况处理

---

## 六、发布你的 Skill 到社区

> 如果你觉得自己的 Skill 对其他人也有用，可以发布到 ClawHub！

### 第 1 步：准备你的 Skill

确保 Skill 文件夹结构完整：
```
my-skill/
├── SKILL.md          ← 必需
├── README.md         ← 推荐，向用户说明用法
├── LICENSE           ← 推荐，声明开源协议
└── scripts/          ← 可选
```

### 第 2 步：发布到 ClawHub

```bash
clawhub publish my-skill
```

### 第 3 步：发布到 GitHub

1. 在 GitHub 上创建新仓库
2. 将 Skill 代码推送上去
3. 在仓库描述中加上 `openclaw-skill` 标签，方便别人搜到

---

## 七、安全注意事项

> [!CAUTION]
> Skill 会赋予 AI 访问你系统资源的权限，安全问题必须重视！

1. **安装前审查：** 只安装来自可信发布者、高下载量的 Skill
2. **最小权限：** Skill 要什么权限就给什么，不要多给
3. **沙盒运行：** 建议在 Docker 容器中运行 OpenClaw，限制 Skill 的系统访问
4. **启用日志：** 开启完整日志记录，监控 AI 的每一步操作
5. **隔离测试：** 新 Skill 先在测试环境跑一段时间，确认安全再部署到生产环境

---

## 📖 参考资源

| 资源 | 地址 |
|------|------|
| OpenClaw 官方仓库 | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |
| awesome-openclaw-skills | [github.com/VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) |
| OpenClaw 官方文档 | [open-claw.me](https://open-claw.me) |
| Skill 开发教程 (DataCamp) | [datacamp.com](https://www.datacamp.com) 搜索 "OpenClaw skill development" |
| ClawHub 技能市场 | 通过 `clawhub search <关键词>` 命令浏览 |

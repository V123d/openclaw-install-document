# OpenClaw 完整部署手册（新手向）

> **OpenClaw 是什么？** 一个开源的 AI 智能体平台，可以在你自己的电脑或服务器上运行。它把 AI 大模型（如 ChatGPT、Claude、Gemini、DeepSeek 等）连接到你的消息软件（飞书、Telegram、Discord、WhatsApp 等），让 AI 帮你自动完成日常任务——发邮件、整理文件、写代码、管日程、控制智能家居，几乎无所不能。
>
> **GitHub 官方仓库：** [https://github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) ⭐ 210k+ Stars

---

## 📋 目录

1. [部署前的准备工作](#一部署前的准备工作)
2. [Windows 系统安装](#二windows-系统安装完整步骤)
3. [Mac 系统安装](#三mac-系统安装完整步骤)
4. [Docker 方式安装（通用）](#四docker-方式安装通用)
5. [云服务器一键部署（推荐生产环境）](#五云服务器一键部署推荐生产环境)
6. [连接飞书（Lark / Feishu）](#六连接飞书lark--feishu)
7. [连接其他社交平台](#七连接其他社交平台)
8. [常见问题排查](#八常见问题排查)

---

## 一、部署前的准备工作

> **这一步的目的：** 确保你的系统满足最低要求，并准备好必要的"钥匙"。

### 你需要准备的东西

| 准备项 | 说明 | 怎么获取 |
|--------|------|----------|
| **Node.js ≥ 22** | OpenClaw 的运行环境 | 下面安装步骤会自动帮你装 |
| **LLM API Key** | AI 大模型的"钥匙" | 从 OpenAI / Anthropic / DeepSeek 等官网注册获取 |
| **Bot Token**（可选） | 社交平台机器人令牌 | 各平台开发者后台获取（后面会详细说） |

### 支持的 AI 大模型

| 大模型厂商 | 模型示例 | 获取 API Key 地址 |
|-----------|---------|-------------------|
| OpenAI | GPT-4o, GPT-4 | https://platform.openai.com/api-keys |
| Anthropic | Claude 3.5 Sonnet | https://console.anthropic.com/ |
| Google | Gemini Pro | https://ai.google.dev/ |
| DeepSeek | DeepSeek-V3 | https://platform.deepseek.com/ |
| 本地模型 | 通过 Ollama 运行 | https://ollama.com/ |

---

## 二、Windows 系统安装（完整步骤）

> [!IMPORTANT]
> Windows 用户**强烈建议**使用 WSL2（Windows 子系统 Linux），因为 OpenClaw 底层依赖很多 Linux 特性。直接在 Windows 原生环境运行会遇到很多兼容性问题。

### 第 1 步：安装 WSL2

**这一步的目的：** 在 Windows 里装一个迷你 Linux 系统，让 OpenClaw 跑得更稳。

1. 以**管理员身份**打开 **PowerShell**（右键开始菜单→选"终端(管理员)"或"PowerShell(管理员)"）
2. 执行以下命令：
   ```powershell
   wsl --install
   ```
3. **等待安装完成**，系统会自动安装 Ubuntu 发行版
4. **重启电脑**
5. 重启后，Windows 会自动弹出 Ubuntu 终端窗口，要求你：
   - 设置一个 Linux 用户名（比如 `openclaw`）
   - 设置密码（输入时看不到字符，这是正常的）

> **验证 WSL2 是否安装成功：** 打开 PowerShell 输入 `wsl --list --verbose`，看到 Ubuntu 且 VERSION 为 2 就说明成功了。

### 第 2 步：在 WSL2 Ubuntu 中安装 Node.js

**这一步的目的：** 安装 OpenClaw 需要的运行环境。

1. 打开 Ubuntu 终端（开始菜单搜索 "Ubuntu"）
2. 更新系统包：
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
3. 安装 NVM（Node 版本管理器）：
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
   ```
4. **关闭终端再重新打开**（让 NVM 生效）
5. 安装 Node.js 22：
   ```bash
   nvm install 22
   ```
6. 验证安装：
   ```bash
   node --version
   # 应该显示 v22.x.x 或更高
   ```

### 第 3 步：安装 OpenClaw

**这一步的目的：** 正式把 OpenClaw 装到你的电脑上。

在 Ubuntu 终端中执行**一键安装脚本**：
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

> 这个脚本会自动：
> - 检查并安装所需依赖
> - 创建 OpenClaw 工作目录
> - 下载 OpenClaw 最新版本

### 第 4 步：交互式配置（Onboarding）

**这一步的目的：** 告诉 OpenClaw 用哪个 AI 模型、连接哪些社交平台。

```bash
openclaw onboard
```

配置向导会引导你完成：
1. **选择 AI 提供商** → 选你有 API Key 的那个（比如 OpenAI）
2. **输入 API Key** → 粘贴你准备好的 Key
3. **配置 Agent 人设** → 给你的 AI 助手起名字、设定性格
4. **绑定消息渠道** → 选择你想连接的社交平台（可以稍后再配）
5. 建议新手先选 **"Quick Start"** 快速开始

### 第 5 步：设置后台持续运行

**这一步的目的：** 让 OpenClaw 在后台一直运行，关闭终端也不会停。

```bash
openclaw onboard --install-daemon
```

> 这会把 OpenClaw 注册为系统服务，开机自动启动。

### Windows 用户的替代方案：PowerShell 直接安装

如果你不想用 WSL2，也可以尝试 PowerShell 一键安装（但稳定性不如 WSL2）：

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

---

## 三、Mac 系统安装（完整步骤）

> Mac 的安装比 Windows 简单很多，因为 macOS 本身就是类 Unix 系统。

### 第 1 步：打开终端

**这一步的目的：** 准备好输入命令的地方。

- 按 `Command + Space` → 输入 "终端" 或 "Terminal" → 回车

### 第 2 步：安装 Node.js（如果还没有）

**这一步的目的：** 安装 OpenClaw 需要的运行环境。

**方式一：用 Homebrew（推荐）**
```bash
# 如果没有 Homebrew，先装它
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 Node.js 22
brew install node@22
```

**方式二：用 NVM**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
# 关闭终端再重新打开
nvm install 22
```

验证：
```bash
node --version
# 应该显示 v22.x.x 或更高
```

### 第 3 步：一键安装 OpenClaw

**这一步的目的：** 正式安装 OpenClaw。

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### 第 4 步：交互式配置

**这一步的目的：** 配置 AI 模型和社交平台连接。

```bash
openclaw onboard
```

按提示操作即可（和 Windows 的第 4 步一样）。

### 第 5 步：设置后台运行

```bash
openclaw onboard --install-daemon
```

---

## 四、Docker 方式安装（通用）

> **适合谁：** 想要隔离环境、注重安全的用户，或者已经有 Docker 经验的开发者。

### 第 1 步：安装 Docker

- **Windows：** 下载 [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
- **Mac：** 下载 [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
- **Linux：** 
  ```bash
  curl -fsSL https://get.docker.com | sh
  ```

### 第 2 步：克隆 OpenClaw 仓库

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

### 第 3 步：配置环境变量

```bash
cp .env.example .env
```

用文本编辑器打开 `.env` 文件，填入你的 API Key：
```env
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
```

### 第 4 步：启动容器

```bash
docker compose up -d
```

### 第 5 步：运行配置向导

```bash
docker exec -it openclaw openclaw onboard
```

---

## 五、云服务器一键部署（推荐生产环境）

> **为什么推荐云服务器？** 24小时在线、不占用你的电脑、更安全、稳定性强。

### 支持一键部署的云平台

| 云平台 | 部署方式 | 最低配置 | 备注 |
|--------|---------|---------|------|
| **腾讯云轻量应用服务器** | 应用模板→AI智能体→OpenClaw | 2核2GB | 支持国内社交平台（飞书等），推荐 |
| **DigitalOcean** | 1-Click OpenClaw Deploy | 1核1GB | 海外平台，适合连 Telegram/Discord |
| **Vultr** | Marketplace 应用模板 | 1核1GB | 海外平台 |

### 腾讯云部署步骤（推荐国内用户）

1. 访问 [腾讯云轻量应用服务器](https://cloud.tencent.com/product/lighthouse)
2. 选择"应用模板" → "AI智能体" → "OpenClaw"
3. 选择服务器地域：
   - 连国内平台（飞书、QQ、企业微信）→ 选**国内地域**
   - 连海外平台（Telegram、Discord、WhatsApp）→ 选**海外地域**
4. 选择配置：建议 **2核4GB** 或更高
5. 购买后进入控制台，使用可视化面板完成配置
6. 输入 AI 模型的 API Key
7. 配置社交平台渠道

---

## 六、连接飞书（Lark / Feishu）

> **这一步的目的：** 让你可以在飞书群里直接和 AI 助手对话，让它帮你干活。

### 第 1 步：在飞书开放平台创建应用

**这一步能干什么：** 给你的 AI 助手在飞书里注册一个"身份证"。

1. 访问飞书开放平台：
   - 国内飞书：**https://open.feishu.cn**
   - 国际版 Lark：**https://open.larksuite.com**
2. 登录账号 → 进入"**开发者后台**"
3. 点击"**创建企业自建应用**"
4. 填写应用名称（比如"AI 助手"）和描述
5. 点击创建

### 第 2 步：获取应用凭证

**这一步能干什么：** 拿到让 OpenClaw 和飞书通信的"钥匙"。

1. 进入应用详情页 → "**凭证与基础信息**"
2. 复制以下两个值（后面要用）：
   - **App ID**（格式：`cli_xxx`）
   - **App Secret**

> [!CAUTION]
> App Secret 是机密信息，**绝对不要**分享给任何人或发布到公开仓库！

### 第 3 步：添加机器人能力

**这一步能干什么：** 让这个应用可以作为机器人在群里发消息。

1. 左侧菜单 → "**添加应用能力**"
2. 选择并添加"**机器人**"
3. 设置机器人名称和欢迎语（比如"你好！我是你的 AI 助手，有什么可以帮你的？"）

### 第 4 步：配置权限

**这一步能干什么：** 授权机器人可以读取和发送消息。

在"**权限管理**"页面，申请开通以下权限：
- `im:message:send_as_bot` — 以机器人身份发消息
- `im:message:readonly` — 读取消息内容
- `im:chat.members:bot_access` — 访问群成员信息
- `im:message.receive_v1` — 接收消息事件（WebSocket 模式必需）

### 第 5 步：配置事件订阅

**这一步能干什么：** 让飞书实时把用户消息推送给 OpenClaw。

1. 左侧菜单 → "**事件订阅**"
2. 选择"**使用长连接接收事件**"（WebSocket 模式，推荐。不需要公网域名！）
3. 添加事件：`im.message.receive_v1`

### 第 6 步：发布应用

1. 左侧菜单 → "**版本管理与发布**"
2. 创建版本 → 提交审核
3. 企业自建应用通常会**自动通过审核**

### 第 7 步：在 OpenClaw 中安装飞书插件

**这一步能干什么：** 让 OpenClaw 知道怎么连接飞书。

**方式一：命令行安装（推荐）**
```bash
clawhub install openclaw-feishu
```

然后编辑 OpenClaw 配置文件，填入你在第 2 步拿到的凭证：
```yaml
# ~/.openclaw/config.yaml（示例）
channels:
  feishu:
    app_id: "cli_xxxxxxxxxxxx"
    app_secret: "your_app_secret_here"
```

**方式二：交互式向导**
```bash
openclaw onboard
```
在通道选择界面选择 "Feishu / Lark"，按提示粘贴 App ID 和 App Secret。

### 第 8 步：验证连接

1. 在飞书里找到你的机器人
2. 发一条消息，比如"你好"
3. 如果 AI 助手回复了，说明连接成功 🎉

---

## 七、连接其他社交平台

### Telegram 连接步骤

1. 在 Telegram 中搜索 **@BotFather** 并发起对话
2. 发送 `/newbot`，按提示设置 Bot 名称和用户名
3. 复制生成的 **Bot Token**
4. 运行 `openclaw onboard`
5. 选择 **Telegram (Bot API)**
6. 粘贴 Bot Token
7. 运行 `openclaw pairing approve telegram <PAIRING_CODE>`

### Discord 连接步骤

1. 访问 [Discord Developer Portal](https://discord.com/developers/applications)
2. 创建新应用 → 添加 Bot
3. 在 Bot 设置中启用：
   - **MESSAGE CONTENT INTENT**
   - **SERVER MEMBERS INTENT**
4. 复制 Bot Token
5. 运行 `openclaw onboard` → 选择 **Discord** → 粘贴 Token

### WhatsApp 连接步骤

1. 运行 `openclaw onboard`
2. 选择 **WhatsApp**
3. 屏幕会显示一个**二维码**
4. 用手机上的 WhatsApp 扫描该二维码（设置→关联设备→关联设备）
5. 运行 `openclaw pairing approve whatsapp <PAIRING_CODE>`

### 企业微信连接步骤

1. 企业微信管理后台创建应用
2. 获取 Corp ID、Agent ID、Secret
3. 在腾讯云 OpenClaw 面板中配置企业微信通道
4. 填入上述凭证信息

---

## 八、常见问题排查

| 问题 | 原因 | 解决方法 |
|------|------|---------|
| `node: command not found` | Node.js 没有安装成功 | 重新安装 Node.js 并确认版本 ≥ 22 |
| WSL2 安装失败 | Windows 版本太老 | 确保是 Windows 10 (2004+) 或 Windows 11 |
| 飞书机器人不回复 | 权限未开通或事件订阅未配置 | 检查第 4、5 步的权限和事件配置 |
| API Key 报错 | Key 过期或额度用完 | 去对应平台控制台检查 Key 状态和余额 |
| 端口被占用 | 18789 端口被其他程序使用 | 修改配置文件中的端口号，或关闭占用端口的程序 |
| Docker 容器启动失败 | 内存不足或端口冲突 | 确保至少 2GB 可用内存，检查端口占用 |

> **还有问题？** 查阅官方文档：https://open-claw.me 或在 GitHub 提 Issue：https://github.com/openclaw/openclaw/issues

---

## ⚡ 速查：各安装方式对比

| 方式 | 难度 | 适合谁 | 优点 | 缺点 |
|------|------|--------|------|------|
| **Mac 一键安装** | ⭐ | Mac 用户 | 最简单 | 关机就断 |
| **Windows WSL2** | ⭐⭐ | Windows 用户 | 稳定兼容好 | 需要装 WSL2 |
| **Windows PowerShell** | ⭐⭐ | 不想用 WSL2 的 Windows 用户 | 省事 | 兼容性稍差 |
| **Docker** | ⭐⭐⭐ | 开发者 | 安全隔离 | 需要懂 Docker |
| **云服务器** | ⭐⭐ | 生产部署 | 24h 在线、安全 | 需要付费 |

# X-MCP：你的小红书 AI 创作与发布助手

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-blue?logo=google-chrome)](https://chromewebstore.google.com/detail/%E5%B0%8F%E7%BA%A2%E4%B9%A6mcp%E5%8A%A9%E6%89%8B/dklmcgbmpnmkndhapabinagmmdmjhjgl)
[![Website](https://img.shields.io/badge/Website-aredink.com-orange)](https://aredink.com/)

**让 AI 在你自己的 Chrome 里帮你找灵感、写笔记、互动和发布小红书。**

X-MCP 是 [aredink](https://aredink.com/) 提供的小红书浏览器扩展与 MCP 服务，也是 [xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) 的浏览器插件增强版。

你可以直接使用 aredink 网页创作中心，也可以让 Codex、Claude Code、Cursor 等 AI 客户端通过 MCP 使用小红书工具。无需部署 Python、Docker 或本地 MCP 服务。

## 能做什么？

| 场景 | 支持的能力 |
| --- | --- |
| 找灵感 | 搜索笔记、查看推荐、读取笔记详情、浏览用户主页 |
| 写内容 | 新建、修改和复制草稿，同步文字与图片，生成或导入封面 |
| 互动与消息 | 点赞、收藏、发表评论、回复评论、查看消息通知 |
| 发布笔记 | 发布图文或视频，也可以发布已经保存的草稿 |

完整工具可在 [aredink 工具箱](https://aredink.com/tools) 中查看和使用。

**为什么通过浏览器操作？**

- 复用你日常使用的 Chrome 和小红书登录状态，不需要把小红书密码配置到 AI 客户端。
- 搜索、互动和发布都在自己的浏览器中完成，操作过程可见。
- 文字和图片可以在 aredink 创作中心继续编辑；发布前可以检查并确认内容。

## 5 分钟快速上手

### 1. 安装 Chrome 扩展

推荐打开 [小红书MCP助手 - Chrome 应用商店](https://chromewebstore.google.com/detail/%E5%B0%8F%E7%BA%A2%E4%B9%A6mcp%E5%8A%A9%E6%89%8B/dklmcgbmpnmkndhapabinagmmdmjhjgl)，点击 **“添加至 Chrome”**。商店版本支持自动更新。

无法打开商店时，可以按照 [手动安装指南](https://aredink.com/extension/install) 下载并解压安装包，然后在 `chrome://extensions/` 中开启 **“开发者模式”**，点击 **“加载已解压的扩展程序”**。选择的文件夹打开后应能直接看到 `manifest.json`。

<img width="100%" alt="aredink 扩展安装指南" src="docs/images/install-extension.png" />

### 2. 连接你的浏览器

1. 登录 aredink，打开 [发布浏览器](https://aredink.com/dashboard)。
2. 点击 **“添加浏览器”**，填写一个便于识别的名称，例如“工作电脑”。
3. 点击 **“复制授权密钥”**。
4. 点击 Chrome 右上角的拼图图标，打开 **“小红书MCP助手”**，将密钥粘贴到 **“API Key”** 输入框，再点击 **“连接”**。
5. 在这台 Chrome 中登录小红书创作服务平台，回到 aredink 点击 **“检查登录”**。

> 授权密钥仅供自己的扩展使用，请勿分享。需要时可以在“发布浏览器”页面再次复制。

<img width="100%" alt="aredink 发布浏览器连接步骤" src="docs/images/connect-browser.png" />

### 3. 选择一种使用方式

#### 方式 A：直接使用网页创作

打开 [创作中心](https://aredink.com/creative)，即可整理选题、撰写和修改笔记，无需配置 MCP 客户端。

只编辑已有文字和图片时不需要扩展在线；使用网页创作助手、小红书工具或发布笔记时，需要保持已连接的 Chrome 和扩展在线。

#### 方式 B：连接 Codex

打开 [连接 Codex 指南](https://aredink.com/onboarding)，把页面中的指令发送给 Codex，按提示检查环境、安装插件并完成授权。最后执行页面第 3 步的连接检查，确认当前聊天已经可以使用 aredink。

#### 方式 C：连接 Claude Code

将命令中的 `YOUR_API_KEY` 替换为你的授权密钥，然后在终端运行：

```bash
claude mcp add --transport http x-mcp https://mcp.aredink.com/mcp --header "X-API-Key: YOUR_API_KEY"
```

#### 方式 D：连接其他 MCP 客户端

在 Cursor 等支持 MCP 的客户端中使用以下配置：

| 配置项 | 值 |
| --- | --- |
| 传输方式 | Streamable HTTP |
| MCP 地址 | `https://mcp.aredink.com/mcp` |
| 认证请求头 | `X-API-Key: YOUR_API_KEY` |

也支持使用 `Authorization: Bearer YOUR_API_KEY`。请将 `YOUR_API_KEY` 替换为你的授权密钥。

## 第一次可以试什么？

建议先从一个只读任务开始：

```text
使用 x-mcp 搜索“周末 Citywalk”相关的小红书笔记，挑选 5 篇，整理标题、链接和主要内容。不要点赞、评论或发布。
```

然后让 AI 帮你准备一篇草稿：

```text
根据我提供的照片，帮我写一篇轻松的周末散步笔记。语气自然一些，先保存草稿，不要发布。
```

确认草稿后再发布：

```text
把刚才确认的草稿发布到小红书。发布前先列出标题、正文和标签，等我确认。
```

> 点赞、评论和发布属于实际操作。建议明确告诉 AI：执行前先让你确认，并遵守小红书平台规则、控制操作频率。

## 常见问题

### 必须使用 Codex 吗？

不需要。你可以直接使用 aredink 网页创作中心，也可以选择 Claude Code、Cursor 或其他支持 MCP 的客户端。Codex 只是其中一种使用方式。

### 换一台电脑还能继续编辑吗？

登录同一个 aredink 账户即可继续编辑已同步的笔记和图片。新电脑上的浏览器扩展需要重新连接，Codex 也需要单独授权。

### 浏览器离线后还能使用吗？

创作和图片同步可以在扩展离线时进行；搜索、互动和发布等小红书浏览器操作，需要所选浏览器在线。发布前请检查小红书登录状态。

### 草稿会一直保存吗？

aredink 是临时创作空间，连续 **7 天**未更新的创作会自动清理。重要的文字和图片请另行保存。

### 可以免费使用吗？

可以。aredink 提供免费版，具体创作、工具和发布额度以 [官网最新方案](https://aredink.com/) 为准。

## 社区交流

| 微信群（5 群） | 飞书群（1 群） |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/ltzteam/images/refs/heads/main/1.JPG" alt="X-MCP 微信群二维码" width="260" /> | <img src="https://github.com/user-attachments/assets/33f55c4b-71a9-426c-b1ca-ffab1d7a7e2b" alt="X-MCP 飞书群二维码" width="260" /> |

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xpzouying/x-mcp&type=Date)](https://star-history.com/#xpzouying/x-mcp&Date)

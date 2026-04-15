# 🔲 九宫格知识生成器

> 输入任意概念，自动生成「时间演化 × 抽象层级」认知地图

**Live Demo** → 下载 `index.html` 直接在浏览器打开（需要 Anthropic API Key）

![screenshot](https://img.shields.io/badge/framework-纯HTML%2FJS-orange) ![license](https://img.shields.io/badge/license-MIT-green) ![api](https://img.shields.io/badge/API-Anthropic%20Claude-blue)

---

## 什么是九宫格学习法？

九宫格学习法是一种二维坐标系思维框架，强迫你同时从两个维度理解一个知识点：

|  | 过去 | 现在 | 未来 |
|---|---|---|---|
| **原理层** | 底层机制的演变 | 当前主流方案 | 技术走向 |
| **产品层** | 早期工具形态 | 现有产品 | 未来形态 |
| **商业层** | 历史商业模式 | 当前价值 | 未来机会 |

**空白格 = 你的知识盲区。** 填格子的过程本身就是学习。

---

## 功能

- 📥 输入任意知识点，一键生成完整九宫格
- 🔍 点击任意格子展开深度解析
- ⭐ 自动标注最核心的格子
- 🏷️ 每个格子附带关键词标签
- 💻 零依赖，单文件，直接浏览器打开

---

## 快速开始

### 方法一：直接使用（推荐）

1. 下载 `index.html`
2. 用文本编辑器打开，找到这一行：

```javascript
'anthropic-version':'2023-06-01'
```

在 `headers` 里加入你的 API Key：

```javascript
headers:{
  'Content-Type':'application/json',
  'anthropic-version':'2023-06-01',
  'x-api-key': '你的 API Key'  // ← 加这一行
},
```

3. 保存，用浏览器打开，开始使用

> 获取 API Key：[console.anthropic.com](https://console.anthropic.com)

### 方法二：部署到 Vercel / Cloudflare Pages

如果想部署成公开网站，需要加一个后端代理来保护 API Key，防止泄露。

推荐方案：

**Vercel Edge Function**
```
/
├── index.html
└── api/
    └── chat.js   ← 代理请求，Key 存在环境变量
```

`api/chat.js` 示例：
```javascript
export default async function handler(req) {
  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'anthropic-version': '2023-06-01',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
    },
    body: req.body,
  });
  return new Response(res.body, { headers: { 'Content-Type': 'application/json' } });
}

export const config = { runtime: 'edge' };
```

然后把 `index.html` 里的 fetch URL 改为 `/api/chat`，API Key 存在 Vercel 环境变量里即可。

---

## 技术细节

| 项目 | 说明 |
|---|---|
| 前端 | 纯 HTML / CSS / JavaScript，零依赖 |
| AI | Anthropic Claude Sonnet（`claude-sonnet-4-20250514`） |
| 字体 | Google Fonts：DM Serif Display + DM Sans |
| 每次生成成本 | 约 $0.003（约 2 分钱人民币） |
| 文件大小 | < 15KB |

---

## 自定义框架维度

默认使用「时间演化 × 抽象层级」，你可以在 `prompt` 里改成任何你想要的维度组合：

```javascript
// 例：改成「用户类型 × 使用场景」
// 例：改成「技术难度 × 商业价值」
// 例：改成「个人 × 团队 × 社会」
```

---

## 灵感来源

- 九宫格学习法：横纵轴二维框架思维
- 项目由 [迪迪碎碎念](https://space.bilibili.com/) 在探索 AI 内容生产工作流时创建

---

## License

MIT — 随便用，随便改，做了好东西记得回来说一声 👋

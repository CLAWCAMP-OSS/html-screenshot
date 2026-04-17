# html-screenshot

> 把 HTML 文件导出为高清 PNG 截图，基于 Playwright。Claude Code skill。

## 功能

- HTML → PNG，支持 1x / 2x / 3x / 4x 缩放
- 元素级截图（不只是 fullPage）
- 自动本地化外链图片（防盗链 / CDN 超时不再卡你）
- 字体加载等待 + 图片加载等待，避免渲染未完成就截图
- Playwright MCP（首选）+ 本地 Node.js（后备），自动降级
- 批量截图复用 context

## 安装

```bash
# 方式 1: npx skills
npx skills add CLAWCAMP-OSS/html-screenshot

# 方式 2: git clone
git clone https://github.com/CLAWCAMP-OSS/html-screenshot.git ~/.claude/skills/html-screenshot
```

## 依赖

| 优先级 | 依赖 | 说明 |
|---|---|---|
| 首选 | **Playwright MCP** | 已配置 playwright MCP server 时自动使用 |
| 后备 | **Node.js + playwright 包** | MCP 不可用时自动降级，首次运行自动安装 chromium（约 1-2 分钟） |
| 必需 | **Python 3** | 启动本地 HTTP server（`python3 -m http.server`） |

## 使用

```
把 poster.html 截图，2x 高清
/html-screenshot poster.html
导出截图 report.html --scale 3
```

Skill 会自动启动本地 server（默认端口 8765）、本地化外链图片、等待字体和图片加载完成、用 element 级 screenshot 输出 PNG。

## 缩放参考

| scale | 像素倍数 | 适用场景 |
|---|---|---|
| 1 | 1x | 快速预览 |
| 2 | 2x Retina | 手机/朋友圈分享（推荐） |
| 3 | 3x | 印刷/高清大图 |
| 4 | 4x | 超高清（文件较大） |

## 为什么不用 file:// 协议？

Playwright MCP 禁止 `file://` 协议，必须通过 HTTP server 访问。skill 自动处理这一步。

## License

MIT — 见 [LICENSE](LICENSE)。

## 来自

[CLAWCAMP](https://github.com/CLAWCAMP-OSS) · 成人 AI 实战培训

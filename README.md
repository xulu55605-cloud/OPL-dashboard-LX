# Nozzle OPL 项目看板 — PWA

> Nozzle项目状态可视化看板，支持手机/电脑**一键安装到桌面**，像 App 一样全屏使用。

## 📁 文件结构

```
├── index.html        # 主页面（含 PWA 注册）
├── manifest.json     # PWA 配置
├── sw.js             # Service Worker（离线缓存）
├── icons/            # 桌面图标（黑底白字 OPL）
└── README.md
```

## 🚀 部署（GitHub Pages）

1. 上传所有文件到 GitHub 仓库
2. Settings → Pages → Source 选 `main` / `root`
3. 访问 `https://用户名.github.io/仓库名/`

## 📲 安装到手机桌面

- **Android Chrome**：底部弹出安装横幅 → 立即安装
- **iPhone Safari**：分享 → 添加到主屏幕
- **电脑 Chrome/Edge**：地址栏右侧 ⊕ 图标

> PWA 必须通过 HTTPS 访问才能安装（GitHub Pages 默认支持）。

*Author：LU Xu @2026.6*

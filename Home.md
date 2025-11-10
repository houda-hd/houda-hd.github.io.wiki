# 🧭 欢迎来到 HOUDA+ Wiki

[![GitHub stars](https://img.shields.io/github/stars/houda-hd/houda-hd.github.io?style=flat-square)](https://github.com/houda-hd/houda-hd.github.io/stargazers)
[![GitHub last commit](https://img.shields.io/github/last-commit/houda-hd/houda-hd.github.io?style=flat-square)](https://github.com/houda-hd/houda-hd.github.io/commits/main)
[![Website](https://img.shields.io/badge/Visit-houda--hd.github.io-blue?style=flat-square)](https://houda-hd.github.io)

这里是 **HOUDA+ 官网** 的项目文档中心，记录网站的更新历程、开发说明与协作指南。

- 项目主页：[https://houda-hd.github.io](https://houda-hd.github.io)
- 仓库地址：[https://github.com/houda-hd/houda-hd.github.io](https://github.com/houda-hd/houda-hd.github.io)
- 最新公告与反馈：[Issues 页面](https://github.com/houda-hd/houda-hd.github.io/issues)

---

### 📂 文档索引
- [项目概述](./项目概述.md)
- [开发指南](./开发指南.md)
- [版本记录](./版本记录.md)
- [协作规范](./协作规范.md)
- [通知页面停更说明](./通知页面停更说明.md)

---

> ✨ “HOUDA+ 是一个不断进化的地方。我们记录、优化，也在热爱里重构自己。”
""",

    "项目概述.md": """# 📖 项目概述

**HOUDA+** 是一个基于 **GitHub Pages** 构建的静态网站，致力于展示项目动态、发布公告与版本更新。

## 特点
- 🚀 原生前端构建，无需后端。
- 🧩 模块化结构，易维护、可扩展。
- 🪶 极简视觉与轻量性能兼具。

## 网站结构
```
houda-hd.github.io/
├── index.html          # 首页
├── notice.html         # 通知页面（已停更）
├── css/                # 样式表
├── js/                 # 功能脚本
├── assets/             # 静态资源
└── README.md
```
""",

    "开发指南.md": """# ⚙️ 开发指南

## 本地运行

1. 克隆仓库：
   ```bash
   git clone https://github.com/houda-hd/houda-hd.github.io.git
   ```
2. 进入项目目录：
   ```bash
   cd houda-hd.github.io
   ```
3. 双击 `index.html` 打开浏览器预览。

建议使用 Chrome 或 Edge 浏览器并开启移动端预览。

---

## 开发规范
- 遵循统一的 **Tailwind CSS** 配色方案；
- 组件或样式更新后请在 Pull Request 中说明；
- 每次提交信息保持简洁（如：`fix: 修复页脚图标异常`）。

---

## 发布流程
1. 在本地完成更新；
2. 提交并推送至主分支；
3. 创建新 **Release**，附带版本号与更新说明。
""",

    "版本记录.md": """# 🕓 版本记录

## 📢 HOUDA+ 官网 1.3.3 版本 - 圆形 Dock 栏与视觉优化
发布日期：2025-11-02  
- 新增圆形 Dock 栏，快速访问「首页」与「通知」；
- 采用 Font Awesome 6 Free 图标；
- 优化动画与加载逻辑；
- 修复部分设备兼容问题。

---

## 📢 HOUDA+ 官网 1.3.2 版本 - 页面统一化与通知系统升级
发布日期：2025-10-31  
- 统一 404 页面视觉；
- 新增公告搜索与筛选；
- 优化加载与滚动体验；
- 提升移动端响应速度。

---

## 📢 HOUDA+ 官网 1.3.1 版本 - 特色地标优化与视觉体验提升
发布日期：2025-10-30  
- 优化地标展示与比例；
- 新增官方通知页面；
- 改进滚动动画与交互体验。

---

## 📢 HOUDA+ 官网 1.3 版本 - 新增特色地标与文化展示
发布日期：2025-10-30  
- 新增“盛香亭转转火锅”与“湖南金厚律师事务所”地标；
- 强化侯大文化展示；
- 提升整体浏览流畅度。
""",

    "协作规范.md": """# 🤝 协作规范

## 提交反馈
如在使用过程中发现问题或希望新增功能，  
请前往 [Issues 页面](https://github.com/houda-hd/houda-hd.github.io/issues) 反馈。

反馈请包含以下内容：
- 问题描述或建议；
- 设备与浏览器信息；
- 若是 Bug，请附截图或重现步骤。

---

## 提交修改
1. Fork 仓库；
2. 新建分支；
3. 提交修改；
4. 发起 Pull Request（说明改动内容）。

---

## 仓库管理者申请
如果你希望成为 **HOUDA+** 仓库管理者或长期维护者，  
请私信项目维护者。团队非常欢迎有经验的贡献者加入！
""",

    "通知页面停更说明.md": """# 🛑 通知页面停更说明

由于 **HOUDA+ 官网** 已全面接入 **GitHub Pages 与 Issues 系统**，  
官网原有的 **通知页面（notice.html）** 将 **无限期停更**。  

所有新公告与更新将统一通过：
- [Releases](https://github.com/houda-hd/houda-hd.github.io/releases)
- [Issues](https://github.com/houda-hd/houda-hd.github.io/issues)

进行发布与讨论。

---

感谢大家的理解与支持。  
**HOUDA+ 团队 敬上**
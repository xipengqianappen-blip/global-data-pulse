# 🌍 Global Data Pulse — 三维全球数据可视化

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r128-black?logo=three.js" />
  <img src="https://img.shields.io/badge/WebGL-2.0-red?logo=webgl" />
  <img src="https://img.shields.io/badge/License-MIT-blue" />
  <img src="https://img.shields.io/badge/语言-中文-green" />
</p>

一个基于 **Three.js** 构建的沉浸式三维地球数据可视化项目。通过交互式 3D 地球展示全球主要城市的人口数据，支持实时旋转、悬停高亮、数据筛选等功能。

## ✨ 项目亮点

- **三维交互地球**：基于 Three.js 渲染的高质量 3D 地球模型，支持鼠标拖拽旋转与缩放
- **数据柱体可视化**：城市人口数据以动态发光柱体形式从地球表面升起，高度映射数据量级
- **粒子星空背景**：数千颗动态星辰粒子营造深空氛围
- **实时悬停交互**：鼠标悬停柱体时显示城市名称与详细数据面板
- **分类筛选系统**：支持按人口量级分类筛选（超大城市 / 大城市 / 中等城市）
- **自适应设计**：完美适配桌面端与移动端

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| **Three.js** | 三维场景渲染引擎 |
| **WebGL 2.0** | 底层图形渲染 |
| **GLSL Shader** | 自定义地球大气层着色器 |
| **Raycaster** | 鼠标射线交互检测 |
| **原生 CSS3** | UI 面板与动画 |

## 📁 项目结构

```
global-data-pulse/
├── index.html          # 主入口文件（所有代码集成）
├── README.md           # 项目说明文档
├── LICENSE             # MIT 开源协议
└── assets/             # 静态资源目录
    └── screenshot.png  # 项目截图（运行后自行截取）
```

## 🚀 快速开始

### 方式一：直接打开

由于项目为纯前端单文件架构，依赖通过 CDN 加载：

```bash
# 克隆项目
git clone https://github.com/your-username/global-data-pulse.git

# 进入目录
cd global-data-pulse

# 直接用浏览器打开
open index.html
# 或者 Windows 下
start index.html
```

### 方式二：本地服务器（推荐）

```bash
# 使用 Python 启动本地服务器
python3 -m http.server 8080

# 或使用 Node.js
npx serve .

# 访问
# http://localhost:8080
```

## 🎮 交互操作

| 操作 | 说明 |
|------|------|
| 🖱️ 左键拖拽 | 旋转地球 |
| 🔍 滚轮缩放 | 调整视距 |
| 👆 悬停柱体 | 查看城市数据 |
| 🏷️ 点击分类标签 | 筛选城市类型 |
| ⏸️ 点击地球 | 暂停/恢复自动旋转 |

## 📊 数据说明

项目内置了全球 **30+** 座主要城市的模拟人口数据，包含：

- 城市名称（中英文）
- 经纬度坐标
- 人口数量（百万）
- 城市分类（Mega / Large / Medium）

> 数据为演示用途，实际数据请接入真实 API。

## 🌐 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|----------|
| Chrome 90+ | ✅ 完全支持 |
| Firefox 88+ | ✅ 完全支持 |
| Safari 14+ | ✅ 完全支持 |
| Edge 90+ | ✅ 完全支持 |

> 需要浏览器支持 WebGL 2.0

## 📝 开源协议

本项目采用 [MIT 协议](./LICENSE) 开源，你可以自由使用、修改和分发。

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: 添加某个很棒的功能'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 提交 Pull Request

---

<p align="center">
  用 ❤️ 和 Three.js 构建 | 数据之美，尽在三维
</p>

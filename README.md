# Python·Dingding

一个完全运行在浏览器中的 **在线 Python 编辑器**，基于 [Pyodide](https://pyodide.org/)（WebAssembly）实现，无需服务器、无需安装，打开网页即可编写并运行 Python 代码。

## 功能特性

- **浏览器端运行**：Python 解释器由 Pyodide 通过 WebAssembly 在本地执行，代码不会上传到任何服务器
- **代码编辑器**：行号、光标行列定位、Tab 缩进、回车自动缩进
- **语法高亮**：关键字、内置函数、字符串、注释、数字实时着色
- **自动补全**：关键字 / 内置函数 / 文档单词 / 对象方法提示，支持键盘与鼠标选择
- **交互输入**：`input()` 由页面控制台输入框实现，支持需要交互的程序
- **文件管理**：上传 `.py` 文件打开编辑，一键下载当前代码
- **自动保存**：代码自动保存到浏览器 localStorage，刷新页面不丢失
- **内置示例**：Hello World、四则运算、循环列表、交互输入、字典字符串、阶乘与递归等 6 个示例

## 快速开始

### 在线使用

直接访问 [GitHub Pages](https://dingdingxhwzq.github.io/python-dingding/)（启用 Pages 后生效），或克隆仓库后用浏览器打开 `index.html`。

### 本地运行

```bash
git clone https://github.com/Dingdingxhwzq/python-dingding.git
cd python-dingding
# 直接用浏览器打开 index.html 即可
```

运行时通过 jsDelivr CDN 加载 Pyodide，首次打开需要联网；之后浏览器会缓存运行时。

## 目录结构

```
python-dingding/
├── index.html      # 单文件编辑器（HTML + CSS + JavaScript）
├── LICENSE         # MIT 许可证
└── README.md
```

## 技术栈

- [Pyodide 0.26.4](https://pyodide.org/) — 浏览器中的 CPython（WebAssembly），经 jsDelivr CDN 加载
- 原生 HTML / CSS / JavaScript，无任何构建依赖，单文件即可运行

## 浏览器兼容性

需要支持 WebAssembly 的现代浏览器（Chrome、Edge、Firefox、Safari 最新版本）。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源，可自由使用、修改与分发。

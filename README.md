<p align="center">
  <img alt="logo" src="https://starter.wot-ui.cn/logo.svg" width="200">
</p>

<h1 align="center">
wd-input Bug 复现项目
</h1>

<p align="center">用于复现 wot-design-uni 的 wd-input 组件 v-model 显示不同步问题的最小化 Demo</p>

<p align="center">
  <a href="./BUG_REPORT.md">📋 详细 Bug 报告</a>
</p>

## 问题描述

当二次封装 `wd-input` 组件时，如果在 `input` 事件中修改值（例如限制小数位数），当修改后的值与之前的 `modelValue` 相同时，输入框的显示不会更新，导致**显示值与实际值不一致**。

## 快速开始

```bash
# 安装依赖
pnpm install

# 运行 H5
pnpm dev:h5
```

## 复现步骤

1. 运行项目后，在首页点击 "🐛 wd-input Bug 复现"
2. 在输入框中输入 "123.45"
3. 继续输入 "6"，变成 "123.456"
4. **观察现象**：输入框显示 "123.456"，但实际值是 "123.45"

## 相关文件

- `src/components/DecimalInput.vue` - 封装的输入组件（复现 Bug）
- `src/pages/bug-demo/index.vue` - Bug 复现页面
- `BUG_REPORT.md` - 详细的 Bug 报告

## 技术栈

基于 [Wot Starter](https://github.com/wot-ui/wot-starter) 创建，包含：

- ⚡️ [Vue 3](https://github.com/vuejs/core), [Vite](https://github.com/vitejs/vite), [pnpm](https://pnpm.io/), [esbuild](https://github.com/evanw/esbuild) - 就是快！
- 🐂 [Wot UI](https://github.com/Moonofweisheng/wot-design-uni) - 基于 Vue3 + TypeScript 的 uni-app 组件库
- 🦾 [TypeScript](https://www.typescriptlang.org/) - 保证代码质量

## 开源协议

本项目基于 [MIT](https://zh.wikipedia.org/wiki/MIT%E8%A8%B1%E5%8F%AF%E8%AD%89) 协议，请自由地享受和参与开源。


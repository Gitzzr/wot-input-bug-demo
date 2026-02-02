# wd-input 组件 Bug 报告

## 问题描述

当二次封装 `wd-input` 组件时，如果在 `input` 事件中修改值（例如限制小数位数），当修改后的值与之前的 `modelValue` 相同时，输入框的显示不会更新，导致显示值与实际值不一致。

## 复现步骤

1. 创建一个组件封装 `wd-input`，在 `@input` 事件中限制小数位数为 2 位
2. 在输入框中输入 "123.45"
3. 继续输入 "6"，变成 "123.456"
4. 观察输入框显示

## 预期行为

- 输入框应该显示 "123.45"（限制后的值）
- 实际值应该是 "123.45"

## 实际行为

- 输入框显示 "123.456"（未更新）
- 实际值是 "123.45"（正确）

## 问题原因

当用户输入 "123.456" 时：

1. `wd-input` 的 `v-model` 更新内部 `inputValue` 为 "123.456"
2. 父组件处理后 `emit` "123.45"
3. 但 `props.modelValue` 之前就是 "123.45"，没有变化
4. `wd-input` 的 `watch` 不会触发（Vue 的 watch 只在值变化时触发）
5. 导致 `wd-input` 的内部 `inputValue` 保持为 "123.456"
6. 输入框显示仍然是 "123.456"

## 复现代码

详见本项目的 `src/components/DecimalInput.vue` 和 `src/pages/bug-demo/index.vue`

## 运行 Demo

```bash
# 安装依赖
pnpm install

# 运行 H5
pnpm dev:h5

# 访问首页，点击 "🐛 wd-input Bug 复现" 进入测试页面
```

## 环境信息

- wot-design-uni 版本：最新版
- uni-app 版本：3.x
- Vue 版本：3.x
- 平台：H5 / 微信小程序 / APP（均可复现）

## 建议的修复方案

在 `wd-input` 的 `handleInput` 函数中，使用 `nextTick` 等待父组件处理完毕后，检查 `props.modelValue` 是否与 `inputValue` 不同，如果不同则强制更新：

```typescript
async function handleInput({ detail }: any) {
  emit('update:modelValue', inputValue.value)
  emit('input', detail)

  // 等待父组件处理完毕
  await nextTick()

  // 检查父组件是否修改了值
  const newVal = isDef(props.modelValue) ? String(props.modelValue) : ''
  if (newVal !== inputValue.value) {
    inputValue.value = newVal
    // 强制更新 DOM
    if (inputRef.value) {
      inputRef.value.value = newVal
    }
  }
}
```

<script setup lang="ts">
import { ref } from 'vue'

definePage({
  name: 'bug-demo',
  style: {
    navigationBarTitleText: 'wd-input Bug 复现',
  },
})

const value1 = ref('')
const value2 = ref('')
</script>

<template>
  <view class="page">
    <view class="section">
      <view class="title">Bug 复现场景</view>
      <view class="desc">
        当二次封装 wd-input 组件时，如果在 input 事件中修改值（例如限制小数位数），
        当修改后的值与之前的 modelValue 相同时，输入框显示不会更新。
      </view>
    </view>

    <view class="section">
      <view class="subtitle">测试步骤：</view>
      <view class="step">1. 在下方输入框中输入 "123.45"</view>
      <view class="step">2. 继续输入 "6"，变成 "123.456"</view>
      <view class="step">3. 观察：输入框显示 "123.456"，但实际值是 "123.45"</view>
    </view>

    <view class="section">
      <view class="subtitle">使用封装组件（有bug）：</view>
      <DecimalInput
        v-model="value1"
        label="限制2位小数"
        placeholder="请输入数字"
        :decimal-places="2"
      />
      <view class="value-display">
        当前值：{{ value1 || '(空)' }}
      </view>
    </view>

    <view class="section">
      <view class="subtitle">直接使用 wd-input（正常）：</view>
      <wd-input
        v-model="value2"
        label="普通输入"
        placeholder="请输入数字"
      />
      <view class="value-display">
        当前值：{{ value2 || '(空)' }}
      </view>
    </view>

    <view class="section">
      <view class="subtitle">问题分析：</view>
      <view class="desc">
        当用户输入 "123.456" 时：
        <view class="analysis-item">1. wd-input 的 v-model 更新内部 inputValue 为 "123.456"</view>
        <view class="analysis-item">2. 父组件（DecimalInput）处理后 emit "123.45"</view>
        <view class="analysis-item">3. 但 props.modelValue 之前就是 "123.45"，没有变化</view>
        <view class="analysis-item">4. wd-input 的 watch 不会触发</view>
        <view class="analysis-item">5. 导致输入框显示仍然是 "123.456"</view>
      </view>
    </view>
  </view>
</template>

<style scoped lang="scss">
.page {
  padding: 32rpx;
  background-color: #f5f5f5;
  min-height: 100vh;
}

.section {
  margin-bottom: 40rpx;
  padding: 32rpx;
  background-color: white;
  border-radius: 16rpx;
}

.title {
  font-size: 36rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 20rpx;
}

.subtitle {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 20rpx;
}

.desc {
  font-size: 28rpx;
  color: #666;
  line-height: 1.6;
}

.step {
  font-size: 28rpx;
  color: #666;
  line-height: 1.8;
  padding-left: 20rpx;
}

.value-display {
  margin-top: 20rpx;
  padding: 20rpx;
  background-color: #f0f0f0;
  border-radius: 8rpx;
  font-size: 28rpx;
  color: #333;
}

.analysis-item {
  margin-left: 20rpx;
  margin-top: 10rpx;
  font-size: 26rpx;
  color: #666;
  line-height: 1.6;
}
</style>

<script lang="ts" setup>
import { computed, ref, watch } from 'vue'

interface Props {
  modelValue?: string | number
  decimalPlaces?: number
}

const props = withDefaults(defineProps<Props>(), {
  modelValue: '',
  decimalPlaces: 2,
})

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const inputValue = ref('')

/**
 * 限制小数位数
 */
function limitDecimalPlaces(value: string): string {
  if (!value)
    return ''
  if (props.decimalPlaces === 0)
    return value.split('.')[0]

  if (value.includes('.')) {
    const [integerPart, decimalPart] = value.split('.')
    const limitedDecimal = decimalPart.slice(0, props.decimalPlaces)
    return limitedDecimal ? `${integerPart}.${limitedDecimal}` : integerPart
  }
  return value
}

function handleInput(e: any) {
  const originalValue = e?.detail?.value ?? e?.value ?? e
  let value = originalValue.replace(/[^\d.]/g, '')

  // 限制小数位数
  if (value.includes('.')) {
    const [integerPart, decimalPart] = value.split('.')
    const limitedDecimal = decimalPart.slice(0, props.decimalPlaces)
    if (decimalPart === '') {
      value = `${integerPart}.`
    }
    else {
      value = `${integerPart}.${limitedDecimal}`
    }
  }

  inputValue.value = value
  const limitedValue = limitDecimalPlaces(value)
  emit('update:modelValue', limitedValue)
}

watch(
  () => props.modelValue,
  (newVal) => {
    inputValue.value = newVal ? newVal.toString() : ''
  },
  { immediate: true },
)
</script>

<template>
  <wd-input
    :model-value="inputValue"
    type="text"
    v-bind="$attrs"
    @input="handleInput"
  />
</template>

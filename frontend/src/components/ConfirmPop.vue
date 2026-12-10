<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue'
import { NPopconfirm, useDialog } from 'naive-ui'

// 桌面用 popconfirm；小屏 popconfirm 会贴着触发按钮飘出屏幕，改用居中对话框
const props = withDefaults(defineProps<{
  text: string
  title?: string
  positiveText?: string
}>(), { title: '确认操作', positiveText: '确认' })

const emit = defineEmits<{ confirm: [] }>()
const dialog = useDialog()

const mq = window.matchMedia('(max-width: 768px)')
const isMobile = ref(mq.matches)
function onMqChange(e: MediaQueryListEvent) { isMobile.value = e.matches }
mq.addEventListener('change', onMqChange)
onBeforeUnmount(() => mq.removeEventListener('change', onMqChange))

function ask() {
  dialog.warning({
    title: props.title,
    content: props.text,
    positiveText: props.positiveText,
    negativeText: '取消',
    onPositiveClick: () => emit('confirm')
  })
}
</script>

<template>
  <n-popconfirm v-if="!isMobile" @positive-click="emit('confirm')">
    <template #trigger><slot name="trigger" /></template>
    {{ text }}
  </n-popconfirm>
  <span v-else style="display:contents" @click.capture.stop="ask">
    <slot name="trigger" />
  </span>
</template>

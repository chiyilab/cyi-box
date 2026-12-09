<script setup lang="ts">
// 侧栏内容：桌面端固定侧栏与移动端抽屉共用同一份菜单，避免两边结构漂移
import { h } from 'vue'
import { NMenu, NIcon, NButton } from 'naive-ui'
import type { MenuOption } from 'naive-ui'
import { ConstructOutline, LogOutOutline } from '@vicons/ionicons5'

defineProps<{
  collapsed: boolean
  menuOptions: MenuOption[]
  activeKey: string
  qqCopied: boolean
}>()

const emit = defineEmits<{
  (e: 'select', key: string): void
  (e: 'logout'): void
  (e: 'copy-qq'): void
}>()
</script>

<template>
  <div class="sider-nav">
    <div class="cb-logo">
      <div class="brand-badge" style="width:36px;height:36px;font-size:19px">
        <n-icon><ConstructOutline /></n-icon>
      </div>
      <div v-if="!collapsed" class="cb-logo-text">
        池易工作箱
        <small>CYI BOX</small>
      </div>
    </div>

    <div class="cb-menu-wrap">
      <n-menu
        :value="activeKey"
        :options="menuOptions"
        :collapsed="collapsed"
        :collapsed-width="64"
        :indent="22"
        @update:value="emit('select', String($event))"
      />
    </div>

    <div v-if="!collapsed" class="cb-sider-foot">
      <button type="button" class="qq-ad" title="点击复制 QQ 群号" @click="emit('copy-qq')">
        <span class="qq-ad-badge">QQ</span>
        <span class="qq-ad-body">
          <span class="qq-ad-title">{{ qqCopied ? '已复制群号 ✓' : '官方交流群' }}</span>
          <span class="qq-ad-num">1106849765</span>
        </span>
      </button>
      <n-button size="small" class="logout-btn" block @click="emit('logout')">
        <template #icon><n-icon :size="13"><LogOutOutline /></n-icon></template>
        退出登录
      </n-button>
    </div>
  </div>
</template>

<style scoped>
.sider-nav {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-height: 0;
  height: 100%;
}

.qq-ad {
  display: flex; align-items: center; gap: 10px; width: 100%;
  padding: 9px 11px; border-radius: 10px; cursor: pointer;
  border: 1px solid #bae6fd;
  background: linear-gradient(135deg, #f0f9ff, #e0f2fe);
  font-family: inherit; text-align: left;
  transition: box-shadow 0.18s ease, border-color 0.18s ease, transform 0.12s ease;
}
.qq-ad:hover { border-color: #7dd3fc; box-shadow: 0 3px 12px -3px rgba(2, 132, 199, 0.28); }
.qq-ad:active { transform: scale(0.98); }
.qq-ad-badge {
  display: inline-flex; align-items: center; justify-content: center;
  height: 24px; padding: 0 7px; border-radius: 7px; flex-shrink: 0;
  background: linear-gradient(135deg, #38bdf8, #0284c7);
  color: #fff; font-size: 11px; font-weight: 800;
}
.qq-ad-body { display: flex; flex-direction: column; line-height: 1.25; min-width: 0; }
.qq-ad-title { font-size: 11px; font-weight: 600; color: #0369a1; }
.qq-ad-num { font-size: 13px; font-weight: 800; color: #0c4a6e; letter-spacing: 0.04em; font-variant-numeric: tabular-nums; }
</style>

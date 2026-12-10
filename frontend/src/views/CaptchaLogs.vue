<script setup lang="ts">
import { onActivated, onMounted, ref } from 'vue'
import { NButton, NIcon, NEmpty, NTag } from 'naive-ui'
import { DocumentTextOutline, RefreshOutline } from '@vicons/ionicons5'
import { client } from '../lib/api'
import type captchaLogView from '../api/captchaLogView'

const logs = ref<captchaLogView[]>([])

async function refresh() {
  const r = await client.captchaSvc.logs()
  if (r.status === 0 && r.data) logs.value = r.data
}
onMounted(refresh)
onActivated(refresh)

function fmtTime(ts: number): string {
  if (!ts) return '—'
  const d = new Date(ts * 1000)
  const p = (v: number) => String(v).padStart(2, '0')
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}`
}
</script>

<template>
  <div class="panel">
    <div class="panel-title">
      <n-icon style="vertical-align:-2px"><DocumentTextOutline /></n-icon> 调用流水
      <span class="hint">最近 {{ logs.length }} 条 · 保留 3 天 / 500 条</span>
      <n-button size="small" style="margin-left:auto" @click="refresh">
        <template #icon><n-icon><RefreshOutline /></n-icon></template>刷新
      </n-button>
    </div>

    <div v-if="logs.length" class="log-list">
      <div v-for="l in logs" :key="l.id" class="log-row">
        <span class="log-time mono">{{ fmtTime(l.createdAt) }}</span>
        <n-tag size="tiny" :bordered="false" :type="l.event === 'check' ? 'info' : l.event === 'verify' ? 'warning' : 'default'" class="log-ev">
          {{ l.event }}
        </n-tag>
        <n-tag size="tiny" :bordered="false" :type="l.ok ? 'success' : 'error'">{{ l.ok ? '通过' : '失败' }}</n-tag>
        <span class="log-sk mono">{{ l.sitekey || '—' }}</span>
        <span class="log-ip mono">{{ l.ip }}</span>
        <span class="log-msg dim">{{ l.msg }}</span>
      </div>
    </div>
    <n-empty v-else description="还没有调用记录" style="padding:60px 0" />
  </div>
</template>

<style scoped>
.mono { font-family: Consolas, monospace; }
.dim { color: var(--cb-ink-3); font-weight: 500; }
.log-list { display: flex; flex-direction: column; gap: 4px; }
.log-row {
  display: flex; align-items: center; gap: 8px; font-size: 12px;
  border: 1.5px solid var(--cb-ink); border-radius: 8px; padding: 5px 10px; background: #fff;
}
.log-time { color: var(--cb-ink-3); flex: none; }
.log-ev { flex: none; }
.log-sk { color: var(--cb-ink-2, #555); flex: none; }
.log-ip { color: var(--cb-ink-3); flex: none; }
.log-msg { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
/* 移动端：一条流水一张卡片，时间+事件+结果 / 密钥+IP / 说明 */
@media (max-width: 768px) {
  .log-row {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto auto;
    grid-template-areas:
      "time ev  ok"
      "sk   sk  ip"
      "msg  msg msg";
    align-items: center;
    gap: 5px 8px;
    padding: 8px 10px;
    font-size: 11.5px;
  }
  .log-row > :nth-child(1) { grid-area: time; }
  .log-row > :nth-child(2) { grid-area: ev; justify-self: end; }
  .log-row > :nth-child(3) { grid-area: ok; }
  .log-row > :nth-child(4) {
    grid-area: sk; min-width: 0;
    overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  }
  .log-row > :nth-child(5) { grid-area: ip; }
  .log-row > :nth-child(6) {
    grid-area: msg; white-space: normal; word-break: break-all;
  }
  .log-row > :nth-child(6):not(:empty) {
    border-top: 1px dashed rgba(26, 26, 26, 0.15);
    padding-top: 5px;
  }
}
</style>

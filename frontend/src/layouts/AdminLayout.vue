<script setup lang="ts">
import { computed, h, onUnmounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import {
  NLayout, NLayoutSider, NLayoutContent, NDrawer, NDrawerContent, NButton, NIcon
} from 'naive-ui'
import type { MenuOption } from 'naive-ui'
import {
  SpeedometerOutline, MenuOutline,
  KeyOutline, BookmarksOutline,
  ServerOutline, CubeOutline, CodeOutline, TimeOutline,
  DocumentTextOutline, SendOutline, ColorPaletteOutline, EyedropOutline, ColorWandOutline,
  CloudOutline, LinkOutline, SettingsOutline, ReceiptOutline, CardOutline, AppsOutline,
  BulbOutline, ShieldCheckmarkOutline
} from '@vicons/ionicons5'
import { useAuthStore } from '../stores/auth'
import SiderNav from './SiderNav.vue'


const route = useRoute()
const router = useRouter()
const auth = useAuthStore()

const collapsed = ref(false)

// ---- 响应式：≤768px 隐藏固定侧栏，改由顶栏汉堡按钮唤出抽屉 ----
const mobileQuery = window.matchMedia('(max-width: 768px)')
const isMobile = ref(mobileQuery.matches)
const drawerOpen = ref(false)

function onViewportChange(e: MediaQueryListEvent) {
  isMobile.value = e.matches
  // 回到桌面宽度时抽屉没有意义，直接收起
  if (!e.matches) drawerOpen.value = false
}
mobileQuery.addEventListener('change', onViewportChange)
onUnmounted(() => mobileQuery.removeEventListener('change', onViewportChange))

// 移动端：路由变化后自动收起抽屉
watch(() => route.fullPath, () => { drawerOpen.value = false })

function icon(comp: any) {
  return () => h(NIcon, null, { default: () => h(comp) })
}

const menuOptions = computed<MenuOption[]>(() => {
  const options: MenuOption[] = [
    { label: '仪表盘', key: '/dashboard', icon: icon(SpeedometerOutline) },
    { label: '密码管理', key: '/vault', icon: icon(KeyOutline) },
    { label: '书签导航', key: '/bookmarks', icon: icon(BookmarksOutline) },
    {
      type: 'group',
      label: '网盘',
      key: 'disk-group',
      children: [
        { label: '我的文件', key: '/disk', icon: icon(CloudOutline) },
        { label: '分享链接', key: '/disk/shares', icon: icon(LinkOutline) }
      ]
    },
    {
      type: 'group',
      label: '通用工具',
      key: 'util-group',
      children: [
        { label: 'JSON 工具', key: '/tools/json', icon: icon(CodeOutline) },
        { label: '时间戳转换', key: '/tools/timestamp', icon: icon(TimeOutline) },
        { label: 'Markdown', key: '/tools/markdown', icon: icon(DocumentTextOutline) },
        { label: '接口调试', key: '/tools/postman', icon: icon(SendOutline) },
        { label: '取色板', key: '/tools/color', icon: icon(ColorPaletteOutline) },
        { label: '图片拾色', key: '/tools/color-image', icon: icon(EyedropOutline) },
        { label: '渐变图鉴', key: '/tools/gradient', icon: icon(ColorWandOutline) }
      ]
    }
  ]
  if (auth.isAdmin) {
    options.push(
      {
        type: 'group',
        label: '支付',
        key: 'pay-group',
        children: [
          { label: '支付配置', key: '/pay/config', icon: icon(CardOutline) },
          { label: '订单管理', key: '/pay', icon: icon(ReceiptOutline) }
        ]
      },
      {
        type: 'group',
        label: '授权系统',
        key: 'license-group',
        children: [
          { label: '项目管理', key: '/licenses/apps', icon: icon(AppsOutline) },
          { label: '卡密管理', key: '/licenses', icon: icon(KeyOutline) }
        ]
      },
      {
        type: 'group',
        label: '验证码',
        key: 'captcha-group',
        children: [
          { label: '接入方密钥', key: '/captcha', icon: icon(ShieldCheckmarkOutline) },
          { label: '调用流水', key: '/captcha/logs', icon: icon(DocumentTextOutline) }
        ]
      },
      {
        type: 'group',
        label: '系统管理',
        key: 'admin-group',
        children: [
          { label: '服务器', key: '/servers', icon: icon(ServerOutline) },
          { label: '数据库', key: '/dbm', icon: icon(CubeOutline) },
          { label: '记忆库', key: '/memories', icon: icon(BulbOutline) },
          { label: '系统设置', key: '/settings', icon: icon(SettingsOutline) },
        ]
      }
    )
  }
  return options
})

// 服务器详情归位到 /servers 菜单项
const activeKey = computed(() =>
  route.path.startsWith('/servers/') ? '/servers' : route.path
)

// ---- 页签栏：访问过的页面沉淀为标签，keep-alive 保活可切回 ----
type TabItem = { key: string; title: string }
const tabs = ref<TabItem[]>([])
const MAX_TABS = 12

watch(() => route.fullPath, p => {
  if (!tabs.value.some(t => t.key === p)) {
    tabs.value.push({ key: p, title: (route.meta.title as string) || p })
    if (tabs.value.length > MAX_TABS) tabs.value.shift()
  }
}, { immediate: true })

function goTab(key: string) {
  if (key !== route.fullPath) void router.push(key)
}

function closeTab(key: string, ev?: Event) {
  ev?.stopPropagation()
  const i = tabs.value.findIndex(t => t.key === key)
  if (i < 0) return
  tabs.value.splice(i, 1)
  if (route.fullPath === key) {
    const next = tabs.value[i] ?? tabs.value[i - 1]
    void router.push(next?.key ?? '/dashboard')
  }
}

function onMenuSelect(key: string) {
  drawerOpen.value = false
  if (key !== route.path) void router.push(key)
}

function doLogout() {
  void auth.logout().then(() => router.replace('/login'))
}

const QQ_GROUP = '1106849765'
const qqCopied = ref(false)
async function copyQqGroup() {
  try {
    await navigator.clipboard.writeText(QQ_GROUP)
  } catch {
    const ta = document.createElement('textarea')
    ta.value = QQ_GROUP
    document.body.appendChild(ta)
    ta.select()
    document.execCommand('copy')
    ta.remove()
  }
  qqCopied.value = true
  setTimeout(() => { qqCopied.value = false }, 1600)
}
</script>

<template>
  <n-layout has-sider style="height: 100vh">
    <n-layout-sider
      v-if="!isMobile"
      class="cb-sider"
      :width="224"
      :collapsed-width="64"
      :collapsed="collapsed"
      collapse-mode="width"
      show-trigger="bar"
      @update:collapsed="collapsed = $event"
    >
      <SiderNav
        :collapsed="collapsed"
        :menu-options="menuOptions"
        :active-key="activeKey"
        :qq-copied="qqCopied"
        @select="onMenuSelect"
        @logout="doLogout"
        @copy-qq="copyQqGroup"
      />
    </n-layout-sider>

    <n-layout>
      <div v-if="isMobile" class="cb-mobile-bar">
        <n-button quaternary circle class="bar-burger" @click="drawerOpen = true">
          <template #icon><n-icon :size="21"><MenuOutline /></n-icon></template>
        </n-button>
        <div class="bar-title">池易工作箱</div>
      </div>

      <div class="cb-tabs">
        <div
          v-for="t in tabs" :key="t.key" class="cb-tab"
          :class="{ on: t.key === route.fullPath }"
          @click="goTab(t.key)" @mousedown.middle.prevent="closeTab(t.key)"
        >
          <span>{{ t.title }}</span>
          <span class="x" title="关闭" @click="closeTab(t.key, $event)">×</span>
        </div>
      </div>

      <n-layout-content class="cb-content" :native-scrollbar="false">
        <router-view v-slot="{ Component }">
          <keep-alive :max="MAX_TABS">
            <component :is="Component" :key="route.fullPath" />
          </keep-alive>
        </router-view>
      </n-layout-content>
    </n-layout>

    <n-drawer v-model:show="drawerOpen" placement="left" :width="268" class="cb-nav-drawer">
      <n-drawer-content :native-scrollbar="false" body-content-style="padding: 0;">
        <SiderNav
          :collapsed="false"
          :menu-options="menuOptions"
          :active-key="activeKey"
          :qq-copied="qqCopied"
          @select="onMenuSelect"
          @logout="doLogout"
          @copy-qq="copyQqGroup"
        />
      </n-drawer-content>
    </n-drawer>

  </n-layout>
</template>

<style scoped>
</style>

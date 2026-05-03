<template>
  <div class="flex gap-8px">
    <el-card
      shadow="never"
      style="flex: 4"
      :body-style="{ display: 'flex', flexDirection: 'column', justifyContent: 'center' }"
    >
      <template #header>
        <div class="flex items-center justify-between">
          <span>设备概览</span>
          <el-select
            v-model="selectedSite"
            placeholder="选择站点"
            style="width: 140px"
            size="small"
          >
            <el-option
              v-for="site in siteList"
              :key="site.value"
              :label="site.label"
              :value="site.value"
            />
          </el-select>
        </div>
      </template>

      <div class="flex items-center justify-around">
        <template v-for="(item, index) in deviceOverview" :key="index">
          <div class="flex flex-col items-center py-8px" style="flex: 1">
            <span class="text-24px font-bold" :style="{ color: item.color }">{{ item.value }}</span>
            <span class="mt-8px text-13px text-gray-500">{{ item.label }}</span>
          </div>
          <div
            v-if="index !== deviceOverview.length - 1"
            style="width: 1px; height: 36px; background-color: #e4e7ed; flex-shrink: 0"
          ></div>
        </template>
      </div>
    </el-card>
    <el-card
      shadow="never"
      style="flex: 1"
      :body-style="{ display: 'flex', flexDirection: 'column', justifyContent: 'center' }"
    >
      <template #header>
        <span>监控</span>
      </template>
      <div
        v-for="item in monitorList"
        :key="item.label"
        class="flex items-center justify-between mb-12px last:mb-0"
      >
        <el-text>{{ item.label }}</el-text>
        <el-tag :type="item.type">{{ item.value }}</el-tag>
      </div>
    </el-card>
    <el-card
      shadow="never"
      style="flex: 1"
      :body-style="{ display: 'flex', flexDirection: 'column', justifyContent: 'center' }"
    >
      <template #header>
        <span>公告</span>
      </template>
    </el-card>
  </div>

  <el-card shadow="never">
    <template #header>
      <div class="h-3 flex justify-between">
        <span>本月充电次数/金额/电量(次/元/kW·h)</span>
      </div>
    </template>
    <el-skeleton :loading="loading" animated>
      <Echart :options="chargingMixOptions" :height="320" />
    </el-skeleton>
  </el-card>
</template>
<script lang="ts" setup>
import { set } from 'lodash-es'
import { EChartsOption } from 'echarts'
import { formatTime } from '@/utils'

import { useUserStore } from '@/store/modules/user'
// import { useWatermark } from '@/hooks/web/useWatermark'
import type { WorkplaceTotal, Project, Notice, Shortcut } from './types'
import { pieOptions, barOptions } from './echarts-data'
import { useRouter } from 'vue-router'

defineOptions({ name: 'Index' })

const { t } = useI18n()
const router = useRouter()
const userStore = useUserStore()
// const { setWatermark } = useWatermark()
const loading = ref(true)
const avatar = userStore.getUser.avatar

const deviceOverview = [
  { value: 128, label: '设备总数', color: '#409EFF' },
  { value: 96, label: '在线设备', color: '#67C23A' },
  { value: 18, label: '离线设备', color: '#909399' },
  { value: 7, label: '告警设备', color: '#E6A23C' },
  { value: 3, label: '故障设备', color: '#F56C6C' },
  { value: 4, label: '未激活', color: '#C0C4CC' }
]

const selectedSite = ref('all')
const siteList = [
  { label: '全部站点', value: 'all' },
  { label: '站点 A', value: 'a' },
  { label: '站点 B', value: 'b' },
  { label: '站点 C', value: 'c' }
]

const monitorList = [
  { label: 'CPU 使用率', value: '32%', type: 'success' },
  { label: '内存使用率', value: '67%', type: 'warning' },
  { label: '磁盘使用率', value: '45%', type: 'success' },
  { label: '网络状态', value: '正常', type: 'success' },
  { label: '服务状态', value: '异常', type: 'danger' }
]

const now = new Date()
const currentYear = now.getFullYear()
const currentMonth = now.getMonth()
const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate()
const dayLabels = Array.from({ length: daysInMonth }, (_, index) => `${index + 1}`)

const monthlyChargeCount = dayLabels.map((_, index) => {
  return Number((0.4 + Math.abs(Math.sin(index / 4)) * 1.4).toFixed(1))
})
const monthlyAmount = dayLabels.map((_, index) => {
  return Number((8 + Math.abs(Math.sin(index / 5 + 0.8)) * 15).toFixed(1))
})
const monthlyPower = dayLabels.map((_, index) => {
  return Number((6 + Math.abs(Math.cos(index / 6 + 0.4)) * 14).toFixed(1))
})

const chargingMixOptions = reactive<EChartsOption>({
  tooltip: {
    trigger: 'axis'
  },
  legend: {
    data: ['本月充电次数', '本月充电金额', '本月充电电量']
  },
  grid: {
    top: 50,
    left: 45,
    right: 45,
    bottom: 35
  },
  xAxis: {
    type: 'category',
    boundaryGap: true,
    data: dayLabels,
    axisLabel: {
      interval: 2
    }
  },
  yAxis: [
    {
      type: 'value',
      name: '金额/电量',
      min: 0,
      max: 25,
      interval: 5
    },
    {
      type: 'value',
      name: '本月充电次数',
      min: 0,
      max: 2,
      interval: 0.5
    }
  ],
  series: [
    {
      name: '本月充电次数',
      type: 'bar',
      yAxisIndex: 1,
      data: monthlyChargeCount,
      barMaxWidth: 14,
      itemStyle: {
        color: '#409EFF'
      }
    },
    {
      name: '本月充电金额',
      type: 'line',
      smooth: true,
      yAxisIndex: 0,
      data: monthlyAmount,
      itemStyle: {
        color: '#67C23A'
      }
    },
    {
      name: '本月充电电量',
      type: 'line',
      smooth: true,
      yAxisIndex: 0,
      data: monthlyPower,
      itemStyle: {
        color: '#E6A23C'
      }
    }
  ]
}) as EChartsOption
const username = userStore.getUser.nickname
const pieOptionsData = reactive<EChartsOption>(pieOptions) as EChartsOption
// 获取统计数
let totalSate = reactive<WorkplaceTotal>({
  project: 0,
  access: 0,
  todo: 0
})

const getCount = async () => {
  const data = {
    project: 40,
    access: 2340,
    todo: 10
  }
  totalSate = Object.assign(totalSate, data)
}

// 获取项目数
let projects = reactive<Project[]>([])
const getProject = async () => {
  const data = [
    {
      name: 'ruoyi-vue-pro',
      icon: 'simple-icons:springboot',
      message: 'github.com/YunaiV/ruoyi-vue-pro',
      personal: 'Spring Boot 单体架构',
      time: new Date('2025-01-02'),
      color: '#6DB33F'
    },
    {
      name: 'yudao-ui-admin-vue3',
      icon: 'ep:element-plus',
      message: 'github.com/yudaocode/yudao-ui-admin-vue3',
      personal: 'Vue3 + element-plus 管理后台',
      time: new Date('2025-02-03'),
      color: '#409EFF'
    },
    {
      name: 'yudao-ui-mall-uniapp',
      icon: 'icon-park-outline:mall-bag',
      message: 'github.com/yudaocode/yudao-ui-mall-uniapp',
      personal: 'Vue3 + uniapp 商城手机端',
      time: new Date('2025-03-04'),
      color: '#ff4d4f'
    },
    {
      name: 'yudao-cloud',
      icon: 'material-symbols:cloud-outline',
      message: 'github.com/YunaiV/yudao-cloud',
      personal: 'Spring Cloud 微服务架构',
      time: new Date('2025-04-05'),
      color: '#1890ff'
    },
    {
      name: 'yudao-ui-admin-vben',
      icon: 'devicon:antdesign',
      message: 'github.com/yudaocode/yudao-ui-admin-vben',
      personal: 'Vue3 + vben5(antd) 管理后台',
      time: new Date('2025-05-06'),
      color: '#e18525'
    },
    {
      name: 'yudao-ui-admin-uniapp',
      icon: 'ant-design:mobile',
      message: 'github.com/yudaocode/yudao-ui-admin-uniapp',
      personal: 'Vue3 + uniapp 管理手机端',
      time: new Date('2025-06-01'),
      color: '#2979ff'
    }
  ]
  projects = Object.assign(projects, data)
}

// 获取通知公告
let notice = reactive<Notice[]>([])
const getNotice = async () => {
  const data = [
    {
      title: '系统支持 JDK 8/17/21，Vue 2/3',
      type: '技术兼容性',
      keys: ['JDK', 'Vue'],
      date: new Date()
    },
    {
      title: '后端提供 Spring Boot 2.7/3.2 + Cloud 双架构',
      type: '架构灵活性',
      keys: ['Boot', 'Cloud'],
      date: new Date()
    },
    {
      title: '全部开源，个人与企业可 100% 直接使用，无需授权',
      type: '开源免授权',
      keys: ['无需授权'],
      date: new Date()
    },
    {
      title: '国内使用最广泛的快速开发平台，远超 10w+ 企业使用',
      type: '广泛企业认可',
      keys: ['最广泛', '10w+'],
      date: new Date()
    }
  ]
  notice = Object.assign(notice, data)
}

// 获取快捷入口
let shortcut = reactive<Shortcut[]>([])

const getShortcut = async () => {
  const data = [
    {
      name: '首页',
      icon: 'ion:home-outline',
      url: '/',
      color: '#1fdaca'
    },
    {
      name: '商城中心',
      icon: 'ep:shop',
      url: '/mall/home',
      color: '#ff6b6b'
    },
    {
      name: 'AI 大模型',
      icon: 'tabler:ai',
      url: '/ai/chat',
      color: '#7c3aed'
    },
    {
      name: 'ERP 系统',
      icon: 'simple-icons:erpnext',
      url: '/erp/home',
      color: '#3fb27f'
    },
    {
      name: 'CRM 系统',
      icon: 'simple-icons:civicrm',
      url: '/crm/backlog',
      color: '#4daf1bc9'
    },
    {
      name: 'IoT 物联网',
      icon: 'fa-solid:hdd',
      url: '/iot/home',
      color: '#1a73e8'
    }
  ]
  shortcut = Object.assign(shortcut, data)
}

// 用户来源
const getUserAccessSource = async () => {
  const data = [
    { value: 335, name: 'analysis.directAccess' },
    { value: 310, name: 'analysis.mailMarketing' },
    { value: 234, name: 'analysis.allianceAdvertising' },
    { value: 135, name: 'analysis.videoAdvertising' },
    { value: 1548, name: 'analysis.searchEngines' }
  ]
  set(
    pieOptionsData,
    'legend.data',
    data.map((v) => t(v.name))
  )
  pieOptionsData!.series![0].data = data.map((v) => {
    return {
      name: t(v.name),
      value: v.value
    }
  })
}
const barOptionsData = reactive<EChartsOption>(barOptions) as EChartsOption

// 周活跃量
const getWeeklyUserActivity = async () => {
  const data = [
    { value: 13253, name: 'analysis.monday' },
    { value: 34235, name: 'analysis.tuesday' },
    { value: 26321, name: 'analysis.wednesday' },
    { value: 12340, name: 'analysis.thursday' },
    { value: 24643, name: 'analysis.friday' },
    { value: 1322, name: 'analysis.saturday' },
    { value: 1324, name: 'analysis.sunday' }
  ]
  set(
    barOptionsData,
    'xAxis.data',
    data.map((v) => t(v.name))
  )
  set(barOptionsData, 'series', [
    {
      name: t('analysis.activeQuantity'),
      data: data.map((v) => v.value),
      type: 'bar'
    }
  ])
}

const getAllApi = async () => {
  await Promise.all([
    getCount(),
    getProject(),
    getNotice(),
    getShortcut(),
    getUserAccessSource(),
    getWeeklyUserActivity()
  ])
  loading.value = false
}

const handleProjectClick = (message: string) => {
  window.open(`https://${message}`, '_blank')
}

const handleShortcutClick = (url: string) => {
  router.push(url)
}

getAllApi()
</script>

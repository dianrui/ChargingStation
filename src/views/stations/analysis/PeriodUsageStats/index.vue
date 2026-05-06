<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px">
      <el-form-item prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="请输入代理商名称"
        >
          <el-option label="代理商A" value="agent-a" />
          <el-option label="代理商B" value="agent-b" />
          <el-option label="代理商C" value="agent-c" />
        </el-select>
      </el-form-item>

      <el-form-item prop="displayType">
        <el-select v-model="queryParams.displayType" class="!w-180px" placeholder="显示所有">
          <el-option label="显示所有" value="all" />
          <el-option label="仅显示高活跃" value="active" />
          <el-option label="仅显示低活跃" value="inactive" />
        </el-select>
      </el-form-item>

      <el-form-item prop="timeType">
        <el-select v-model="queryParams.timeType" class="!w-160px" placeholder="请选择时间类型">
          <el-option label="日" value="day" />
          <el-option label="月" value="month" />
          <el-option label="年" value="year" />
        </el-select>
      </el-form-item>

      <el-form-item prop="dateValue">
        <el-date-picker
          v-model="queryParams.dateValue"
          :type="datePickerType"
          :format="datePickerFormat"
          :value-format="datePickerFormat"
          class="!w-180px"
          placeholder="请选择日期"
        />
      </el-form-item>

      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" />搜索</el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <div class="chart-container">
      <el-row :gutter="16" class="chart-row">
        <el-col :xs="24" :sm="24" :md="16" :lg="16" :xl="16" class="chart-col">
          <Echart :options="lineChartOptions" :height="'100%'" />
        </el-col>
        <el-col :xs="24" :sm="24" :md="8" :lg="8" :xl="8" class="chart-col">
          <div class="pie-panel">
            <Echart :options="maxUsagePieOptions" :height="'100%'" class="pie-item" />
            <Echart :options="minUsagePieOptions" :height="'100%'" class="pie-item" />
          </div>
        </el-col>
      </el-row>
    </div>
  </ContentWrap>
</template>

<script lang="ts" setup>
import type { EChartsOption } from 'echarts'
import dayjs from 'dayjs'

defineOptions({ name: 'PeriodUsageStats' })

const queryParams = reactive({
  agentName: 'agent-a',
  displayType: 'all',
  timeType: 'day' as 'day' | 'month' | 'year',
  dateValue: dayjs().format('YYYY-MM-DD')
})

const xAxisData = ref<string[]>([])
const lineData = ref<number[]>([])

const datePickerType = computed(() => {
  if (queryParams.timeType === 'day') return 'date'
  if (queryParams.timeType === 'month') return 'month'
  return 'year'
})

const datePickerFormat = computed(() => {
  if (queryParams.timeType === 'day') return 'YYYY-MM-DD'
  if (queryParams.timeType === 'month') return 'YYYY-MM'
  return 'YYYY'
})

const seededRandom = (seed: number) => {
  let value = seed % 2147483647
  if (value <= 0) value += 2147483646
  value = (value * 16807) % 2147483647
  return (value - 1) / 2147483646
}

const getScenarioFactor = () => {
  const agentFactorMap: Record<string, number> = {
    'agent-a': 1,
    'agent-b': 0.95,
    'agent-c': 1.08
  }
  const displayFactorMap: Record<string, number> = {
    all: 1,
    active: 1.12,
    inactive: 0.82
  }
  return (
    (agentFactorMap[queryParams.agentName] ?? 1) * (displayFactorMap[queryParams.displayType] ?? 1)
  )
}

const clampUsage = (value: number) => Number(Math.max(0, Math.min(1, value)).toFixed(3))

const buildDaySeriesData = (seedBase: number, count: number) => {
  const factor = getScenarioFactor()
  return Array.from({ length: count }, (_, hour) => {
    const noise = (seededRandom(seedBase + hour) - 0.5) * 0.09
    const morningPeak = 0.3 * Math.exp(-Math.pow((hour - 10) / 2.5, 2))
    const eveningPeak = 0.34 * Math.exp(-Math.pow((hour - 19) / 3, 2))
    const valleyReduction = 0.12 * Math.exp(-Math.pow((hour - 3) / 2.1, 2))
    const base = 0.22 + morningPeak + eveningPeak - valleyReduction + noise
    return clampUsage(base * factor)
  })
}

const buildMonthSeriesData = (seedBase: number, count: number) => {
  const factor = getScenarioFactor()
  return Array.from({ length: count }, (_, index) => {
    const day = index + 1
    const date = dayjs(`${queryParams.dateValue}-${String(day).padStart(2, '0')}`)
    const isWeekend = [0, 6].includes(date.day())
    const weeklyWave = 0.09 * Math.sin(((index + 2) / 7) * Math.PI)
    const weekendDrop = isWeekend ? -0.08 : 0
    const noise = (seededRandom(seedBase + index) - 0.5) * 0.08
    const base = 0.55 + weeklyWave + weekendDrop + noise
    return clampUsage(base * factor)
  })
}

const buildYearSeriesData = (seedBase: number, count: number) => {
  const factor = getScenarioFactor()
  return Array.from({ length: count }, (_, index) => {
    const month = index + 1
    const seasonalWave = 0.12 * Math.sin(((month + 1) / 12) * Math.PI * 2)
    const noise = (seededRandom(seedBase + index) - 0.5) * 0.07
    const base = 0.5 + seasonalWave + noise
    return clampUsage(base * factor)
  })
}

const refreshXAxisData = () => {
  const now = dayjs()
  if (queryParams.timeType === 'day') {
    const selectedDay = dayjs(queryParams.dateValue)
    const hourCount = selectedDay.isAfter(now, 'day')
      ? now.hour() + 1
      : selectedDay.isSame(now, 'day')
        ? now.hour() + 1
        : 24
    xAxisData.value = Array.from(
      { length: hourCount },
      (_, index) => `${String(index).padStart(2, '0')}时`
    )
    return
  }

  if (queryParams.timeType === 'month') {
    const selectedMonth = dayjs(`${queryParams.dateValue}-01`)
    const dayCount = selectedMonth.isAfter(now, 'month')
      ? now.date()
      : selectedMonth.isSame(now, 'month')
        ? now.date()
        : selectedMonth.daysInMonth()
    xAxisData.value = Array.from(
      { length: dayCount },
      (_, index) => `${String(index + 1).padStart(2, '0')}日`
    )
    return
  }

  const selectedYear = dayjs(`${queryParams.dateValue}-01-01`)
  const monthCount = selectedYear.isAfter(now, 'year')
    ? now.month() + 1
    : selectedYear.isSame(now, 'year')
      ? now.month() + 1
      : 12
  xAxisData.value = Array.from(
    { length: monthCount },
    (_, index) => `${String(index + 1).padStart(2, '0')}月`
  )
}

const refreshChart = () => {
  refreshXAxisData()
  const seedString = `${queryParams.agentName}-${queryParams.displayType}-${queryParams.timeType}-${queryParams.dateValue}`
  const seedBase = seedString.split('').reduce((sum, char) => sum + char.charCodeAt(0), 0)
  if (queryParams.timeType === 'day') {
    lineData.value = buildDaySeriesData(seedBase, xAxisData.value.length)
    return
  }
  if (queryParams.timeType === 'month') {
    lineData.value = buildMonthSeriesData(seedBase, xAxisData.value.length)
    return
  }
  lineData.value = buildYearSeriesData(seedBase, xAxisData.value.length)
}

const handleQuery = () => {
  refreshChart()
}

const usageStats = computed(() => {
  const total = lineData.value.reduce((sum, value) => sum + value, 0)
  const max = lineData.value.length ? Math.max(...lineData.value) : 0
  const min = lineData.value.length ? Math.min(...lineData.value) : 0
  return {
    total: Number(total.toFixed(3)),
    max: Number(max.toFixed(3)),
    min: Number(min.toFixed(3))
  }
})

const lineChartOptions = computed<EChartsOption>(() => {
  return {
    title: {
      text: '充电站时段充电时长',
      left: 'center',
      top: 8,
      textStyle: {
        fontSize: 16,
        fontWeight: 600
      }
    },
    tooltip: {
      trigger: 'axis'
    },
    grid: {
      top: 70,
      left: 45,
      right: 20,
      bottom: 30,
      containLabel: true
    },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: xAxisData.value
    },
    yAxis: {
      type: 'value',
      min: 0,
      max: 1,
      interval: 0.2
    },
    series: [
      {
        name: '时段充电时长',
        type: 'line',
        smooth: true,
        symbol: 'circle',
        symbolSize: 6,
        lineStyle: {
          width: 3,
          color: '#409EFF'
        },
        areaStyle: {
          color: 'rgba(64, 158, 255, 0.15)'
        },
        data: lineData.value
      }
    ]
  }
})

const maxUsagePieOptions = computed<EChartsOption>(() => {
  return {
    title: {
      text: '时段使用最高时长占比',
      left: 'center',
      top: 6,
      textStyle: {
        fontSize: 14,
        fontWeight: 600
      }
    },
    tooltip: {
      trigger: 'item'
    },
    series: [
      {
        type: 'pie',
        radius: ['38%', '64%'],
        center: ['50%', '58%'],
        label: {
          formatter: '{b}: {d}%'
        },
        data: [
          { name: '使用总时长', value: usageStats.value.total },
          { name: '时段使用最高时长', value: usageStats.value.max }
        ]
      }
    ]
  }
})

const minUsagePieOptions = computed<EChartsOption>(() => {
  return {
    title: {
      text: '时段使用最少时长占比',
      left: 'center',
      top: 6,
      textStyle: {
        fontSize: 14,
        fontWeight: 600
      }
    },
    tooltip: {
      trigger: 'item'
    },
    series: [
      {
        type: 'pie',
        radius: ['38%', '64%'],
        center: ['50%', '58%'],
        label: {
          formatter: '{b}: {d}%'
        },
        data: [
          { name: '使用总时长', value: usageStats.value.total },
          { name: '时段使用最少时长', value: usageStats.value.min }
        ]
      }
    ]
  }
})

watch(
  () => queryParams.timeType,
  (value) => {
    if (value === 'day') {
      queryParams.dateValue = dayjs().format('YYYY-MM-DD')
      return
    }
    if (value === 'month') {
      queryParams.dateValue = dayjs().format('YYYY-MM')
      return
    }
    queryParams.dateValue = dayjs().format('YYYY')
  }
)

watch(
  () => [
    queryParams.agentName,
    queryParams.displayType,
    queryParams.timeType,
    queryParams.dateValue
  ],
  () => {
    refreshChart()
  },
  { immediate: true }
)
</script>

<style scoped lang="scss">
.chart-container {
  height: calc(100vh - 280px);
  min-height: 560px;
}

.chart-row {
  height: 100%;
}

.chart-col {
  height: 100%;
}

.pie-panel {
  display: flex;
  flex-direction: column;
  height: 100%;
  gap: 16px;
}

.pie-item {
  flex: 1;
  min-height: 0;
}

@media (max-width: 991px) {
  .chart-container {
    height: auto;
    min-height: 0;
  }

  .chart-col {
    height: auto;
    min-height: 420px;
  }

  .pie-panel {
    min-height: 420px;
  }

  .pie-item {
    min-height: 202px;
  }
}
</style>

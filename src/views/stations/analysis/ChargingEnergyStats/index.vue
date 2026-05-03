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
          <el-option label="仅显示有电量" value="has-fee" />
          <el-option label="仅显示低电量" value="low-fee" />
        </el-select>
      </el-form-item>

      <el-form-item prop="deviceType">
        <el-select v-model="queryParams.deviceType" class="!w-180px" placeholder="所有设备类型">
          <el-option label="所有设备类型" value="all" />
          <el-option label="交流桩" value="ac" />
          <el-option label="直流桩" value="dc" />
        </el-select>
      </el-form-item>

      <el-form-item prop="pileId">
        <el-select
          v-model="queryParams.pileId"
          class="!w-180px"
          clearable
          placeholder="请输入电桩ID"
        >
          <el-option label="全部电桩" value="" />
          <el-option label="桩ID-1001" value="1001" />
          <el-option label="桩ID-1002" value="1002" />
          <el-option label="桩ID-1003" value="1003" />
        </el-select>
      </el-form-item>

      <el-form-item prop="timeType">
        <el-select v-model="queryParams.timeType" class="!w-160px" placeholder="请选择时间类型">
          <el-option label="日" value="day" />
          <el-option label="月" value="month" />
        </el-select>
      </el-form-item>

      <el-form-item prop="dateValue">
        <el-date-picker
          v-model="queryParams.dateValue"
          :type="queryParams.timeType === 'day' ? 'date' : 'month'"
          :format="queryParams.timeType === 'day' ? 'YYYY-MM-DD' : 'YYYY-MM'"
          :value-format="queryParams.timeType === 'day' ? 'YYYY-MM-DD' : 'YYYY-MM'"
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
    <Echart :options="chartOptions" :height="420" />
  </ContentWrap>
</template>

<script lang="ts" setup>
import type { EChartsOption } from 'echarts'
import dayjs from 'dayjs'

defineOptions({ name: 'ChargingEnergyStats' })

const queryParams = reactive({
  agentName: 'agent-a',
  displayType: 'all',
  deviceType: 'all',
  pileId: '',
  timeType: 'day' as 'day' | 'month',
  dateValue: dayjs().format('YYYY-MM-DD')
})

const xAxisData = ref<string[]>([])
const chartData = ref<number[]>([])

const seededRandom = (seed: number) => {
  let value = seed % 2147483647
  if (value <= 0) value += 2147483646
  value = (value * 16807) % 2147483647
  return (value - 1) / 2147483646
}

const getScenarioMultiplier = () => {
  const agentFactorMap: Record<string, number> = {
    'agent-a': 1,
    'agent-b': 0.92,
    'agent-c': 1.08
  }
  const deviceFactorMap: Record<string, number> = {
    all: 1,
    ac: 0.84,
    dc: 1.15
  }
  const displayFactorMap: Record<string, number> = {
    all: 1,
    'has-fee': 1,
    'low-fee': 0.68
  }
  return (
    (agentFactorMap[queryParams.agentName] ?? 1) *
    (deviceFactorMap[queryParams.deviceType] ?? 1) *
    (displayFactorMap[queryParams.displayType] ?? 1)
  )
}

const clampValue = (value: number) => {
  const min = queryParams.displayType === 'has-fee' ? 0.4 : 0
  return Number(Math.max(min, Math.min(18, value)).toFixed(3))
}

const buildDaySeriesData = (seedBase: number) => {
  const factor = getScenarioMultiplier()
  return Array.from({ length: 24 }, (_, hour) => {
    const noise = (seededRandom(seedBase + hour) - 0.5) * 1.4
    const morningPeak = 6.2 * Math.exp(-Math.pow((hour - 10) / 2.4, 2))
    const eveningPeak = 7.4 * Math.exp(-Math.pow((hour - 19) / 2.9, 2))
    const valleyReduction = 1.2 * Math.exp(-Math.pow((hour - 3) / 2.2, 2))
    const base = 1.4 + morningPeak + eveningPeak - valleyReduction + noise
    return clampValue(base * factor)
  })
}

const buildMonthSeriesData = (count: number, seedBase: number) => {
  const factor = getScenarioMultiplier()
  return Array.from({ length: count }, (_, index) => {
    const day = index + 1
    const date = dayjs(`${queryParams.dateValue}-${String(day).padStart(2, '0')}`)
    const isWeekend = [0, 6].includes(date.day())
    const weeklyWave = 2.2 * Math.sin(((index + 2) / 7) * Math.PI)
    const weekendDrop = isWeekend ? -2.8 : 0
    const noise = (seededRandom(seedBase + index) - 0.5) * 1.6
    const base = 9.1 + weeklyWave + weekendDrop + noise
    return clampValue(base * factor)
  })
}

const refreshChart = () => {
  const now = dayjs()
  if (queryParams.timeType === 'day') {
    const selectedDay = dayjs(queryParams.dateValue)
    const isFutureDay = selectedDay.isAfter(now, 'day')
    const hourCount = isFutureDay
      ? now.hour() + 1
      : selectedDay.isSame(now, 'day')
        ? now.hour() + 1
        : 24
    xAxisData.value = Array.from({ length: hourCount }, (_, index) => {
      return `${String(index).padStart(2, '0')}时`
    })
  } else {
    const selectedMonth = dayjs(`${queryParams.dateValue}-01`)
    const isFutureMonth = selectedMonth.isAfter(now, 'month')
    const dayCount = isFutureMonth
      ? now.date()
      : selectedMonth.isSame(now, 'month')
        ? now.date()
        : selectedMonth.daysInMonth()
    xAxisData.value = Array.from({ length: dayCount }, (_, index) => {
      return `${String(index + 1).padStart(2, '0')}日`
    })
  }

  const seedString = `${queryParams.agentName}-${queryParams.displayType}-${queryParams.deviceType}-${queryParams.pileId}-${queryParams.timeType}-${queryParams.dateValue}`
  const seedBase = seedString.split('').reduce((sum, char) => sum + char.charCodeAt(0), 0)
  chartData.value =
    queryParams.timeType === 'day'
      ? buildDaySeriesData(seedBase)
      : buildMonthSeriesData(xAxisData.value.length, seedBase)
}

const handleQuery = () => {
  refreshChart()
}

const chartTitle = computed(() => {
  const total = chartData.value.reduce((sum, value) => sum + value, 0)
  return `${queryParams.dateValue}的充电电量总计: ${total.toFixed(3)}`
})

const chartOptions = computed<EChartsOption>(() => {
  return {
    title: {
      text: chartTitle.value,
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
      max: 18,
      interval: 3
    },
    series: [
      {
        name: '充电电量',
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
        data: chartData.value
      }
    ]
  }
})

watch(
  () => queryParams.timeType,
  (value) => {
    queryParams.dateValue =
      value === 'day' ? dayjs().format('YYYY-MM-DD') : dayjs().format('YYYY-MM')
  }
)

watch(
  () => [
    queryParams.agentName,
    queryParams.displayType,
    queryParams.deviceType,
    queryParams.pileId,
    queryParams.timeType,
    queryParams.dateValue
  ],
  () => {
    refreshChart()
  },
  { immediate: true }
)
</script>

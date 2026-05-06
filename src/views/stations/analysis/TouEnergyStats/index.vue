<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px">
      <el-form-item prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="请输入代理商"
        >
          <el-option label="代理商A" value="agent-a" />
          <el-option label="代理商B" value="agent-b" />
          <el-option label="代理商C" value="agent-c" />
        </el-select>
      </el-form-item>

      <el-form-item prop="displayType">
        <el-select v-model="queryParams.displayType" class="!w-180px" placeholder="显示所有">
          <el-option label="显示所有" value="all" />
          <el-option label="仅显示高电量" value="high" />
          <el-option label="仅显示低电量" value="low" />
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
    <div class="percent-row">
      <div v-for="item in periodPercentList" :key="item.name" class="percent-card">
        <Echart :options="buildPercentPieOptions(item)" :height="64" :width="64" />
        <div class="percent-text">
          <div class="percent-value">{{ item.percentText }}</div>
          <div class="percent-label">{{ item.name }}所占百分比</div>
        </div>
      </div>
    </div>

    <Echart :options="chartOptions" :height="420" />
  </ContentWrap>
</template>

<script lang="ts" setup>
import type { EChartsOption } from 'echarts'
import dayjs from 'dayjs'

defineOptions({ name: 'TouEnergyStats' })

const queryParams = reactive({
  agentName: 'agent-a',
  displayType: 'all',
  timeType: 'day' as 'day' | 'month' | 'year',
  dateValue: dayjs().format('YYYY-MM-DD')
})

const periodLabels = ['尖时段', '峰时段', '平时段', '谷时段', '深谷时段']
const chartData = ref<number[]>([])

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

const getScenarioMultiplier = () => {
  const agentFactorMap: Record<string, number> = {
    'agent-a': 1,
    'agent-b': 0.93,
    'agent-c': 1.07
  }
  const displayFactorMap: Record<string, number> = {
    all: 1,
    high: 1.12,
    low: 0.78
  }
  return (
    (agentFactorMap[queryParams.agentName] ?? 1) * (displayFactorMap[queryParams.displayType] ?? 1)
  )
}

const getYAxisConfig = computed(() => {
  if (queryParams.timeType === 'day') {
    return { min: 0, max: 1, interval: 0.2 }
  }
  if (queryParams.timeType === 'month') {
    return { min: 0, max: 50, interval: 10 }
  }
  return { min: 0, max: 15000, interval: 3000 }
})

const clampValue = (value: number) => {
  if (queryParams.timeType === 'day') {
    return Number(Math.max(0, Math.min(1, value)).toFixed(3))
  }
  if (queryParams.timeType === 'month') {
    return Number(Math.max(0, Math.min(50, value)).toFixed(3))
  }
  return Number(Math.max(0, Math.min(15000, value)).toFixed(3))
}

const buildDaySeriesData = (seedBase: number) => {
  const factor = getScenarioMultiplier()
  return Array.from({ length: periodLabels.length }, (_, index) => {
    const noise = (seededRandom(seedBase + index) - 0.5) * 0.08
    const baseMap = [0.86, 0.75, 0.58, 0.34, 0.21]
    const base = baseMap[index] + noise
    return clampValue(base * factor)
  })
}

const buildMonthSeriesData = (seedBase: number) => {
  const factor = getScenarioMultiplier()
  return Array.from({ length: periodLabels.length }, (_, index) => {
    const noise = (seededRandom(seedBase + index) - 0.5) * 4
    const baseMap = [42, 36, 28, 16, 8]
    const base = baseMap[index] + noise
    return clampValue(base * factor)
  })
}

const buildYearSeriesData = (seedBase: number) => {
  const factor = getScenarioMultiplier()
  return Array.from({ length: periodLabels.length }, (_, index) => {
    const noise = (seededRandom(seedBase + index) - 0.5) * 1200
    const baseMap = [12200, 9800, 7600, 4300, 2100]
    const base = baseMap[index] + noise
    return clampValue(base * factor)
  })
}

const refreshChart = () => {
  const seedString = `${queryParams.agentName}-${queryParams.displayType}-${queryParams.timeType}-${queryParams.dateValue}`
  const seedBase = seedString.split('').reduce((sum, char) => sum + char.charCodeAt(0), 0)
  if (queryParams.timeType === 'day') {
    chartData.value = buildDaySeriesData(seedBase)
    return
  }
  if (queryParams.timeType === 'month') {
    chartData.value = buildMonthSeriesData(seedBase)
    return
  }
  chartData.value = buildYearSeriesData(seedBase)
}

const handleQuery = () => {
  refreshChart()
}

const periodPercentList = computed(() => {
  const total = chartData.value.reduce((sum, value) => sum + value, 0)
  return periodLabels.map((name, index) => {
    const value = chartData.value[index] ?? 0
    const percent = total > 0 ? (value / total) * 100 : 0
    return {
      name,
      value,
      percent,
      percentText: `${percent.toFixed(2)}%`
    }
  })
})

const buildPercentPieOptions = (item: { name: string; percent: number }): EChartsOption => {
  return {
    color: ['#409EFF', '#EEF2F8'],
    tooltip: {
      trigger: 'item'
    },
    series: [
      {
        type: 'pie',
        radius: ['62%', '84%'],
        center: ['50%', '50%'],
        silent: true,
        label: { show: false },
        data: [
          { name: item.name, value: Number(item.percent.toFixed(2)) },
          { name: '其他', value: Number((100 - item.percent).toFixed(2)) }
        ]
      }
    ]
  }
}

const chartOptions = computed<EChartsOption>(() => {
  const total = chartData.value.reduce((sum, value) => sum + value, 0)
  return {
    title: {
      text: `${queryParams.dateValue}分时电量总计: ${total.toFixed(3)}`,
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
      boundaryGap: true,
      data: periodLabels
    },
    yAxis: {
      type: 'value',
      min: getYAxisConfig.value.min,
      max: getYAxisConfig.value.max,
      interval: getYAxisConfig.value.interval,
      name: 'kw'
    },
    series: [
      {
        name: '分时电量',
        type: 'bar',
        barMaxWidth: 42,
        itemStyle: {
          borderRadius: [6, 6, 0, 0],
          color: '#409EFF'
        },
        data: chartData.value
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
.percent-row {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 12px;
  margin-bottom: 16px;
}

.percent-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border: 1px solid var(--el-border-color-lighter);
  border-radius: 8px;
  padding: 8px 10px;
  min-height: 84px;
}

.percent-text {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 6px;
}

.percent-value {
  color: var(--el-color-primary);
  font-size: 16px;
  font-weight: 600;
  line-height: 1;
}

.percent-label {
  color: var(--el-text-color-regular);
  font-size: 12px;
  line-height: 1.2;
  text-align: right;
}

@media (max-width: 1360px) {
  .percent-row {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 900px) {
  .percent-row {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .percent-row {
    grid-template-columns: 1fr;
  }
}
</style>

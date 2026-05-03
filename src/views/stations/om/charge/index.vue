<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="96px"
    >
      <el-form-item label="代理商名称" prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="请输入代理商名称"
        >
          <el-option label="代理商A" value="agent-a" />
          <el-option label="代理商B" value="agent-b" />
        </el-select>
      </el-form-item>
      <el-form-item label="桩标号" prop="pileCode">
        <el-input
          v-model="queryParams.pileCode"
          class="!w-220px"
          clearable
          placeholder="请输入桩标号"
        />
      </el-form-item>
      <el-form-item label="卡号" prop="cardNo">
        <el-input
          v-model="queryParams.cardNo"
          class="!w-220px"
          clearable
          placeholder="请输入卡号"
        />
      </el-form-item>
      <el-form-item label="站点" prop="stationId">
        <el-select
          v-model="queryParams.stationId"
          class="!w-220px"
          clearable
          placeholder="所有站点"
        >
          <el-option label="所有站点" value="" />
          <el-option label="站点A" value="a" />
          <el-option label="站点B" value="b" />
        </el-select>
      </el-form-item>
      <el-form-item label="充电类型" prop="chargeType">
        <el-select
          v-model="queryParams.chargeType"
          class="!w-220px"
          clearable
          placeholder="显示所有充电类型"
        >
          <el-option label="显示所有充电类型" value="" />
          <el-option label="快充" value="fast" />
          <el-option label="慢充" value="slow" />
        </el-select>
      </el-form-item>
      <el-form-item label="时间段" prop="timeRange">
        <el-date-picker
          v-model="queryParams.timeRange"
          class="!w-220px"
          end-placeholder="结束时间"
          start-placeholder="开始时间"
          type="datetimerange"
          value-format="YYYY-MM-DD HH:mm:ss"
        />
      </el-form-item>

      <template v-if="showMoreFilters">
        <el-form-item label="时间查询类型" prop="timeQueryType">
          <el-select
            v-model="queryParams.timeQueryType"
            class="!w-220px"
            clearable
            placeholder="开始时间查询"
          >
            <el-option label="开始时间查询" value="start" />
            <el-option label="结束时间查询" value="end" />
          </el-select>
        </el-form-item>
        <el-form-item label="车队名称" prop="fleetName">
          <el-input
            v-model="queryParams.fleetName"
            class="!w-220px"
            clearable
            placeholder="请输入车队名称"
          />
        </el-form-item>
        <el-form-item label="自编码" prop="selfCode">
          <el-input
            v-model="queryParams.selfCode"
            class="!w-220px"
            clearable
            placeholder="请输入自编码"
          />
        </el-form-item>
        <el-form-item label="桩名称" prop="pileName">
          <el-input
            v-model="queryParams.pileName"
            class="!w-220px"
            clearable
            placeholder="请输入桩名称"
          />
        </el-form-item>
        <el-form-item label="充电订单号" prop="orderNo">
          <el-input
            v-model="queryParams.orderNo"
            class="!w-220px"
            clearable
            placeholder="请输入充电订单号"
          />
        </el-form-item>
        <el-form-item label="充电企业" prop="enterpriseId">
          <el-select
            v-model="queryParams.enterpriseId"
            class="!w-220px"
            clearable
            placeholder="请选择充电企业"
          >
            <el-option label="企业A" value="ent-a" />
            <el-option label="企业B" value="ent-b" />
          </el-select>
        </el-form-item>
        <el-form-item label="设备类型" prop="deviceType">
          <el-select
            v-model="queryParams.deviceType"
            class="!w-220px"
            clearable
            placeholder="所有设备类型"
          >
            <el-option label="所有设备类型" value="" />
            <el-option label="交流桩" value="ac" />
            <el-option label="直流桩" value="dc" />
          </el-select>
        </el-form-item>
        <el-form-item label="优惠类型" prop="discountType">
          <el-select
            v-model="queryParams.discountType"
            class="!w-220px"
            clearable
            placeholder="所有优惠类型"
          >
            <el-option label="所有优惠类型" value="" />
            <el-option label="无优惠" value="none" />
            <el-option label="满减" value="full-reduce" />
            <el-option label="折扣" value="discount" />
          </el-select>
        </el-form-item>
        <el-form-item label="启动类型" prop="startType">
          <el-select
            v-model="queryParams.startType"
            class="!w-220px"
            clearable
            placeholder="所有启动类型"
          >
            <el-option label="所有启动类型" value="" />
            <el-option label="刷卡启动" value="card" />
            <el-option label="扫码启动" value="scan" />
            <el-option label="远程启动" value="remote" />
          </el-select>
        </el-form-item>
        <el-form-item label="车牌号" prop="plateNo">
          <el-input
            v-model="queryParams.plateNo"
            class="!w-220px"
            clearable
            placeholder="请输入车牌号"
          />
        </el-form-item>
        <el-form-item label="导出类型" prop="exportType">
          <el-select
            v-model="queryParams.exportType"
            class="!w-220px"
            clearable
            placeholder="全部导出"
          >
            <el-option label="全部导出" value="all" />
            <el-option label="站点分类导出" value="by-station" />
          </el-select>
        </el-form-item>
      </template>

      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" />搜索</el-button>
        <el-button type="success" plain :loading="exportLoading" @click="handleExport">
          <Icon icon="ep:download" />导出文件
        </el-button>
        <el-button link type="primary" @click="showMoreFilters = !showMoreFilters">
          {{ showMoreFilters ? '收起筛选' : '展开筛选' }}
          <Icon :icon="showMoreFilters ? 'ep:arrow-up' : 'ep:arrow-down'" class="ml-4px" />
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <div class="mb-12px flex items-center gap-10px flex-wrap">
      <span class="text-13px text-gray-600">显示表头</span>
      <el-select
        v-model="selectedColumnProps"
        class="!w-620px"
        multiple
        collapse-tags
        collapse-tags-tooltip
        filterable
        placeholder="请选择显示表头"
      >
        <el-option
          v-for="item in allColumns"
          :key="item.prop"
          :label="item.label"
          :value="item.prop"
        />
      </el-select>
    </div>

    <div class="w-full overflow-x-auto">
      <el-table v-loading="loading" :data="list" :fit="false" :style="{ minWidth: tableMinWidth }">
        <el-table-column
          v-for="column in visibleColumns"
          :key="column.prop"
          :label="column.label"
          :prop="column.prop"
          align="center"
          min-width="150"
          show-overflow-tooltip
        >
          <template #default="scope">
            {{ formatCell(scope.row[column.prop]) }}
          </template>
        </el-table-column>
        <el-table-column fixed="right" label="操作" width="180" align="center">
          <template #default="scope">
            <el-button link type="primary" @click="handleViewCurve(scope.row)">曲线</el-button>
            <el-button link type="primary" @click="handleViewDiscountDetail(scope.row)">
              优惠详情
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <Pagination
      v-model:limit="queryParams.pageSize"
      v-model:page="queryParams.pageNo"
      :total="total"
      @pagination="getList"
    />
  </ContentWrap>

  <el-dialog
    v-model="curveDialogVisible"
    width="1200px"
    append-to-body
    @opened="handleCurveDialogOpened"
  >
    <el-card shadow="never">
      <template #header>
        <div class="flex items-center justify-between">
          <span class="font-600">曲线详情</span>
          <el-button type="primary" @click="handleDownloadCurveImage">
            <Icon icon="ep:download" />下载图片
          </el-button>
        </div>
      </template>

      <Echart ref="curveChartRef" :options="curveChartOptions" :height="420" />
    </el-card>
  </el-dialog>

  <el-dialog v-model="discountDialogVisible" title="优惠详情" width="560px" append-to-body>
    <el-card shadow="never">
      <div class="grid grid-cols-2 gap-y-12px text-14px">
        <div class="text-gray-500">充电订单号：</div>
        <div>{{ currentDiscountRow?.orderNo || '-' }}</div>
        <div class="text-gray-500">优惠类型：</div>
        <div>{{ currentDiscountRow?.discountType || '-' }}</div>
        <div class="text-gray-500">优惠详情：</div>
        <div>{{ discountDetailText }}</div>
      </div>
    </el-card>
  </el-dialog>
</template>

<script lang="ts" setup>
import type { EChartsOption } from 'echarts'
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsOmChargeRecord' })

const message = useMessage()

const loading = ref(false)
const total = ref(2)
const showMoreFilters = ref(false)
const exportLoading = ref(false)
const queryFormRef = ref()
const queryParams = reactive({
  pageNo: 1,
  pageSize: 10,
  agentName: '',
  pileCode: '',
  cardNo: '',
  stationId: '',
  chargeType: '',
  timeRange: [],
  timeQueryType: 'start',
  fleetName: '',
  selfCode: '',
  pileName: '',
  orderNo: '',
  enterpriseId: '',
  deviceType: '',
  discountType: '',
  startType: '',
  plateNo: '',
  exportType: 'all'
})

const allColumns = [
  { label: '商户名称', prop: 'merchantName' },
  { label: '充电站名称', prop: 'stationName' },
  { label: '代理商名称', prop: 'agentName' },
  { label: '充电桩名称', prop: 'pileName' },
  { label: '充电桩编号', prop: 'pileCode' },
  { label: 'VIN', prop: 'vin' },
  { label: '车牌号', prop: 'plateNo' },
  { label: '自编码', prop: 'selfCode' },
  { label: '车队', prop: 'fleetName' },
  { label: '充电枪号', prop: 'gunNo' },
  { label: '开始SOC', prop: 'startSoc' },
  { label: '结束SOC', prop: 'endSoc' },
  { label: '充电电量（kW·h）', prop: 'energy' },
  { label: '（￥）总费用', prop: 'totalFee' },
  { label: '（￥）折扣后总费用', prop: 'discountedTotalFee' },
  { label: '电费', prop: 'electricFee' },
  { label: '服务费', prop: 'serviceFee' },
  { label: '尖时长', prop: 'tipDuration' },
  { label: '峰时长', prop: 'peakDuration' },
  { label: '平时长', prop: 'flatDuration' },
  { label: '谷时长', prop: 'valleyDuration' },
  { label: '深谷时长', prop: 'deepValleyDuration' },
  { label: '尖电量', prop: 'tipEnergy' },
  { label: '峰电量', prop: 'peakEnergy' },
  { label: '平电量', prop: 'flatEnergy' },
  { label: '谷电量', prop: 'valleyEnergy' },
  { label: '深谷电量', prop: 'deepValleyEnergy' },
  { label: '尖费用', prop: 'tipFee' },
  { label: '峰费用', prop: 'peakFee' },
  { label: '平费用', prop: 'flatFee' },
  { label: '谷费用', prop: 'valleyFee' },
  { label: '深谷费用', prop: 'deepValleyFee' },
  { label: '余额', prop: 'balance' },
  { label: '持卡人', prop: 'cardHolder' },
  { label: '卡号', prop: 'cardNo' },
  { label: '充电订单号', prop: 'orderNo' },
  { label: '手机号', prop: 'phone' },
  { label: '支付类型', prop: 'payType' },
  { label: '充电开始时间', prop: 'startTime' },
  { label: '充电结束时间', prop: 'endTime' },
  { label: '创建时间', prop: 'createTime' },
  { label: '结束原因', prop: 'endReason' },
  { label: '第三方平台', prop: 'thirdPlatform' },
  { label: '充电时长', prop: 'chargeDuration' },
  { label: '所属企业', prop: 'enterpriseName' },
  { label: '设备类型', prop: 'deviceType' },
  { label: '优惠类型', prop: 'discountType' },
  { label: '启动类型', prop: 'startType' }
]

const selectedColumnProps = ref(allColumns.map((item) => item.prop))
const visibleColumns = computed(() =>
  allColumns.filter((item) => selectedColumnProps.value.includes(item.prop))
)
const tableMinWidth = computed(() => `${Math.max(1200, visibleColumns.value.length * 150)}px`)

const list = ref([
  {
    merchantName: '商户A',
    stationName: '站点A',
    agentName: '代理商A',
    orderNo: 'CD202605030001',
    pileName: 'Y0108-7KW单枪交流桩',
    pileCode: '25010820250520001',
    vin: 'LSVFB2A25N2012345',
    plateNo: '粤A12345',
    selfCode: 'SELF-0001',
    fleetName: '城配车队',
    gunNo: '1',
    startSoc: 35,
    endSoc: 78,
    totalFee: 8.4,
    discountedTotalFee: 7.8,
    electricFee: 6.5,
    serviceFee: 1.9,
    tipDuration: '0分',
    peakDuration: '20分',
    flatDuration: '18分',
    valleyDuration: '22分',
    deepValleyDuration: '0分',
    tipEnergy: 0,
    peakEnergy: 2.1,
    flatEnergy: 1.7,
    valleyEnergy: 1.8,
    deepValleyEnergy: 0,
    tipFee: 0,
    peakFee: 3.1,
    flatFee: 2.6,
    valleyFee: 2.7,
    deepValleyFee: 0,
    balance: 52.2,
    cardHolder: '张三',
    cardNo: '622202360001',
    phone: '13800000001',
    payType: '账户余额',
    chargeType: '慢充',
    createTime: '2026-05-03 10:19:52',
    endReason: '用户主动停止',
    thirdPlatform: '无',
    chargeDuration: '58分',
    enterpriseName: '企业A',
    deviceType: '交流桩',
    discountType: '折扣',
    discountDetail: '',
    startType: '刷卡启动',
    startTime: '2026-05-03 10:20:00',
    endTime: '2026-05-03 11:18:00',
    energy: 5.6,
    amount: 8.4
  },
  {
    merchantName: '商户B',
    stationName: '站点B',
    agentName: '代理商B',
    orderNo: 'CD202605030002',
    pileName: 'Y0108-7KW单枪交流桩',
    pileCode: '25010820250520002',
    vin: 'LGBH12E03P4011122',
    plateNo: '粤B67890',
    selfCode: 'SELF-0002',
    fleetName: '新能源车队',
    gunNo: '2',
    startSoc: 22,
    endSoc: 91,
    totalFee: 26.8,
    discountedTotalFee: 25.0,
    electricFee: 21.2,
    serviceFee: 5.6,
    tipDuration: '5分',
    peakDuration: '18分',
    flatDuration: '10分',
    valleyDuration: '9分',
    deepValleyDuration: '3分',
    tipEnergy: 1.8,
    peakEnergy: 4.2,
    flatEnergy: 3.4,
    valleyEnergy: 3.1,
    deepValleyEnergy: 1.7,
    tipFee: 3.5,
    peakFee: 7.6,
    flatFee: 6.1,
    valleyFee: 5.4,
    deepValleyFee: 4.2,
    balance: 16.3,
    cardHolder: '李四',
    cardNo: '622202360002',
    phone: '13900000002',
    payType: '微信支付',
    chargeType: '快充',
    createTime: '2026-05-03 11:59:43',
    endReason: '充满自动结束',
    thirdPlatform: '平台X',
    chargeDuration: '45分',
    enterpriseName: '企业B',
    deviceType: '直流桩',
    discountType: '满减',
    discountDetail: '活动满30减1.8元',
    startType: '扫码启动',
    startTime: '2026-05-03 12:00:00',
    endTime: '2026-05-03 12:45:00',
    energy: 14.2,
    amount: 26.8
  }
])

const getList = async () => {
  loading.value = true
  try {
    // TODO: 对接真实充电记录分页接口
  } finally {
    loading.value = false
  }
}

const handleQuery = () => {
  queryParams.pageNo = 1
  getList()
}

const mapSelectValue = (value: string, mapper: Record<string, string>) => {
  if (!value) {
    return ''
  }
  return mapper[value] ?? value
}

const getTimeValue = (value: unknown) => {
  if (!value || typeof value !== 'string') {
    return NaN
  }
  return new Date(value.replace(/-/g, '/')).getTime()
}

const getFilteredRows = () => {
  const agentValue = mapSelectValue(queryParams.agentName, {
    'agent-a': '代理商A',
    'agent-b': '代理商B'
  })
  const stationValue = mapSelectValue(queryParams.stationId, {
    a: '站点A',
    b: '站点B'
  })
  const chargeTypeValue = mapSelectValue(queryParams.chargeType, {
    fast: '快充',
    slow: '慢充'
  })
  const enterpriseValue = mapSelectValue(queryParams.enterpriseId, {
    'ent-a': '企业A',
    'ent-b': '企业B'
  })
  const deviceTypeValue = mapSelectValue(queryParams.deviceType, {
    ac: '交流桩',
    dc: '直流桩'
  })
  const discountTypeValue = mapSelectValue(queryParams.discountType, {
    none: '无优惠',
    'full-reduce': '满减',
    discount: '折扣'
  })
  const startTypeValue = mapSelectValue(queryParams.startType, {
    card: '刷卡启动',
    scan: '扫码启动',
    remote: '远程启动'
  })
  const [rangeStart, rangeEnd] = (queryParams.timeRange || []) as string[]
  const rangeStartTime = getTimeValue(rangeStart)
  const rangeEndTime = getTimeValue(rangeEnd)

  return list.value.filter((row) => {
    if (agentValue && row.agentName !== agentValue) return false
    if (queryParams.pileCode && !String(row.pileCode || '').includes(queryParams.pileCode))
      return false
    if (queryParams.cardNo && !String(row.cardNo || '').includes(queryParams.cardNo)) return false
    if (stationValue && row.stationName !== stationValue) return false
    if (chargeTypeValue && row.chargeType !== chargeTypeValue) return false
    if (queryParams.fleetName && !String(row.fleetName || '').includes(queryParams.fleetName))
      return false
    if (queryParams.selfCode && !String(row.selfCode || '').includes(queryParams.selfCode))
      return false
    if (queryParams.pileName && !String(row.pileName || '').includes(queryParams.pileName))
      return false
    if (queryParams.orderNo && !String(row.orderNo || '').includes(queryParams.orderNo))
      return false
    if (enterpriseValue && row.enterpriseName !== enterpriseValue) return false
    if (deviceTypeValue && row.deviceType !== deviceTypeValue) return false
    if (discountTypeValue && row.discountType !== discountTypeValue) return false
    if (startTypeValue && row.startType !== startTypeValue) return false
    if (queryParams.plateNo && !String(row.plateNo || '').includes(queryParams.plateNo))
      return false

    if (!Number.isNaN(rangeStartTime) && !Number.isNaN(rangeEndTime)) {
      const compareField = queryParams.timeQueryType === 'end' ? 'endTime' : 'startTime'
      const compareTime = getTimeValue(row[compareField])
      if (Number.isNaN(compareTime) || compareTime < rangeStartTime || compareTime > rangeEndTime) {
        return false
      }
    }

    return true
  })
}

const handleExport = async () => {
  exportLoading.value = true
  try {
    const filteredRows = getFilteredRows()
    if (!filteredRows.length) {
      message.warning('暂无可导出的筛选数据')
      return
    }
    if (!visibleColumns.value.length) {
      message.warning('请先选择至少一个导出表头')
      return
    }

    const exportRows = filteredRows.map((row) => {
      const exportRow: Record<string, unknown> = {}
      visibleColumns.value.forEach((column) => {
        exportRow[column.label] = formatCell(row[column.prop])
      })
      return exportRow
    })

    const worksheet = XLSX.utils.json_to_sheet(exportRows)
    worksheet['!cols'] = visibleColumns.value.map((column) => ({
      wch: Math.min(40, Math.max(12, column.label.length * 2))
    }))
    const workbook = XLSX.utils.book_new()
    XLSX.utils.book_append_sheet(workbook, worksheet, '充电记录')
    const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
    XLSX.writeFile(workbook, `充电记录_${timestamp}.xlsx`)
    message.success(`已导出 ${filteredRows.length} 条数据`)
  } finally {
    exportLoading.value = false
  }
}

const handleViewCurve = (row: Record<string, any>) => {
  currentCurveRow.value = row
  initCurveChartData()
  curveDialogVisible.value = true
}

const handleViewDiscountDetail = (row: Record<string, any>) => {
  currentDiscountRow.value = row
  discountDialogVisible.value = true
}

const formatCell = (value: unknown) => {
  if (value === undefined || value === null || value === '') {
    return '-'
  }
  return value
}

const curveDialogVisible = ref(false)
const currentCurveRow = ref<Record<string, any> | null>(null)
const discountDialogVisible = ref(false)
const currentDiscountRow = ref<Record<string, any> | null>(null)
const curveChartRef = ref<any>()
const curveXAxis = ref<string[]>([])
const curveSeriesData = reactive<Record<string, number[]>>({
  SOC: [],
  需求电流: [],
  需求电压: [],
  充电电流: [],
  充电电压: [],
  充电枪温度: [],
  出风口温度: [],
  单体最高电压: []
})

const formatHourMinute = (date: Date) => {
  const hour = `${date.getHours()}`.padStart(2, '0')
  const minute = `${date.getMinutes()}`.padStart(2, '0')
  return `${hour}:${minute}`
}

const randomInRange = (min: number, max: number) => {
  return Number((Math.random() * (max - min) + min).toFixed(2))
}

const buildTrendSeries = (base: number, volatility: number, pointCount: number) => {
  const result: number[] = []
  let current = base
  for (let i = 0; i < pointCount; i++) {
    current += randomInRange(-volatility, volatility)
    current = Math.max(-50, Math.min(250, current))
    result.push(Number(current.toFixed(2)))
  }
  return result
}

const initCurveChartData = () => {
  const now = new Date()
  const start = new Date(now.getTime() - 24 * 60 * 60 * 1000)
  const xAxisData: string[] = []
  for (let i = 0; i <= 24 * 60; i++) {
    const point = new Date(start.getTime() + i * 60 * 1000)
    xAxisData.push(formatHourMinute(point))
  }
  curveXAxis.value = xAxisData
  const pointCount = xAxisData.length

  curveSeriesData.SOC = buildTrendSeries(40, 8, pointCount)
  curveSeriesData.需求电流 = buildTrendSeries(60, 12, pointCount)
  curveSeriesData.需求电压 = buildTrendSeries(180, 10, pointCount)
  curveSeriesData.充电电流 = buildTrendSeries(55, 10, pointCount)
  curveSeriesData.充电电压 = buildTrendSeries(190, 12, pointCount)
  curveSeriesData.充电枪温度 = buildTrendSeries(35, 5, pointCount)
  curveSeriesData.出风口温度 = buildTrendSeries(28, 4, pointCount)
  curveSeriesData.单体最高电压 = buildTrendSeries(210, 6, pointCount)
}

const curveChartOptions = computed<EChartsOption>(() => {
  const names = [
    'SOC',
    '需求电流',
    '需求电压',
    '充电电流',
    '充电电压',
    '充电枪温度',
    '出风口温度',
    '单体最高电压'
  ]
  return {
    tooltip: {
      trigger: 'axis'
    },
    legend: {
      top: 0,
      type: 'scroll'
    },
    grid: {
      left: 40,
      right: 20,
      top: 50,
      bottom: 30,
      containLabel: true
    },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: curveXAxis.value
    },
    yAxis: {
      type: 'value',
      min: -50,
      max: 250,
      interval: 50
    },
    series: names.map((name) => ({
      name,
      type: 'line',
      stack: 'total',
      smooth: true,
      showSymbol: false,
      data: curveSeriesData[name] || []
    }))
  }
})

const handleDownloadCurveImage = () => {
  const instance = curveChartRef.value?.getEchartsInstance?.()
  if (!instance) {
    message.warning('图表未初始化完成')
    return
  }
  const base64 = instance.getDataURL({
    type: 'png',
    pixelRatio: 2,
    backgroundColor: '#fff'
  })
  const link = document.createElement('a')
  link.href = base64
  link.download = `曲线详情-${currentCurveRow.value?.orderNo || 'chart'}.png`
  link.click()
}

const handleCurveDialogOpened = async () => {
  await nextTick()
  const instance = curveChartRef.value?.getEchartsInstance?.()
  instance?.resize()
}

const discountDetailText = computed(() => {
  const detail = currentDiscountRow.value?.discountDetail
  return detail ? detail : '站务优惠'
})
</script>

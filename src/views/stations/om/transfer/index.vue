<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="96px"
    >
      <el-form-item label="手机号" prop="mobile">
        <el-input
          v-model="queryParams.mobile"
          class="!w-220px"
          clearable
          placeholder="请输入手机号"
        />
      </el-form-item>
      <el-form-item label="一级代理商" prop="firstAgent">
        <el-select
          v-model="queryParams.firstAgent"
          class="!w-220px"
          clearable
          placeholder="请输入一级代理商名称"
        >
          <el-option label="代理商A" value="代理商A" />
          <el-option label="代理商B" value="代理商B" />
        </el-select>
      </el-form-item>
      <el-form-item label="二级代理商" prop="secondAgent">
        <el-select
          v-model="queryParams.secondAgent"
          class="!w-220px"
          clearable
          placeholder="请选择二级代理商"
        >
          <el-option label="二级代理商A1" value="二级代理商A1" />
          <el-option label="二级代理商A2" value="二级代理商A2" />
          <el-option label="二级代理商B1" value="二级代理商B1" />
        </el-select>
      </el-form-item>
      <el-form-item label="转账状态" prop="transferStatus">
        <el-select
          v-model="queryParams.transferStatus"
          class="!w-220px"
          clearable
          placeholder="所有转账状态"
        >
          <el-option label="所有转账状态" value="" />
          <el-option label="转账成功" value="转账成功" />
          <el-option label="转账中" value="转账中" />
          <el-option label="转账失败" value="转账失败" />
        </el-select>
      </el-form-item>
      <el-form-item label="转账类型" prop="transferType">
        <el-select
          v-model="queryParams.transferType"
          class="!w-220px"
          clearable
          placeholder="所有转账类型"
        >
          <el-option label="所有转账类型" value="" />
          <el-option label="自动转账" value="自动转账" />
          <el-option label="手动转账" value="手动转账" />
        </el-select>
      </el-form-item>
      <el-form-item label="日期段" prop="dateRange">
        <el-date-picker
          v-model="queryParams.dateRange"
          class="!w-260px"
          clearable
          type="datetimerange"
          start-placeholder="开始时间"
          end-placeholder="结束时间"
          value-format="YYYY-MM-DD HH:mm:ss"
        />
      </el-form-item>

      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" />搜索</el-button>
        <el-button type="success" plain :loading="exportLoading" @click="handleExport">
          <Icon icon="ep:download" />导出文件
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table v-loading="loading" :data="pagedList" :fit="false" style="width: 100%">
      <el-table-column align="center" label="编号" prop="id" min-width="90" />
      <el-table-column align="center" label="转账方" prop="payer" min-width="140" />
      <el-table-column align="center" label="一级收款方" prop="firstPayee" min-width="140" />
      <el-table-column align="center" label="二级收款方" prop="secondPayee" min-width="140" />
      <el-table-column align="center" label="收款方号码" prop="payeeMobile" min-width="140" />
      <el-table-column align="center" label="商户订单号" prop="merchantOrderNo" min-width="180" />
      <el-table-column align="center" label="微信付款单号" prop="wxPayNo" min-width="180" />
      <el-table-column align="center" label="充电金额" prop="chargeAmount" min-width="110" />
      <el-table-column align="center" label="电费" prop="electricFee" min-width="100" />
      <el-table-column align="center" label="服务费" prop="serviceFee" min-width="100" />
      <el-table-column align="center" label="到账金额" prop="arrivalAmount" min-width="110" />
      <el-table-column align="center" label="手续费" prop="handlingFee" min-width="100" />
      <el-table-column align="center" label="转账状态" prop="transferStatus" min-width="120" />
      <el-table-column align="center" label="转账时间" prop="transferTime" min-width="170" />
      <el-table-column align="center" label="转账方式" prop="transferMethod" min-width="120" />
      <el-table-column align="center" label="转账类型" prop="transferType" min-width="120" />
      <el-table-column align="center" label="订单号" prop="orderNo" min-width="170" />
    </el-table>

    <Pagination
      v-model:page="queryParams.pageNo"
      v-model:limit="queryParams.pageSize"
      :total="total"
      @pagination="handlePageChange"
    />
  </ContentWrap>
</template>

<script lang="ts" setup>
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsOmTransferRecord' })

const message = useMessage()

interface TransferRecord {
  id: number
  payer: string
  firstPayee: string
  secondPayee: string
  payeeMobile: string
  merchantOrderNo: string
  wxPayNo: string
  chargeAmount: number
  electricFee: number
  serviceFee: number
  arrivalAmount: number
  handlingFee: number
  transferStatus: string
  transferTime: string
  transferMethod: string
  transferType: string
  orderNo: string
  firstAgent: string
  secondAgent: string
}

const loading = ref(false)
const exportLoading = ref(false)
const queryFormRef = ref()
const queryParams = reactive({
  pageNo: 1,
  pageSize: 10,
  mobile: '',
  firstAgent: '',
  secondAgent: '',
  transferStatus: '',
  transferType: '',
  dateRange: [] as string[]
})

const list = ref<TransferRecord[]>([
  {
    id: 1001,
    payer: '商户A',
    firstPayee: '一级收款方A',
    secondPayee: '二级收款方A1',
    payeeMobile: '13800000001',
    merchantOrderNo: 'MCH202605030001',
    wxPayNo: 'WX202605030001',
    chargeAmount: 56.8,
    electricFee: 42.6,
    serviceFee: 14.2,
    arrivalAmount: 54.8,
    handlingFee: 2,
    transferStatus: '转账成功',
    transferTime: '2026-05-03 10:30:00',
    transferMethod: '微信零钱',
    transferType: '自动转账',
    orderNo: 'OD202605030001',
    firstAgent: '代理商A',
    secondAgent: '二级代理商A1'
  },
  {
    id: 1002,
    payer: '商户B',
    firstPayee: '一级收款方B',
    secondPayee: '二级收款方B1',
    payeeMobile: '13900000002',
    merchantOrderNo: 'MCH202605030002',
    wxPayNo: 'WX202605030002',
    chargeAmount: 88.2,
    electricFee: 68.4,
    serviceFee: 19.8,
    arrivalAmount: 85.2,
    handlingFee: 3,
    transferStatus: '转账中',
    transferTime: '2026-05-03 11:40:00',
    transferMethod: '银行卡',
    transferType: '手动转账',
    orderNo: 'OD202605030002',
    firstAgent: '代理商B',
    secondAgent: '二级代理商B1'
  }
])

const getTimeValue = (value: string) => new Date(value.replace(/-/g, '/')).getTime()

const filteredList = computed(() => {
  const [start, end] = queryParams.dateRange
  const startTime = start ? getTimeValue(start) : NaN
  const endTime = end ? getTimeValue(end) : NaN

  return list.value.filter((item) => {
    if (queryParams.mobile && !item.payeeMobile.includes(queryParams.mobile)) return false
    if (queryParams.firstAgent && item.firstAgent !== queryParams.firstAgent) return false
    if (queryParams.secondAgent && item.secondAgent !== queryParams.secondAgent) return false
    if (queryParams.transferStatus && item.transferStatus !== queryParams.transferStatus)
      return false
    if (queryParams.transferType && item.transferType !== queryParams.transferType) return false
    if (!Number.isNaN(startTime) && !Number.isNaN(endTime)) {
      const current = getTimeValue(item.transferTime)
      if (current < startTime || current > endTime) return false
    }
    return true
  })
})

const total = computed(() => filteredList.value.length)

const pagedList = computed(() => {
  const start = (queryParams.pageNo - 1) * queryParams.pageSize
  return filteredList.value.slice(start, start + queryParams.pageSize)
})

const handlePageChange = () => {
  // 分页由 computed 自动处理
}

const handleQuery = () => {
  queryParams.pageNo = 1
}

const handleExport = async () => {
  exportLoading.value = true
  try {
    const rows = filteredList.value
    if (!rows.length) {
      message.warning('暂无可导出的数据')
      return
    }

    const exportRows = rows.map((item) => ({
      编号: item.id,
      转账方: item.payer,
      一级收款方: item.firstPayee,
      二级收款方: item.secondPayee,
      收款方号码: item.payeeMobile,
      商户订单号: item.merchantOrderNo,
      微信付款单号: item.wxPayNo,
      充电金额: item.chargeAmount,
      电费: item.electricFee,
      服务费: item.serviceFee,
      到账金额: item.arrivalAmount,
      手续费: item.handlingFee,
      转账状态: item.transferStatus,
      转账时间: item.transferTime,
      转账方式: item.transferMethod,
      转账类型: item.transferType,
      订单号: item.orderNo
    }))

    const worksheet = XLSX.utils.json_to_sheet(exportRows)
    const workbook = XLSX.utils.book_new()
    XLSX.utils.book_append_sheet(workbook, worksheet, '转账记录')
    const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
    XLSX.writeFile(workbook, `转账记录_${timestamp}.xlsx`)
    message.success(`已导出 ${rows.length} 条数据`)
  } finally {
    exportLoading.value = false
  }
}
</script>

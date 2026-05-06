<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px" label-width="110px">
      <el-form-item label="手机号" prop="mobile">
        <el-input
          v-model="queryParams.mobile"
          class="!w-220px"
          clearable
          placeholder="请输入手机号"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="一级代理商" prop="firstAgent">
        <el-select
          v-model="queryParams.firstAgent"
          class="!w-220px"
          clearable
          placeholder="请输入一级代理商名称"
        >
          <el-option v-for="item in firstAgentOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="二级代理商" prop="secondAgent">
        <el-select
          v-model="queryParams.secondAgent"
          class="!w-220px"
          clearable
          placeholder="请选择二级代理商"
        >
          <el-option v-for="item in secondAgentOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="转账状态" prop="transferStatus">
        <el-select
          v-model="queryParams.transferStatus"
          class="!w-220px"
          clearable
          placeholder="所有转账状态"
        >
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
          <el-option label="自动转账" value="自动转账" />
          <el-option label="手动转账" value="手动转账" />
        </el-select>
      </el-form-item>
      <el-form-item label="日期范围" prop="dateRange">
        <el-date-picker
          v-model="queryParams.dateRange"
          class="!w-320px"
          clearable
          type="datetimerange"
          start-placeholder="开始时间"
          end-placeholder="结束时间"
          value-format="YYYY-MM-DD HH:mm:ss"
        />
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" class="mr-5px" /> 搜索</el-button>
        <el-button type="success" plain @click="handleExport">
          <Icon icon="ep:download" class="mr-5px" /> 导出文件
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table :data="tableData" :fit="false" style="width: 100%">
      <el-table-column align="center" label="标号" prop="id" min-width="90" />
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
  </ContentWrap>
</template>

<script lang="ts" setup>
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsOmTransferRecord' })

interface TransferRecord {
  id: number
  payer: string
  firstPayee: string
  secondPayee: string
  payeeMobile: string
  merchantOrderNo: string
  wxPayNo: string
  chargeAmount: string
  electricFee: string
  serviceFee: string
  arrivalAmount: string
  handlingFee: string
  transferStatus: string
  transferTime: string
  transferMethod: string
  transferType: string
  orderNo: string
  firstAgent: string
  secondAgent: string
}

const message = useMessage()

const firstAgentOptions = ['代理商A', '代理商B']
const secondAgentOptions = ['二级代理商A1', '二级代理商A2', '二级代理商B1']

const queryParams = reactive({
  mobile: '',
  firstAgent: '',
  secondAgent: '',
  transferStatus: '',
  transferType: '',
  dateRange: [] as string[]
})

const sourceList = ref<TransferRecord[]>([
  {
    id: 1001,
    payer: '商户A',
    firstPayee: '一级收款方A',
    secondPayee: '二级收款方A1',
    payeeMobile: '13800000001',
    merchantOrderNo: 'MCH202605030001',
    wxPayNo: 'WX202605030001',
    chargeAmount: '56.80',
    electricFee: '42.60',
    serviceFee: '14.20',
    arrivalAmount: '54.80',
    handlingFee: '2.00',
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
    chargeAmount: '88.20',
    electricFee: '68.40',
    serviceFee: '19.80',
    arrivalAmount: '85.20',
    handlingFee: '3.00',
    transferStatus: '转账中',
    transferTime: '2026-05-03 11:40:00',
    transferMethod: '银行卡',
    transferType: '手动转账',
    orderNo: 'OD202605030002',
    firstAgent: '代理商B',
    secondAgent: '二级代理商B1'
  },
  {
    id: 1003,
    payer: '商户C',
    firstPayee: '一级收款方A',
    secondPayee: '二级收款方A2',
    payeeMobile: '13700000003',
    merchantOrderNo: 'MCH202605030003',
    wxPayNo: 'WX202605030003',
    chargeAmount: '66.00',
    electricFee: '50.00',
    serviceFee: '16.00',
    arrivalAmount: '63.50',
    handlingFee: '2.50',
    transferStatus: '转账失败',
    transferTime: '2026-05-03 13:15:00',
    transferMethod: '微信零钱',
    transferType: '自动转账',
    orderNo: 'OD202605030003',
    firstAgent: '代理商A',
    secondAgent: '二级代理商A2'
  }
])

const getTimeValue = (value: string) => new Date(value.replace(/-/g, '/')).getTime()

const filteredList = computed(() => {
  const [start, end] = queryParams.dateRange
  const startTime = start ? getTimeValue(start) : NaN
  const endTime = end ? getTimeValue(end) : NaN
  const mobile = queryParams.mobile.trim()

  return sourceList.value.filter((item) => {
    if (mobile && !item.payeeMobile.includes(mobile)) return false
    if (queryParams.firstAgent && item.firstAgent !== queryParams.firstAgent) return false
    if (queryParams.secondAgent && item.secondAgent !== queryParams.secondAgent) return false
    if (queryParams.transferStatus && item.transferStatus !== queryParams.transferStatus) {
      return false
    }
    if (queryParams.transferType && item.transferType !== queryParams.transferType) return false
    if (!Number.isNaN(startTime) && !Number.isNaN(endTime)) {
      const current = getTimeValue(item.transferTime)
      if (current < startTime || current > endTime) return false
    }
    return true
  })
})

const tableData = ref<TransferRecord[]>([])

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const handleQuery = () => {
  syncTableData()
}

const handleExport = () => {
  if (!filteredList.value.length) {
    message.warning('暂无可导出的数据')
    return
  }

  const exportRows = filteredList.value.map((item) => ({
    标号: item.id,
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
  message.success(`已导出 ${exportRows.length} 条数据`)
}

watch(
  filteredList,
  () => {
    syncTableData()
  },
  { immediate: true }
)
</script>

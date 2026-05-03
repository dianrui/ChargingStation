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
      <el-form-item label="Email" prop="email">
        <el-input v-model="queryParams.email" class="!w-220px" clearable placeholder="搜索email" />
      </el-form-item>
      <el-form-item label="站点" prop="stationId">
        <el-select
          v-model="queryParams.stationId"
          class="!w-220px"
          clearable
          placeholder="所有站点"
        >
          <el-option label="所有站点" value="" />
          <el-option label="南山站" value="南山站" />
          <el-option label="福田站" value="福田站" />
        </el-select>
      </el-form-item>
      <el-form-item label="代理商" prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="所有代理商"
        >
          <el-option label="所有代理商" value="" />
          <el-option label="代理商A" value="代理商A" />
          <el-option label="代理商B" value="代理商B" />
        </el-select>
      </el-form-item>
      <el-form-item label="发票种类" prop="invoiceType">
        <el-select
          v-model="queryParams.invoiceType"
          class="!w-220px"
          clearable
          placeholder="所有发票种类"
        >
          <el-option label="所有发票种类" value="" />
          <el-option label="电子普通发票" value="电子普通发票" />
          <el-option label="电子专用发票" value="电子专用发票" />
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
      <el-form-item label="开票状态" prop="invoiceStatus">
        <el-select
          v-model="queryParams.invoiceStatus"
          class="!w-220px"
          clearable
          placeholder="请选择开票状态"
        >
          <el-option label="待开票" value="待开票" />
          <el-option label="开票中" value="开票中" />
          <el-option label="已开票" value="已开票" />
          <el-option label="开票失败" value="开票失败" />
        </el-select>
      </el-form-item>
      <el-form-item label="运营平台" prop="platform">
        <el-select v-model="queryParams.platform" class="!w-220px" clearable placeholder="运营平台">
          <el-option label="全部平台" value="" />
          <el-option label="微信" value="微信" />
          <el-option label="支付宝" value="支付宝" />
        </el-select>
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
    <div class="w-full overflow-x-auto">
      <el-table
        v-loading="loading"
        :data="pagedList"
        :fit="false"
        :style="{ width: '100%', minWidth: '3600px' }"
      >
        <el-table-column align="center" label="编号" prop="id" min-width="90" />
        <el-table-column align="center" label="所属商户" prop="merchantName" min-width="130" />
        <el-table-column align="center" label="充电站名称" prop="stationName" min-width="140" />
        <el-table-column align="center" label="代理商名称" prop="agentName" min-width="130" />
        <el-table-column align="center" label="票种" prop="invoiceType" min-width="130" />
        <el-table-column align="center" label="抬头类型" prop="titleType" min-width="120" />
        <el-table-column align="center" label="抬头名称" prop="titleName" min-width="160" />
        <el-table-column align="center" label="税号" prop="taxNo" min-width="170" />
        <el-table-column align="center" label="发票号码" prop="invoiceNo" min-width="160" />
        <el-table-column align="center" label="税额" prop="taxAmount" min-width="100" />
        <el-table-column
          align="center"
          label="不含税金额"
          prop="amountExcludingTax"
          min-width="120"
        />
        <el-table-column align="center" label="充电电量" prop="chargeEnergy" min-width="110" />
        <el-table-column align="center" label="电费" prop="electricFee" min-width="100" />
        <el-table-column align="center" label="充电服务费" prop="serviceFee" min-width="120" />
        <el-table-column align="center" label="总费用" prop="totalAmount" min-width="100" />
        <el-table-column align="center" label="订单号" prop="orderNo" min-width="180" />
        <el-table-column align="center" label="发票流水号" prop="invoiceSerialNo" min-width="180" />
        <el-table-column
          align="center"
          label="发票图片地址"
          prop="invoiceImageUrl"
          min-width="220"
          show-overflow-tooltip
        />
        <el-table-column align="center" label="购方邮箱" prop="buyerEmail" min-width="170" />
        <el-table-column align="center" label="手机" prop="mobile" min-width="130" />
        <el-table-column align="center" label="提交日期" prop="submitDate" min-width="170" />
        <el-table-column align="center" label="是否推送" prop="isPushed" min-width="100" />
        <el-table-column align="center" label="发票状态" prop="invoiceStatus" min-width="120" />
        <el-table-column fixed="right" align="center" label="操作" width="120">
          <template #default="scope">
            <el-button link type="primary" @click="handlePreview(scope.row)">查看</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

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

defineOptions({ name: 'StationsOmInvoiceRecord' })

interface InvoiceRecord {
  id: number
  merchantName: string
  stationName: string
  agentName: string
  invoiceType: string
  titleType: string
  titleName: string
  taxNo: string
  invoiceNo: string
  taxAmount: number
  amountExcludingTax: number
  chargeEnergy: number
  electricFee: number
  serviceFee: number
  totalAmount: number
  orderNo: string
  invoiceSerialNo: string
  invoiceImageUrl: string
  buyerEmail: string
  mobile: string
  submitDate: string
  isPushed: string
  invoiceStatus: string
  platform: string
}

const message = useMessage()
const queryFormRef = ref()
const loading = ref(false)
const exportLoading = ref(false)

const queryParams = reactive({
  pageNo: 1,
  pageSize: 10,
  mobile: '',
  email: '',
  stationId: '',
  agentName: '',
  invoiceType: '',
  dateRange: [] as string[],
  invoiceStatus: '',
  platform: ''
})

const list = ref<InvoiceRecord[]>([
  {
    id: 1,
    merchantName: '商户A',
    stationName: '南山站',
    agentName: '代理商A',
    invoiceType: '电子普通发票',
    titleType: '企业',
    titleName: '深圳某新能源有限公司',
    taxNo: '91440300MA5G123456',
    invoiceNo: '0440026000001',
    taxAmount: 2.34,
    amountExcludingTax: 45.12,
    chargeEnergy: 32.5,
    electricFee: 40.25,
    serviceFee: 7.21,
    totalAmount: 47.46,
    orderNo: 'OD202605030001',
    invoiceSerialNo: 'INVFLOW202605030001',
    invoiceImageUrl: 'https://example.com/invoice/1.png',
    buyerEmail: 'finance-a@example.com',
    mobile: '13800000001',
    submitDate: '2026-05-03 09:30:00',
    isPushed: '是',
    invoiceStatus: '已开票',
    platform: '微信'
  },
  {
    id: 2,
    merchantName: '商户B',
    stationName: '福田站',
    agentName: '代理商B',
    invoiceType: '电子专用发票',
    titleType: '个人',
    titleName: '李四',
    taxNo: 'NA',
    invoiceNo: '0440026000002',
    taxAmount: 1.2,
    amountExcludingTax: 23.8,
    chargeEnergy: 16.2,
    electricFee: 21.1,
    serviceFee: 3.9,
    totalAmount: 25.0,
    orderNo: 'OD202605030002',
    invoiceSerialNo: 'INVFLOW202605030002',
    invoiceImageUrl: 'https://example.com/invoice/2.png',
    buyerEmail: 'li.si@example.com',
    mobile: '13900000002',
    submitDate: '2026-05-03 12:15:00',
    isPushed: '否',
    invoiceStatus: '开票中',
    platform: '支付宝'
  }
])

const getTimeValue = (value: string) => new Date(value.replace(/-/g, '/')).getTime()

const filteredList = computed(() => {
  const [start, end] = queryParams.dateRange
  const startTime = start ? getTimeValue(start) : NaN
  const endTime = end ? getTimeValue(end) : NaN

  return list.value.filter((item) => {
    if (queryParams.mobile && !item.mobile.includes(queryParams.mobile)) return false
    if (
      queryParams.email &&
      !item.buyerEmail.toLowerCase().includes(queryParams.email.toLowerCase())
    ) {
      return false
    }
    if (queryParams.stationId && item.stationName !== queryParams.stationId) return false
    if (queryParams.agentName && item.agentName !== queryParams.agentName) return false
    if (queryParams.invoiceType && item.invoiceType !== queryParams.invoiceType) return false
    if (queryParams.invoiceStatus && item.invoiceStatus !== queryParams.invoiceStatus) return false
    if (queryParams.platform && item.platform !== queryParams.platform) return false
    if (!Number.isNaN(startTime) && !Number.isNaN(endTime)) {
      const current = getTimeValue(item.submitDate)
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

const handleQuery = () => {
  queryParams.pageNo = 1
}

const handlePageChange = () => {
  // 通过计算属性自动分页
}

const handlePreview = (row: InvoiceRecord) => {
  if (!row.invoiceImageUrl) {
    message.warning('暂无发票图片地址')
    return
  }
  window.open(row.invoiceImageUrl, '_blank')
}

const handleExport = async () => {
  exportLoading.value = true
  try {
    if (!filteredList.value.length) {
      message.warning('暂无可导出的数据')
      return
    }
    const exportRows = filteredList.value.map((item) => ({
      编号: item.id,
      所属商户: item.merchantName,
      充电站名称: item.stationName,
      代理商名称: item.agentName,
      票种: item.invoiceType,
      抬头类型: item.titleType,
      抬头名称: item.titleName,
      税号: item.taxNo,
      发票号码: item.invoiceNo,
      税额: item.taxAmount,
      不含税金额: item.amountExcludingTax,
      充电电量: item.chargeEnergy,
      电费: item.electricFee,
      充电服务费: item.serviceFee,
      总费用: item.totalAmount,
      订单号: item.orderNo,
      发票流水号: item.invoiceSerialNo,
      发票图片地址: item.invoiceImageUrl,
      购方邮箱: item.buyerEmail,
      手机: item.mobile,
      提交日期: item.submitDate,
      是否推送: item.isPushed,
      发票状态: item.invoiceStatus
    }))
    const worksheet = XLSX.utils.json_to_sheet(exportRows)
    const workbook = XLSX.utils.book_new()
    XLSX.utils.book_append_sheet(workbook, worksheet, '开票记录')
    const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
    XLSX.writeFile(workbook, `开票记录_${timestamp}.xlsx`)
    message.success(`已导出 ${filteredList.value.length} 条数据`)
  } finally {
    exportLoading.value = false
  }
}
</script>

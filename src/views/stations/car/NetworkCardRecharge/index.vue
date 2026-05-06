<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px" label-width="110px">
      <el-form-item label="卡号" prop="cardNo">
        <el-input
          v-model="queryParams.cardNo"
          class="!w-220px"
          clearable
          placeholder="请输入卡号"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="代理商名称" prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="请输入代理商名称"
        >
          <el-option v-for="item in agentOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="日期时间段" prop="dateRange">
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
        <el-button type="primary" plain @click="handleCreate">
          <Icon icon="ep:plus" class="mr-5px" /> 新增
        </el-button>
        <el-button type="success" plain @click="handleExport">
          <Icon icon="ep:download" class="mr-5px" /> 导出
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table :data="tableData" style="width: 100%">
      <el-table-column label="编号" align="center" prop="id" min-width="80" />
      <el-table-column label="卡号" align="center" prop="cardNo" min-width="180" />
      <el-table-column label="充值金额" align="center" prop="amount" min-width="120" />
      <el-table-column label="所属商户" align="center" prop="merchantName" min-width="150" />
      <el-table-column label="所属代理商" align="center" prop="agentName" min-width="150" />
      <el-table-column label="充值类型" align="center" prop="rechargeType" min-width="120" />
      <el-table-column label="充值时间" align="center" prop="rechargeTime" min-width="180" />
    </el-table>
  </ContentWrap>

  <el-dialog v-model="dialogVisible" :title="dialogTitle" width="680px" append-to-body>
    <el-form ref="formRef" :model="formData" :rules="formRules" label-width="100px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="卡号" prop="cardNo">
            <el-input v-model="formData.cardNo" placeholder="请输入卡号" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="金额" prop="amountValue">
            <el-input-number
              v-model="formData.amountValue"
              :min="0.01"
              :precision="2"
              :step="50"
              class="!w-full"
              placeholder="请输入金额"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="充值类型" prop="rechargeType">
            <el-select v-model="formData.rechargeType" class="!w-full" placeholder="请选择充值类型">
              <el-option label="手动充值" value="手动充值" />
              <el-option label="自动充值" value="自动充值" />
              <el-option label="活动赠送" value="活动赠送" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属商户" prop="merchantName">
            <el-select v-model="formData.merchantName" class="!w-full" placeholder="请选择所属商户">
              <el-option v-for="item in merchantOptions" :key="item" :label="item" :value="item" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属代理商" prop="agentName">
            <el-select
              v-model="formData.agentName"
              clearable
              class="!w-full"
              placeholder="请选择所属代理商"
            >
              <el-option v-for="item in agentOptions" :key="item" :label="item" :value="item" />
            </el-select>
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitForm">确 定</el-button>
      <el-button @click="dialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>
</template>

<script lang="ts" setup>
import { FormRules } from 'element-plus'
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsCarNetworkCardRecharge' })

interface RechargeItem {
  id: number
  cardNo: string
  amount: string
  merchantName: string
  agentName: string
  rechargeType: string
  rechargeTime: string
}

interface RechargeFormData {
  id: number | undefined
  cardNo: string
  amountValue: number | undefined
  merchantName: string
  agentName: string
  rechargeType: string
  rechargeTime: string
}

const message = useMessage()

const merchantOptions = ['双湖站东区商户', '双湖站西区商户', '双湖站北区商户']
const agentOptions = ['宁夏北斗代理商', '银川智行代理商', '西北畅行代理商']

const queryParams = reactive({
  cardNo: '',
  agentName: '',
  dateRange: [] as string[]
})

const sourceList = ref<RechargeItem[]>([
  {
    id: 1,
    cardNo: 'CARD2026050001',
    amount: '100.00元',
    merchantName: '双湖站东区商户',
    agentName: '宁夏北斗代理商',
    rechargeType: '手动充值',
    rechargeTime: '2026-05-06 10:20:00'
  },
  {
    id: 2,
    cardNo: 'CARD2026050002',
    amount: '200.00元',
    merchantName: '双湖站西区商户',
    agentName: '银川智行代理商',
    rechargeType: '自动充值',
    rechargeTime: '2026-05-06 12:00:00'
  },
  {
    id: 3,
    cardNo: 'CARD2026050003',
    amount: '50.00元',
    merchantName: '双湖站北区商户',
    agentName: '',
    rechargeType: '活动赠送',
    rechargeTime: '2026-05-06 14:30:00'
  }
])

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const formData = reactive<RechargeFormData>({
  id: undefined,
  cardNo: '',
  amountValue: undefined,
  merchantName: '',
  agentName: '',
  rechargeType: '',
  rechargeTime: ''
})

const formRules = reactive<FormRules>({
  cardNo: [{ required: true, message: '卡号不能为空', trigger: 'blur' }],
  amountValue: [{ required: true, message: '金额不能为空', trigger: 'blur' }],
  rechargeType: [{ required: true, message: '充值类型不能为空', trigger: 'change' }],
  merchantName: [{ required: true, message: '所属商户不能为空', trigger: 'change' }]
})

const getTimeValue = (value: string) => new Date(value.replace(/-/g, '/')).getTime()

const filteredList = computed(() => {
  const [start, end] = queryParams.dateRange
  const startTime = start ? getTimeValue(start) : NaN
  const endTime = end ? getTimeValue(end) : NaN
  const cardNo = queryParams.cardNo.trim()

  return sourceList.value.filter((item) => {
    if (cardNo && !item.cardNo.includes(cardNo)) return false
    if (queryParams.agentName && item.agentName !== queryParams.agentName) return false
    if (!Number.isNaN(startTime) && !Number.isNaN(endTime)) {
      const currentTime = getTimeValue(item.rechargeTime)
      if (currentTime < startTime || currentTime > endTime) return false
    }
    return true
  })
})

const tableData = ref<RechargeItem[]>([])

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const getCurrentTime = () => {
  const now = new Date()
  const pad = (value: number) => String(value).padStart(2, '0')
  return `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`
}

const resetForm = () => {
  formData.id = undefined
  formData.cardNo = ''
  formData.amountValue = undefined
  formData.merchantName = ''
  formData.agentName = ''
  formData.rechargeType = ''
  formData.rechargeTime = getCurrentTime()
}

const handleQuery = () => {
  syncTableData()
}

const handleCreate = () => {
  dialogTitle.value = '新增充值'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const submitForm = async () => {
  await formRef.value?.validate()

  const payload: RechargeItem = {
    id: formData.id ?? Date.now(),
    cardNo: formData.cardNo,
    amount: `${(formData.amountValue ?? 0).toFixed(2)}元`,
    merchantName: formData.merchantName,
    agentName: formData.agentName,
    rechargeType: formData.rechargeType,
    rechargeTime: formData.rechargeTime
  }

  sourceList.value = [payload, ...sourceList.value]
  dialogVisible.value = false
  syncTableData()
  message.success('新增成功')
}

const handleExport = () => {
  if (!filteredList.value.length) {
    message.warning('暂无可导出的数据')
    return
  }

  const exportRows = filteredList.value.map((item) => ({
    编号: item.id,
    卡号: item.cardNo,
    充值金额: item.amount,
    所属商户: item.merchantName,
    所属代理商: item.agentName,
    充值类型: item.rechargeType,
    充值时间: item.rechargeTime
  }))

  const worksheet = XLSX.utils.json_to_sheet(exportRows)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, '网络卡充值记录')
  const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
  XLSX.writeFile(workbook, `网络卡充值记录_${timestamp}.xlsx`)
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

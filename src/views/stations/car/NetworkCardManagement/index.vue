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
      <el-form-item label="手机号" prop="phone">
        <el-input
          v-model="queryParams.phone"
          class="!w-220px"
          clearable
          placeholder="请输入手机号"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="持卡人姓名" prop="holderName">
        <el-input
          v-model="queryParams.holderName"
          class="!w-220px"
          clearable
          placeholder="请输入持卡人姓名"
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
      <el-form-item label="卡状态" prop="cardStatus">
        <el-select
          v-model="queryParams.cardStatus"
          class="!w-220px"
          clearable
          placeholder="所有卡状态"
        >
          <el-option label="启用" value="启用" />
          <el-option label="禁用" value="禁用" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" class="mr-5px" /> 搜索</el-button>
        <el-button type="primary" plain @click="handleCreate">
          <Icon icon="ep:plus" class="mr-5px" /> 新增
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table :data="tableData" style="width: 100%">
      <el-table-column label="编号" align="center" prop="id" min-width="80" />
      <el-table-column label="持卡人" align="center" prop="holderName" min-width="120" />
      <el-table-column label="手机号" align="center" prop="phone" min-width="140" />
      <el-table-column label="卡号" align="center" prop="cardNo" min-width="180" />
      <el-table-column label="月" align="center" prop="month" min-width="100" />
      <el-table-column
        label="一卡多充额度"
        align="center"
        prop="multiChargeLimit"
        min-width="140"
      />
      <el-table-column label="所属商户" align="center" prop="merchantName" min-width="150" />
      <el-table-column label="所属代理商" align="center" prop="agentName" min-width="150" />
      <el-table-column label="卡状态" align="center" prop="cardStatus" min-width="100">
        <template #default="scope">
          <el-tag :type="scope.row.cardStatus === '启用' ? 'success' : 'info'">
            {{ scope.row.cardStatus }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="支付类型" align="center" prop="payType" min-width="120" />
      <el-table-column label="创建时间" align="center" prop="createTime" min-width="180" />
      <el-table-column label="是否主卡" align="center" prop="isMainCard" min-width="100" />
      <el-table-column label="操作" align="center" min-width="160" fixed="right">
        <template #default="scope">
          <el-button link type="primary" @click="handleSetting(scope.row)">设置</el-button>
          <el-button link type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </ContentWrap>

  <el-dialog v-model="dialogVisible" :title="dialogTitle" width="760px" append-to-body>
    <el-form ref="formRef" :model="formData" :rules="formRules" label-width="110px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="卡号" prop="cardNo">
            <el-input v-model="formData.cardNo" maxlength="30" placeholder="请输入卡号" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="持卡人" prop="holderName">
            <el-input v-model="formData.holderName" placeholder="请输入持卡人" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="手机号" prop="phone">
            <el-input v-model="formData.phone" maxlength="11" placeholder="请输入手机号" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="余额">
            <el-input :model-value="formData.balance" readonly placeholder="仅显示余额" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="一卡多充额度" prop="multiChargeLimitValue">
            <el-input-number
              v-model="formData.multiChargeLimitValue"
              :min="0"
              :precision="2"
              :step="100"
              class="!w-full"
              placeholder="请输入一卡多充额度"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="卡状态" prop="cardStatus">
            <el-select v-model="formData.cardStatus" class="!w-full" placeholder="请选择卡状态">
              <el-option label="禁用" value="禁用" />
              <el-option label="启用" value="启用" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="支付类型" prop="payType">
            <el-select v-model="formData.payType" class="!w-full" placeholder="请选择支付类型">
              <el-option label="预付费" value="预付费" />
              <el-option label="后付费" value="后付费" />
              <el-option label="混合支付" value="混合支付" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="是否主卡" prop="isMainCard">
            <el-radio-group v-model="formData.isMainCard">
              <el-radio value="是">是</el-radio>
              <el-radio value="否">否</el-radio>
            </el-radio-group>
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

defineOptions({ name: 'StationsCarNetworkCardManagement' })

interface NetworkCardItem {
  id: number
  holderName: string
  phone: string
  cardNo: string
  month: string
  balance: string
  multiChargeLimit: string
  merchantName: string
  agentName: string
  cardStatus: string
  payType: string
  createTime: string
  isMainCard: string
}

interface NetworkCardFormData {
  id: number | undefined
  holderName: string
  phone: string
  cardNo: string
  month: string
  balance: string
  multiChargeLimitValue: number | undefined
  merchantName: string
  agentName: string
  cardStatus: string
  payType: string
  createTime: string
  isMainCard: string
}

const message = useMessage()

const merchantOptions = ['双湖站东区商户', '双湖站西区商户', '双湖站北区商户']
const agentOptions = ['宁夏北斗代理商', '银川智行代理商', '西北畅行代理商']

const queryParams = reactive({
  cardNo: '',
  phone: '',
  holderName: '',
  agentName: '',
  cardStatus: ''
})

const sourceList = ref<NetworkCardItem[]>([
  {
    id: 1,
    holderName: '张伟',
    phone: '13800000001',
    cardNo: 'CARD2026050001',
    month: '2026-05',
    balance: '120.00元',
    multiChargeLimit: '3000.00元',
    merchantName: '双湖站东区商户',
    agentName: '宁夏北斗代理商',
    cardStatus: '启用',
    payType: '预付费',
    createTime: '2026-05-06 09:30:00',
    isMainCard: '是'
  },
  {
    id: 2,
    holderName: '李敏',
    phone: '13800000002',
    cardNo: 'CARD2026050002',
    month: '2026-05',
    balance: '88.50元',
    multiChargeLimit: '2000.00元',
    merchantName: '双湖站西区商户',
    agentName: '银川智行代理商',
    cardStatus: '禁用',
    payType: '后付费',
    createTime: '2026-05-06 10:10:00',
    isMainCard: '否'
  },
  {
    id: 3,
    holderName: '王强',
    phone: '13800000003',
    cardNo: 'CARD2026050003',
    month: '2026-05',
    balance: '65.00元',
    multiChargeLimit: '1500.00元',
    merchantName: '双湖站北区商户',
    agentName: '',
    cardStatus: '启用',
    payType: '混合支付',
    createTime: '2026-05-06 11:00:00',
    isMainCard: '否'
  }
])

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const formData = reactive<NetworkCardFormData>({
  id: undefined,
  holderName: '',
  phone: '',
  cardNo: '',
  month: '',
  balance: '0.00元',
  multiChargeLimitValue: undefined,
  merchantName: '',
  agentName: '',
  cardStatus: '启用',
  payType: '',
  createTime: '',
  isMainCard: '否'
})

const formRules = reactive<FormRules>({
  cardNo: [
    { required: true, message: '卡号不能为空', trigger: 'blur' },
    { max: 30, message: '卡号最多 30 个字符', trigger: 'blur' }
  ],
  holderName: [{ required: true, message: '持卡人不能为空', trigger: 'blur' }],
  phone: [
    { required: true, message: '手机号不能为空', trigger: 'blur' },
    { pattern: /^1\d{10}$/, message: '请输入正确的11位手机号', trigger: 'blur' }
  ],
  multiChargeLimitValue: [{ required: true, message: '一卡多充额度不能为空', trigger: 'blur' }],
  cardStatus: [{ required: true, message: '卡状态不能为空', trigger: 'change' }],
  payType: [{ required: true, message: '支付类型不能为空', trigger: 'change' }],
  isMainCard: [{ required: true, message: '是否主卡不能为空', trigger: 'change' }],
  merchantName: [{ required: true, message: '所属商户不能为空', trigger: 'change' }]
})

const filteredList = computed(() => {
  const cardNo = queryParams.cardNo.trim()
  const phone = queryParams.phone.trim()
  const holderName = queryParams.holderName.trim()

  return sourceList.value.filter((item) => {
    if (cardNo && !item.cardNo.includes(cardNo)) return false
    if (phone && !item.phone.includes(phone)) return false
    if (holderName && !item.holderName.includes(holderName)) return false
    if (queryParams.agentName && item.agentName !== queryParams.agentName) return false
    if (queryParams.cardStatus && item.cardStatus !== queryParams.cardStatus) return false
    return true
  })
})

const tableData = ref<NetworkCardItem[]>([])

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const getCurrentTime = () => {
  const now = new Date()
  const pad = (value: number) => String(value).padStart(2, '0')
  return `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`
}

const getCurrentMonth = () => {
  const now = new Date()
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`
}

const resetForm = () => {
  formData.id = undefined
  formData.holderName = ''
  formData.phone = ''
  formData.cardNo = ''
  formData.month = getCurrentMonth()
  formData.balance = '0.00元'
  formData.multiChargeLimitValue = undefined
  formData.merchantName = ''
  formData.agentName = ''
  formData.cardStatus = '启用'
  formData.payType = ''
  formData.createTime = getCurrentTime()
  formData.isMainCard = '否'
}

const parseMoneyValue = (value: string) => {
  if (!value || !value.endsWith('元')) return undefined
  const parsed = Number(value.slice(0, -1))
  return Number.isNaN(parsed) ? undefined : parsed
}

const handleQuery = () => {
  syncTableData()
}

const handleCreate = () => {
  dialogTitle.value = '新增网络卡'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSetting = (row: NetworkCardItem) => {
  dialogTitle.value = '编辑网络卡'
  resetForm()
  formData.id = row.id
  formData.holderName = row.holderName
  formData.phone = row.phone
  formData.cardNo = row.cardNo
  formData.month = row.month
  formData.balance = row.balance
  formData.multiChargeLimitValue = parseMoneyValue(row.multiChargeLimit)
  formData.merchantName = row.merchantName
  formData.agentName = row.agentName
  formData.cardStatus = row.cardStatus
  formData.payType = row.payType
  formData.createTime = row.createTime
  formData.isMainCard = row.isMainCard
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const submitForm = async () => {
  await formRef.value?.validate()

  const payload: NetworkCardItem = {
    id: formData.id ?? Date.now(),
    holderName: formData.holderName,
    phone: formData.phone,
    cardNo: formData.cardNo,
    month: formData.month,
    balance: formData.balance,
    multiChargeLimit: `${(formData.multiChargeLimitValue ?? 0).toFixed(2)}元`,
    merchantName: formData.merchantName,
    agentName: formData.agentName,
    cardStatus: formData.cardStatus,
    payType: formData.payType,
    createTime: formData.createTime,
    isMainCard: formData.isMainCard
  }

  if (formData.id) {
    sourceList.value = sourceList.value.map((item) => (item.id === formData.id ? payload : item))
    message.success('设置成功')
  } else {
    sourceList.value = [payload, ...sourceList.value]
    message.success('新增成功')
  }

  dialogVisible.value = false
  syncTableData()
}

const handleDelete = async (id: number) => {
  try {
    await message.delConfirm('确认删除该网络卡信息？')
    sourceList.value = sourceList.value.filter((item) => item.id !== id)
    syncTableData()
    message.success('删除成功')
  } catch {}
}

watch(
  filteredList,
  () => {
    syncTableData()
  },
  { immediate: true }
)
</script>

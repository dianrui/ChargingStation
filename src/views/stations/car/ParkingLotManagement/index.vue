<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="110px"
    >
      <el-form-item label="道闸名称" prop="barrierName">
        <el-input
          v-model="queryParams.barrierName"
          class="!w-220px"
          clearable
          placeholder="请输入道闸名称"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="所属场站名称" prop="stationName">
        <el-select
          v-model="queryParams.stationName"
          class="!w-220px"
          clearable
          placeholder="请输入所属场站名称"
        >
          <el-option v-for="item in stationOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="优惠类型" prop="couponType">
        <el-select
          v-model="queryParams.couponType"
          class="!w-220px"
          clearable
          placeholder="全部优惠类型"
        >
          <el-option label="满减券" value="满减券" />
          <el-option label="折扣券" value="折扣券" />
          <el-option label="时长券" value="时长券" />
        </el-select>
      </el-form-item>
      <el-form-item label="启用状态" prop="status">
        <el-select
          v-model="queryParams.status"
          class="!w-220px"
          clearable
          placeholder="全部启用状态"
        >
          <el-option label="启用" value="启用" />
          <el-option label="停用" value="停用" />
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
      <el-table-column label="编号" align="center" prop="id" min-width="90" />
      <el-table-column label="场站名称" align="center" prop="stationName" min-width="150" />
      <el-table-column label="车场ID" align="center" prop="parkingLotId" min-width="120" />
      <el-table-column label="道闸名称" align="center" prop="barrierName" min-width="150" />
      <el-table-column label="优惠券类型" align="center" prop="couponType" min-width="120" />
      <el-table-column label="优惠原因" align="center" prop="couponReason" min-width="150" />
      <el-table-column label="优惠金额" align="center" prop="couponAmount" min-width="120" />
      <el-table-column label="优惠时长" align="center" prop="couponDuration" min-width="120" />
      <el-table-column label="商家名称" align="center" prop="merchantName" min-width="150" />
      <el-table-column label="优惠有效期" align="center" prop="validPeriod" min-width="180" />
      <el-table-column label="启用状态" align="center" prop="status" min-width="110">
        <template #default="scope">
          <el-tag :type="scope.row.status === '启用' ? 'success' : 'info'">{{
            scope.row.status
          }}</el-tag>
        </template>
      </el-table-column>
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
          <el-form-item label="车场ID" prop="parkingLotId">
            <el-input v-model="formData.parkingLotId" placeholder="请输入车场ID" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="道闸名称" prop="barrierName">
            <el-input v-model="formData.barrierName" placeholder="请输入道闸名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="车场密钥" prop="parkingSecret">
            <el-input v-model="formData.parkingSecret" placeholder="请输入车场密钥" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="优惠券类型" prop="couponType">
            <el-select
              v-model="formData.couponType"
              clearable
              class="!w-full"
              placeholder="请选择优惠券类型"
            >
              <el-option label="满减券" value="满减券" />
              <el-option label="折扣券" value="折扣券" />
              <el-option label="时长券" value="时长券" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="启用状态" prop="status">
            <el-select v-model="formData.status" class="!w-full" placeholder="请选择启用状态">
              <el-option label="启用" value="启用" />
              <el-option label="停用" value="停用" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="优惠原因" prop="couponReason">
            <el-input
              v-model="formData.couponReason"
              maxlength="50"
              show-word-limit
              placeholder="请输入优惠原因"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="优惠金额" prop="couponAmountValue">
            <el-input-number
              v-model="formData.couponAmountValue"
              :min="0"
              :precision="2"
              :step="1"
              class="!w-full"
              placeholder="请输入优惠金额"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="优惠时长" prop="couponDurationValue">
            <el-input-number
              v-model="formData.couponDurationValue"
              :min="0"
              :precision="0"
              :step="1"
              class="!w-full"
              placeholder="请输入优惠时长"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="商家名称" prop="merchantName">
            <el-input v-model="formData.merchantName" placeholder="请输入商家名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="优惠券有效期" prop="validDays">
            <el-input-number
              v-model="formData.validDays"
              :min="1"
              :precision="0"
              :step="1"
              class="!w-full"
              placeholder="请输入优惠券有效期"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属场站" prop="stationName">
            <el-select v-model="formData.stationName" class="!w-full" placeholder="请选择所属场站">
              <el-option v-for="item in stationOptions" :key="item" :label="item" :value="item" />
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

defineOptions({ name: 'StationsCarParkingLotManagement' })

interface ParkingLotItem {
  id: number
  stationName: string
  parkingLotId: string
  barrierName: string
  parkingSecret: string
  couponType: string
  couponReason: string
  couponAmount: string
  couponDuration: string
  merchantName: string
  validPeriod: string
  validDays: number
  status: string
}

interface ParkingLotFormData {
  id: number | undefined
  stationName: string
  parkingLotId: string
  barrierName: string
  parkingSecret: string
  couponType: string
  couponReason: string
  couponAmountValue: number | undefined
  couponDurationValue: number | undefined
  merchantName: string
  validDays: number | undefined
  status: string
}

const message = useMessage()

const queryParams = reactive({
  barrierName: '',
  stationName: '',
  couponType: '',
  status: ''
})

const sourceList = ref<ParkingLotItem[]>([
  {
    id: 1,
    stationName: '双湖站东区',
    parkingLotId: 'PARK001',
    barrierName: '东门一号道闸',
    parkingSecret: 'SECRET-001',
    couponType: '满减券',
    couponReason: '商户满额减免',
    couponAmount: '10元',
    couponDuration: '1小时',
    merchantName: '双湖便利店',
    validPeriod: '30天',
    validDays: 30,
    status: '启用'
  },
  {
    id: 2,
    stationName: '双湖站西区',
    parkingLotId: 'PARK002',
    barrierName: '西门二号道闸',
    parkingSecret: 'SECRET-002',
    couponType: '折扣券',
    couponReason: '会员停车折扣',
    couponAmount: '8折',
    couponDuration: '2小时',
    merchantName: '湖畔餐厅',
    validPeriod: '45天',
    validDays: 45,
    status: '启用'
  },
  {
    id: 3,
    stationName: '双湖站北区',
    parkingLotId: 'PARK003',
    barrierName: '北门访客道闸',
    parkingSecret: 'SECRET-003',
    couponType: '时长券',
    couponReason: '访客限时免费',
    couponAmount: '0元',
    couponDuration: '4小时',
    merchantName: '双湖服务中心',
    validPeriod: '60天',
    validDays: 60,
    status: '停用'
  }
])

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const formData = reactive<ParkingLotFormData>({
  id: undefined,
  stationName: '',
  parkingLotId: '',
  barrierName: '',
  parkingSecret: '',
  couponType: '',
  couponReason: '',
  couponAmountValue: undefined,
  couponDurationValue: undefined,
  merchantName: '',
  validDays: undefined,
  status: '启用'
})

const formRules = reactive<FormRules>({
  parkingLotId: [{ required: true, message: '车场ID不能为空', trigger: 'blur' }],
  barrierName: [{ required: true, message: '道闸名称不能为空', trigger: 'blur' }],
  parkingSecret: [{ required: true, message: '车场密钥不能为空', trigger: 'blur' }],
  status: [{ required: true, message: '启用状态不能为空', trigger: 'change' }],
  validDays: [{ required: true, message: '优惠券有效期不能为空', trigger: 'blur' }],
  stationName: [{ required: true, message: '所属场站不能为空', trigger: 'change' }]
})

const stationOptions = computed(() => {
  return [...new Set(sourceList.value.map((item) => item.stationName))]
})

const filteredList = computed(() => {
  const barrierName = queryParams.barrierName.trim()

  return sourceList.value.filter((item) => {
    if (barrierName && !item.barrierName.includes(barrierName)) return false
    if (queryParams.stationName && item.stationName !== queryParams.stationName) return false
    if (queryParams.couponType && item.couponType !== queryParams.couponType) return false
    if (queryParams.status && item.status !== queryParams.status) return false
    return true
  })
})

const tableData = ref<ParkingLotItem[]>([])

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const handleQuery = () => {
  syncTableData()
}

const resetForm = () => {
  formData.id = undefined
  formData.stationName = ''
  formData.parkingLotId = ''
  formData.barrierName = ''
  formData.parkingSecret = ''
  formData.couponType = ''
  formData.couponReason = ''
  formData.couponAmountValue = undefined
  formData.couponDurationValue = undefined
  formData.merchantName = ''
  formData.validDays = undefined
  formData.status = '启用'
}

const parseNumberValue = (value: string, unit: string) => {
  if (!value || !value.endsWith(unit)) return undefined
  const parsed = Number(value.slice(0, -unit.length))
  return Number.isNaN(parsed) ? undefined : parsed
}

const handleCreate = () => {
  dialogTitle.value = '新增车场'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSetting = (row: ParkingLotItem) => {
  dialogTitle.value = '编辑车场'
  resetForm()
  formData.id = row.id
  formData.stationName = row.stationName
  formData.parkingLotId = row.parkingLotId
  formData.barrierName = row.barrierName
  formData.parkingSecret = row.parkingSecret
  formData.couponType = row.couponType
  formData.couponReason = row.couponReason
  formData.couponAmountValue = row.couponAmount.endsWith('元')
    ? parseNumberValue(row.couponAmount, '元')
    : undefined
  formData.couponDurationValue = parseNumberValue(row.couponDuration, '小时')
  formData.merchantName = row.merchantName
  formData.validDays = row.validDays
  formData.status = row.status
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const submitForm = async () => {
  await formRef.value?.validate()

  const payload: ParkingLotItem = {
    id: formData.id ?? Date.now(),
    stationName: formData.stationName,
    parkingLotId: formData.parkingLotId,
    barrierName: formData.barrierName,
    parkingSecret: formData.parkingSecret,
    couponType: formData.couponType,
    couponReason: formData.couponReason,
    couponAmount: formData.couponAmountValue === undefined ? '' : `${formData.couponAmountValue}元`,
    couponDuration:
      formData.couponDurationValue === undefined ? '' : `${formData.couponDurationValue}小时`,
    merchantName: formData.merchantName,
    validPeriod: `${formData.validDays}天`,
    validDays: formData.validDays as number,
    status: formData.status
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
    await message.delConfirm('确认删除该车场信息？')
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

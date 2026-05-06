<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="88px"
    >
      <el-form-item label="车队名称" prop="fleetName">
        <el-input
          v-model="queryParams.fleetName"
          class="!w-260px"
          clearable
          placeholder="请输入车队名称"
          @keyup.enter="handleQuery"
        />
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
      <el-table-column label="编号" align="center" prop="id" min-width="100" />
      <el-table-column label="车队名称" align="center" prop="fleetName" min-width="160" />
      <el-table-column label="负责人" align="center" prop="leader" min-width="120" />
      <el-table-column label="所属双湖" align="center" prop="merchantName" min-width="140" />
      <el-table-column label="所属代理商" align="center" prop="agentName" min-width="160" />
      <el-table-column label="联系电话" align="center" prop="phone" min-width="140" />
      <el-table-column label="操作" align="center" min-width="160" fixed="right">
        <template #default="scope">
          <el-button link type="primary" @click="handleSetting(scope.row)">设置</el-button>
          <el-button link type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </ContentWrap>

  <el-dialog v-model="dialogVisible" :title="dialogTitle" width="640px" append-to-body>
    <el-form ref="formRef" :model="formData" :rules="formRules" label-width="100px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="车队名称" prop="fleetName">
            <el-input v-model="formData.fleetName" maxlength="20" placeholder="请输入车队名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="负责人" prop="leader">
            <el-input v-model="formData.leader" placeholder="请输入负责人" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="联系电话" prop="phone">
            <el-input v-model="formData.phone" maxlength="11" placeholder="请输入联系电话" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属商户" prop="merchantName">
            <el-select v-model="formData.merchantName" class="!w-full" placeholder="请选择所属商户">
              <el-option
                v-for="item in merchantOptions"
                :key="item.value"
                :label="item.label"
                :value="item.value"
              />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属代理商" prop="agentName">
            <el-select
              v-model="formData.agentName"
              class="!w-full"
              clearable
              placeholder="请选择所属代理商"
            >
              <el-option
                v-for="item in agentOptions"
                :key="item.value"
                :label="item.label"
                :value="item.value"
              />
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

defineOptions({ name: 'StationsCarFleetManagement' })

const message = useMessage()

interface FleetItem {
  id: number
  fleetName: string
  leader: string
  merchantName: string
  agentName: string
  phone: string
}

interface FleetFormData {
  id: number | undefined
  fleetName: string
  leader: string
  phone: string
  merchantName: string
  agentName: string
}

const merchantOptions = [
  { label: '双湖站东区', value: '双湖站东区' },
  { label: '双湖站西区', value: '双湖站西区' },
  { label: '双湖站北区', value: '双湖站北区' }
]

const agentOptions = [
  { label: '宁夏北斗代理商', value: '宁夏北斗代理商' },
  { label: '银川智行代理商', value: '银川智行代理商' },
  { label: '西北畅行代理商', value: '西北畅行代理商' }
]

const queryFormRef = ref()
const queryParams = reactive({
  fleetName: ''
})

const sourceList = ref<FleetItem[]>([
  {
    id: 1,
    fleetName: '双湖运营一队',
    leader: '张伟',
    merchantName: '双湖站东区',
    agentName: '宁夏北斗代理商',
    phone: '13800000001'
  },
  {
    id: 2,
    fleetName: '双湖运营二队',
    leader: '李敏',
    merchantName: '双湖站西区',
    agentName: '银川智行代理商',
    phone: '13800000002'
  },
  {
    id: 3,
    fleetName: '城北通勤车队',
    leader: '王强',
    merchantName: '双湖站北区',
    agentName: '西北畅行代理商',
    phone: '13800000003'
  }
])

const tableData = ref<FleetItem[]>([])
const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const formData = reactive<FleetFormData>({
  id: undefined,
  fleetName: '',
  leader: '',
  phone: '',
  merchantName: '',
  agentName: ''
})

const chineseFleetNamePattern = /^[\u4e00-\u9fa5]{1,20}$/
const phonePattern = /^1\d{10}$/

const formRules = reactive<FormRules>({
  fleetName: [
    { required: true, message: '车队名称不能为空', trigger: 'blur' },
    {
      pattern: chineseFleetNamePattern,
      message: '车队名称需为1到20个汉字',
      trigger: 'blur'
    }
  ],
  leader: [{ required: true, message: '负责人不能为空', trigger: 'blur' }],
  phone: [
    { required: true, message: '联系电话不能为空', trigger: 'blur' },
    { pattern: phonePattern, message: '请输入正确的11位联系电话', trigger: 'blur' }
  ],
  merchantName: [{ required: true, message: '所属商户不能为空', trigger: 'change' }]
})

const getList = () => {
  const keyword = queryParams.fleetName.trim()
  tableData.value = keyword
    ? sourceList.value.filter((item) => item.fleetName.includes(keyword))
    : [...sourceList.value]
}

const handleQuery = () => {
  getList()
}

const resetForm = () => {
  formData.id = undefined
  formData.fleetName = ''
  formData.leader = ''
  formData.phone = ''
  formData.merchantName = ''
  formData.agentName = ''
}

const handleCreate = () => {
  dialogTitle.value = '新增车队'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSetting = (row: FleetItem) => {
  dialogTitle.value = '设置车队'
  resetForm()
  formData.id = row.id
  formData.fleetName = row.fleetName
  formData.leader = row.leader
  formData.phone = row.phone
  formData.merchantName = row.merchantName
  formData.agentName = row.agentName
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const submitForm = async () => {
  await formRef.value?.validate()

  const payload: FleetItem = {
    id: formData.id ?? Date.now(),
    fleetName: formData.fleetName,
    leader: formData.leader,
    phone: formData.phone,
    merchantName: formData.merchantName,
    agentName: formData.agentName
  }

  if (formData.id) {
    sourceList.value = sourceList.value.map((item) => (item.id === formData.id ? payload : item))
    message.success('设置成功')
  } else {
    sourceList.value = [payload, ...sourceList.value]
    message.success('新增成功')
  }

  dialogVisible.value = false
  getList()
}

const handleDelete = async (id: number) => {
  try {
    await message.delConfirm('确认删除该车队信息？')
    sourceList.value = sourceList.value.filter((item) => item.id !== id)
    getList()
    message.success('删除成功')
  } catch {}
}

onMounted(() => {
  getList()
})
</script>

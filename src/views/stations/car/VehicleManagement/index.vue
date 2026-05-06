<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="96px"
    >
      <el-form-item label="自编码" prop="customCode">
        <el-input
          v-model="queryParams.customCode"
          class="!w-220px"
          clearable
          placeholder="请输入自编码"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="车辆识别码" prop="vinCode">
        <el-input
          v-model="queryParams.vinCode"
          class="!w-220px"
          clearable
          placeholder="请输入车辆识别码"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="车牌号" prop="plateNumber">
        <el-input
          v-model="queryParams.plateNumber"
          class="!w-220px"
          clearable
          placeholder="请输入车牌号"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="网络卡卡号" prop="networkCardNo">
        <el-input
          v-model="queryParams.networkCardNo"
          class="!w-220px"
          clearable
          placeholder="请输入网络卡卡号"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="所属车队" prop="teamName">
        <el-select
          v-model="queryParams.teamName"
          class="!w-220px"
          clearable
          placeholder="暂不选定车队"
        >
          <el-option v-for="item in teamOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" class="mr-5px" /> 搜索</el-button>
        <el-button type="primary" plain @click="handleCreate">
          <Icon icon="ep:plus" class="mr-5px" /> 新增
        </el-button>
      </el-form-item>
      <el-form-item>
        <input
          ref="fileInputRef"
          type="file"
          accept=".xlsx"
          class="hidden"
          @change="handleFileChange"
        />
        <el-button plain @click="handleSelectFile">选取文件</el-button>
      </el-form-item>
      <el-form-item label="文件名">
        <el-input
          :model-value="selectedFileName"
          class="!w-240px"
          readonly
          placeholder="所选取文件的文件名"
        />
      </el-form-item>
      <el-form-item>
        <el-button type="success" plain :disabled="!selectedFile" @click="handleImport">
          导入
        </el-button>
        <el-button type="warning" plain @click="handleExport">导出</el-button>
        <el-button type="info" plain @click="handleDownloadTemplate">下载模板</el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table :data="tableData" style="width: 100%">
      <el-table-column label="自编码" align="center" prop="customCode" min-width="120" />
      <el-table-column label="车辆识别码" align="center" prop="vinCode" min-width="180" />
      <el-table-column label="车牌号" align="center" prop="plateNumber" min-width="140" />
      <el-table-column label="所属卡号" align="center" prop="networkCardNo" min-width="160" />
      <el-table-column label="所属车队" align="center" prop="teamName" min-width="160" />
      <el-table-column label="操作" align="center" min-width="160" fixed="right">
        <template #default="scope">
          <el-button link type="primary" @click="handleSetting(scope.row)">设置</el-button>
          <el-button link type="danger" @click="handleDelete(scope.row.customCode)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </ContentWrap>
</template>

<script lang="ts" setup>
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsCarVehicleManagement' })

interface VehicleItem {
  customCode: string
  vinCode: string
  plateNumber: string
  networkCardNo: string
  teamName: string
}

type ImportRow = Record<string, string | number | undefined>

const message = useMessage()

const fileInputRef = ref<HTMLInputElement>()
const selectedFile = ref<File | null>(null)
const selectedFileName = ref('')

const queryParams = reactive({
  customCode: '',
  vinCode: '',
  plateNumber: '',
  networkCardNo: '',
  teamName: ''
})

const sourceList = ref<VehicleItem[]>([
  {
    customCode: 'VH001',
    vinCode: 'LHGCM82633A000001',
    plateNumber: '宁A12345',
    networkCardNo: 'NC20260001',
    teamName: '双湖运营一队'
  },
  {
    customCode: 'VH002',
    vinCode: 'LHGCM82633A000002',
    plateNumber: '宁A23456',
    networkCardNo: 'NC20260002',
    teamName: '双湖运营二队'
  },
  {
    customCode: 'VH003',
    vinCode: 'LHGCM82633A000003',
    plateNumber: '宁A34567',
    networkCardNo: 'NC20260003',
    teamName: '城北通勤车队'
  }
])

const filteredList = computed(() => {
  const customCode = queryParams.customCode.trim()
  const vinCode = queryParams.vinCode.trim()
  const plateNumber = queryParams.plateNumber.trim()
  const networkCardNo = queryParams.networkCardNo.trim()

  return sourceList.value.filter((item) => {
    if (customCode && !item.customCode.includes(customCode)) return false
    if (vinCode && !item.vinCode.includes(vinCode)) return false
    if (plateNumber && !item.plateNumber.includes(plateNumber)) return false
    if (networkCardNo && !item.networkCardNo.includes(networkCardNo)) return false
    if (queryParams.teamName && item.teamName !== queryParams.teamName) return false
    return true
  })
})

const tableData = ref<VehicleItem[]>([])

const teamOptions = computed(() => {
  return [...new Set(sourceList.value.map((item) => item.teamName).filter(Boolean))]
})

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const handleQuery = () => {
  syncTableData()
}

const handleCreate = () => {
  message.info('新增功能待接入')
}

const handleSetting = (row: VehicleItem) => {
  message.info(`设置车辆：${row.plateNumber || row.customCode}`)
}

const handleDelete = async (customCode: string) => {
  try {
    await message.delConfirm('确认删除该车辆信息？')
    sourceList.value = sourceList.value.filter((item) => item.customCode !== customCode)
    syncTableData()
    message.success('删除成功')
  } catch {}
}

const handleSelectFile = () => {
  fileInputRef.value?.click()
}

const resetSelectedFile = () => {
  selectedFile.value = null
  selectedFileName.value = ''
  if (fileInputRef.value) {
    fileInputRef.value.value = ''
  }
}

const handleFileChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]

  if (!file) {
    resetSelectedFile()
    return
  }

  if (!file.name.toLowerCase().endsWith('.xlsx')) {
    message.warning('仅支持选择 xlsx 文件')
    resetSelectedFile()
    return
  }

  selectedFile.value = file
  selectedFileName.value = file.name
}

const normalizeImportedRow = (row: ImportRow): VehicleItem | null => {
  const customCode = String(row['自编码'] ?? '').trim()
  const vinCode = String(row['车辆识别码'] ?? row['车辆识别号'] ?? '').trim()
  const plateNumber = String(row['车牌号'] ?? '').trim()
  const networkCardNo = String(row['所属卡号'] ?? row['网络卡卡号'] ?? '').trim()
  const teamName = String(row['所属车队'] ?? '').trim()

  if (!customCode && !vinCode && !plateNumber && !networkCardNo && !teamName) {
    return null
  }

  return {
    customCode,
    vinCode,
    plateNumber,
    networkCardNo,
    teamName
  }
}

const readFileAsArrayBuffer = (file: File) => {
  return new Promise<ArrayBuffer>((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => resolve(reader.result as ArrayBuffer)
    reader.onerror = () => reject(reader.error)
    reader.readAsArrayBuffer(file)
  })
}

const handleImport = async () => {
  if (!selectedFile.value) {
    message.warning('请先选择 xlsx 文件')
    return
  }

  try {
    const arrayBuffer = await readFileAsArrayBuffer(selectedFile.value)
    const workbook = XLSX.read(arrayBuffer, { type: 'array' })
    const sheetName = workbook.SheetNames[0]

    if (!sheetName) {
      message.warning('导入文件中未找到工作表')
      return
    }

    const worksheet = workbook.Sheets[sheetName]
    const rows = XLSX.utils.sheet_to_json<ImportRow>(worksheet, { defval: '' })
    const importedList = rows.map(normalizeImportedRow).filter(Boolean) as VehicleItem[]

    if (!importedList.length) {
      message.warning('未解析到有效车辆数据')
      return
    }

    const mergedMap = new Map(sourceList.value.map((item) => [item.customCode, item]))
    importedList.forEach((item) => {
      mergedMap.set(item.customCode, item)
    })

    sourceList.value = Array.from(mergedMap.values())
    syncTableData()
    message.success(`成功导入 ${importedList.length} 条车辆数据`)
    resetSelectedFile()
  } catch {
    message.error('导入失败，请检查文件内容是否正确')
  }
}

const handleExport = () => {
  if (!filteredList.value.length) {
    message.warning('暂无可导出的数据')
    return
  }

  const exportRows = filteredList.value.map((item) => ({
    自编码: item.customCode,
    车辆识别码: item.vinCode,
    车牌号: item.plateNumber,
    所属卡号: item.networkCardNo,
    所属车队: item.teamName
  }))

  const worksheet = XLSX.utils.json_to_sheet(exportRows)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, '车辆信息')
  const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
  XLSX.writeFile(workbook, `车辆信息_${timestamp}.xlsx`)
  message.success(`已导出 ${exportRows.length} 条数据`)
}

const handleDownloadTemplate = () => {
  const worksheet = XLSX.utils.aoa_to_sheet([
    ['自编码', '车辆识别码', '车牌号', '所属卡号', '所属车队'],
    ['', '', '', '', '']
  ])
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, '车辆导入模板')
  XLSX.writeFile(workbook, '车辆导入模板.xlsx')
  message.success('模板下载成功')
}

watch(
  filteredList,
  () => {
    syncTableData()
  },
  { immediate: true }
)
</script>

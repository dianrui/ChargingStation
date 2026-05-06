<template>
  <ContentWrap>
    <el-form
      ref="queryFormRef"
      :inline="true"
      :model="queryParams"
      class="-mb-15px"
      label-width="110px"
    >
      <el-form-item label="模板名称" prop="templateName">
        <el-input
          v-model="queryParams.templateName"
          class="!w-240px"
          clearable
          placeholder="请输入店家模板名称"
        />
      </el-form-item>

      <el-form-item label="所属站点" prop="stationName">
        <el-select
          v-model="queryParams.stationName"
          class="!w-240px"
          clearable
          placeholder="所有站点"
        >
          <el-option label="所有站点" value="" />
          <el-option label="南山站" value="南山站" />
          <el-option label="福田站" value="福田站" />
          <el-option label="宝安站" value="宝安站" />
        </el-select>
      </el-form-item>

      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" />搜索</el-button>
        <el-button type="primary" plain @click="handleCreate">
          <Icon icon="ep:plus" />新增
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
        :style="{ width: '100%', minWidth: '2200px' }"
      >
        <el-table-column align="center" label="编号" prop="id" min-width="90" />
        <el-table-column align="center" label="电价模板名称" prop="templateName" min-width="180" />
        <el-table-column align="center" label="所属商户" prop="merchantName" min-width="140" />
        <el-table-column align="center" label="所属代理商" prop="agentName" min-width="140" />
        <el-table-column align="center" label="所属场站" prop="stationName" min-width="140" />
        <el-table-column
          align="left"
          label="电价"
          prop="tariffDetail"
          min-width="560"
          show-overflow-tooltip
        />
        <el-table-column align="center" label="计费规则" prop="billingRule" min-width="140" />
        <el-table-column align="center" label="创建时间" prop="createTime" min-width="170" />
        <el-table-column align="center" label="修改时间" prop="updateTime" min-width="170" />
        <el-table-column fixed="right" align="center" label="操作" width="260">
          <template #default="scope">
            <div class="flex items-center justify-center gap-8px">
              <el-button size="small" type="success" @click="handleSetPrice(scope.row)">
                设置电价
              </el-button>
              <el-button size="small" type="warning" @click="handleSetPeriod(scope.row)">
                设置时段
              </el-button>
              <el-button size="small" type="danger" @click="handleDelete(scope.row)"
                >删除</el-button
              >
            </div>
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

  <el-dialog v-model="priceDialogVisible" title="电价模板设置" width="920px" append-to-body>
    <el-form
      ref="priceFormRef"
      :model="priceForm"
      :rules="priceFormRules"
      label-width="120px"
      class="pr-10px"
    >
      <el-row :gutter="16">
        <el-col :span="12">
          <el-form-item label="模板名称" prop="templateName">
            <el-input v-model="priceForm.templateName" placeholder="请输入模板名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属商户" prop="merchantName">
            <el-select v-model="priceForm.merchantName" placeholder="请选择所属商户" class="w-full">
              <el-option v-for="item in merchantOptions" :key="item" :label="item" :value="item" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="所属场站" prop="stationName">
            <el-select v-model="priceForm.stationName" placeholder="请选择所属场站" class="w-full">
              <el-option v-for="item in stationOptions" :key="item" :label="item" :value="item" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="计费类型" prop="billingType">
            <el-select v-model="priceForm.billingType" placeholder="请选择计费类型" class="w-full">
              <el-option label="按度计费" value="按度计费" />
              <el-option label="服务费分段" value="服务费分段" />
            </el-select>
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="尖电价" prop="tipPrice">
            <el-input-number
              v-model="priceForm.tipPrice"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="尖服务费" prop="tipServiceFee">
            <el-input-number
              v-model="priceForm.tipServiceFee"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="峰电价" prop="peakPrice">
            <el-input-number
              v-model="priceForm.peakPrice"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="峰服务费" prop="peakServiceFee">
            <el-input-number
              v-model="priceForm.peakServiceFee"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="平电价" prop="flatPrice">
            <el-input-number
              v-model="priceForm.flatPrice"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="平服务费" prop="flatServiceFee">
            <el-input-number
              v-model="priceForm.flatServiceFee"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="谷电价" prop="valleyPrice">
            <el-input-number
              v-model="priceForm.valleyPrice"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="谷服务费" prop="valleyServiceFee">
            <el-input-number
              v-model="priceForm.valleyServiceFee"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="深谷电价" prop="deepValleyPrice">
            <el-input-number
              v-model="priceForm.deepValleyPrice"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="深谷服务费" prop="deepValleyServiceFee">
            <el-input-number
              v-model="priceForm.deepValleyServiceFee"
              :min="0"
              :precision="2"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>

        <el-col :span="12">
          <el-form-item label="电损率(整数)" prop="powerLossRate">
            <el-input-number
              v-model="priceForm.powerLossRate"
              :min="1"
              :precision="0"
              controls-position="right"
              class="w-full"
            />
          </el-form-item>
        </el-col>
      </el-row>

      <div class="mt-4px text-13px text-#E6A23C leading-22px">
        <div>注意：云快充设备不支持深谷电价，请谨慎设置!</div>
        <div>注意：设备和充电记录的最终电量 = 计量表真实充电量 * 电损率</div>
      </div>
    </el-form>

    <template #footer>
      <el-button @click="priceDialogVisible = false">取消</el-button>
      <el-button type="primary" @click="handleSubmitPriceForm">确定</el-button>
    </template>
  </el-dialog>

  <el-dialog v-model="periodDialogVisible" title="电价模板设置" width="960px" append-to-body>
    <el-form label-width="110px">
      <el-form-item label="模板名称">
        <el-input :model-value="periodTemplateName" disabled />
      </el-form-item>
      <el-form-item label="分时电价">
        <el-input :model-value="periodTariffDetail" disabled />
      </el-form-item>

      <div class="mb-12px flex items-center gap-8px">
        <el-time-select
          v-model="periodForm.startTime"
          class="!w-220px"
          start="00:00"
          end="24:00"
          step="00:30"
          placeholder="起始时间"
        />
        <el-time-select
          v-model="periodForm.endTime"
          class="!w-220px"
          start="00:00"
          end="24:00"
          step="00:30"
          :min-time="periodForm.startTime"
          placeholder="结束时间"
        />
        <el-select v-model="periodForm.periodType" class="!w-220px" placeholder="请选择">
          <el-option label="尖时段" value="尖时段" />
          <el-option label="峰时段" value="峰时段" />
          <el-option label="平时段" value="平时段" />
          <el-option label="谷时段" value="谷时段" />
          <el-option label="深谷时段" value="深谷时段" />
        </el-select>
        <el-button type="primary" @click="handleAddPeriod">新增</el-button>
      </div>

      <el-table :data="periodRows" border max-height="320">
        <el-table-column align="center" label="编号" prop="id" width="90" />
        <el-table-column align="center" label="开始时段" prop="startTime" width="160" />
        <el-table-column align="center" label="结束时段" prop="endTime" width="160" />
        <el-table-column align="center" label="电价" prop="periodType" />
        <el-table-column align="center" label="操作" width="100">
          <template #default="scope">
            <el-button link type="danger" @click="handleDeletePeriod(scope.$index)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-form>

    <template #footer>
      <el-button @click="periodDialogVisible = false">取消</el-button>
      <el-button type="primary" @click="handleSubmitPeriod">确定</el-button>
    </template>
  </el-dialog>
</template>

<script lang="ts" setup>
import type { FormInstance, FormRules } from 'element-plus'

defineOptions({ name: 'StationsOmTariffTemplate' })

interface TemplateRecord {
  id: number
  templateName: string
  merchantName: string
  agentName: string
  stationName: string
  tariffDetail: string
  billingRule: string
  createTime: string
  updateTime: string
}

interface PeriodItem {
  id: number
  startTime: string
  endTime: string
  periodType: string
}

const message = useMessage()

const loading = ref(false)
const queryFormRef = ref()
const priceFormRef = ref<FormInstance>()
const currentEditId = ref<number | null>(null)
const priceDialogVisible = ref(false)
const periodDialogVisible = ref(false)
const queryParams = reactive({
  pageNo: 1,
  pageSize: 10,
  templateName: '',
  stationName: ''
})

const merchantOptions = ['商户A', '商户B', '商户C']
const stationOptions = ['南山站', '福田站', '宝安站']

const createPriceForm = () => ({
  templateName: '',
  merchantName: '',
  stationName: '',
  billingType: '',
  tipPrice: undefined as number | undefined,
  tipServiceFee: undefined as number | undefined,
  peakPrice: undefined as number | undefined,
  peakServiceFee: undefined as number | undefined,
  flatPrice: undefined as number | undefined,
  flatServiceFee: undefined as number | undefined,
  valleyPrice: undefined as number | undefined,
  valleyServiceFee: undefined as number | undefined,
  deepValleyPrice: undefined as number | undefined,
  deepValleyServiceFee: undefined as number | undefined,
  powerLossRate: undefined as number | undefined
})

const priceForm = reactive(createPriceForm())
const periodTemplateName = ref('')
const periodTariffDetail = ref('')
const periodForm = reactive({
  startTime: '',
  endTime: '',
  periodType: ''
})
const periodRows = ref<PeriodItem[]>([])
const defaultPeriodRows: PeriodItem[] = [
  { id: 1, startTime: '00:00', endTime: '07:00', periodType: '谷时段' },
  { id: 2, startTime: '07:00', endTime: '08:00', periodType: '平时段' },
  { id: 3, startTime: '08:00', endTime: '11:00', periodType: '峰时段' },
  { id: 4, startTime: '11:00', endTime: '13:00', periodType: '谷时段' },
  { id: 5, startTime: '13:00', endTime: '17:00', periodType: '平时段' },
  { id: 6, startTime: '17:00', endTime: '23:00', periodType: '峰时段' },
  { id: 7, startTime: '23:00', endTime: '24:00', periodType: '平时段' }
]

const requiredRule = { required: true, message: '该项为必填项', trigger: ['blur', 'change'] }
const priceFormRules: FormRules = {
  templateName: [requiredRule],
  merchantName: [requiredRule],
  stationName: [requiredRule],
  billingType: [requiredRule],
  tipPrice: [requiredRule],
  tipServiceFee: [requiredRule],
  peakPrice: [requiredRule],
  peakServiceFee: [requiredRule],
  flatPrice: [requiredRule],
  flatServiceFee: [requiredRule],
  valleyPrice: [requiredRule],
  valleyServiceFee: [requiredRule],
  deepValleyPrice: [requiredRule],
  deepValleyServiceFee: [requiredRule],
  powerLossRate: [
    requiredRule,
    {
      validator: (_rule, value, callback) => {
        if (value === undefined || value === null || value === '') {
          callback(new Error('该项为必填项'))
          return
        }
        if (!Number.isInteger(value)) {
          callback(new Error('电损率必须为整数'))
          return
        }
        callback()
      },
      trigger: ['blur', 'change']
    }
  ]
}

const list = ref<TemplateRecord[]>([
  {
    id: 1,
    templateName: '园区标准模板',
    merchantName: '商户A',
    agentName: '代理商A',
    stationName: '南山站',
    tariffDetail:
      '【尖1.20/0.35元】;【峰1.00/0.32元】;【平0.82/0.30元】;【谷0.52/0.25元】;【深谷0.36/0.20元】 全天不分时段',
    billingRule: '按度计费',
    createTime: '2026-05-01 10:20:00',
    updateTime: '2026-05-03 09:12:00'
  },
  {
    id: 2,
    templateName: '夜间优惠模板',
    merchantName: '商户B',
    agentName: '代理商B',
    stationName: '福田站',
    tariffDetail:
      '【尖1.10/0.30元】;【峰0.95/0.28元】;【平0.78/0.26元】;【谷0.48/0.22元】;【深谷0.32/0.18元】 全天不分时段',
    billingRule: '按度计费',
    createTime: '2026-05-02 08:05:00',
    updateTime: '2026-05-03 11:00:00'
  }
])

const filteredList = computed(() => {
  return list.value.filter((item) => {
    if (queryParams.templateName && !item.templateName.includes(queryParams.templateName))
      return false
    if (queryParams.stationName && item.stationName !== queryParams.stationName) return false
    return true
  })
})

const total = computed(() => filteredList.value.length)

const pagedList = computed(() => {
  const start = (queryParams.pageNo - 1) * queryParams.pageSize
  return filteredList.value.slice(start, start + queryParams.pageSize)
})

const handlePageChange = () => {
  // 由 computed 自动分页
}

const handleQuery = () => {
  queryParams.pageNo = 1
}

const handleCreate = () => {
  message.info('新增功能待接入')
}

const handleSetPrice = (row: TemplateRecord) => {
  currentEditId.value = row.id
  Object.assign(priceForm, createPriceForm(), {
    templateName: row.templateName,
    merchantName: row.merchantName,
    stationName: row.stationName,
    billingType: row.billingRule
  })
  priceDialogVisible.value = true
  nextTick(() => priceFormRef.value?.clearValidate())
}

const handleSetPeriod = (row: TemplateRecord) => {
  currentEditId.value = row.id
  periodTemplateName.value = row.templateName
  periodTariffDetail.value = row.tariffDetail
  periodRows.value = defaultPeriodRows.map((item) => ({ ...item }))
  Object.assign(periodForm, { startTime: '', endTime: '', periodType: '' })
  periodDialogVisible.value = true
}

const handleDelete = async (row: TemplateRecord) => {
  try {
    await ElMessageBox.confirm(`确认删除模板「${row.templateName}」吗？`, '二次确认', {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      type: 'warning'
    })
    list.value = list.value.filter((item) => item.id !== row.id)
    message.success('删除成功')
  } catch {
    // 用户取消
  }
}

const buildTariffDetail = () => {
  return `【尖${priceForm.tipPrice}/${priceForm.tipServiceFee}元】;【峰${priceForm.peakPrice}/${priceForm.peakServiceFee}元】;【平${priceForm.flatPrice}/${priceForm.flatServiceFee}元】;【谷${priceForm.valleyPrice}/${priceForm.valleyServiceFee}元】;【深谷${priceForm.deepValleyPrice}/${priceForm.deepValleyServiceFee}元】 全天不分时段`
}

const handleSubmitPriceForm = async () => {
  const form = priceFormRef.value
  if (!form) return
  await form.validate()

  const target = list.value.find((item) => item.id === currentEditId.value)
  if (target) {
    target.templateName = priceForm.templateName
    target.merchantName = priceForm.merchantName
    target.stationName = priceForm.stationName
    target.billingRule = priceForm.billingType
    target.tariffDetail = buildTariffDetail()
    target.updateTime = new Date().toLocaleString('zh-CN', { hour12: false }).replace(/\//g, '-')
  }
  priceDialogVisible.value = false
  message.success('电价模板设置成功')
}

const handleAddPeriod = () => {
  if (!periodForm.startTime || !periodForm.endTime || !periodForm.periodType) {
    message.warning('请完整填写起始时间、结束时间和电价时段')
    return
  }
  if (periodForm.startTime >= periodForm.endTime) {
    message.warning('结束时间必须大于起始时间')
    return
  }
  periodRows.value.push({
    id: periodRows.value.length ? Math.max(...periodRows.value.map((x) => x.id)) + 1 : 1,
    startTime: periodForm.startTime,
    endTime: periodForm.endTime,
    periodType: periodForm.periodType
  })
  Object.assign(periodForm, { startTime: '', endTime: '', periodType: '' })
}

const handleDeletePeriod = (index: number) => {
  periodRows.value.splice(index, 1)
}

const handleSubmitPeriod = () => {
  periodDialogVisible.value = false
  message.success('时段设置成功')
}
</script>

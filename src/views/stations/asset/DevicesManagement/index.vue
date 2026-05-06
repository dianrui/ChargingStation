<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px" label-width="110px">
      <el-form-item label="代理商名称" prop="agentName">
        <el-select
          v-model="queryParams.agentName"
          class="!w-220px"
          clearable
          placeholder="请选择代理商名称"
        >
          <el-option v-for="item in agentOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="充电站名称" prop="stationName">
        <el-select
          v-model="queryParams.stationName"
          class="!w-220px"
          clearable
          placeholder="请选择充电站名称"
        >
          <el-option v-for="item in stationOptions" :key="item" :label="item" :value="item" />
        </el-select>
      </el-form-item>
      <el-form-item label="充电桩ID" prop="pileId">
        <el-input
          v-model="queryParams.pileId"
          class="!w-220px"
          clearable
          placeholder="请输入充电桩ID"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="ICCID" prop="iccid">
        <el-input
          v-model="queryParams.iccid"
          class="!w-220px"
          clearable
          placeholder="请输入ICCID"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="关键词" prop="keyword">
        <el-input
          v-model="queryParams.keyword"
          class="!w-220px"
          clearable
          placeholder="关键词"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="设备类型" prop="deviceType">
        <el-select
          v-model="queryParams.deviceType"
          class="!w-220px"
          clearable
          placeholder="所有设备类型"
        >
          <el-option label="直流双枪" value="直流双枪" />
          <el-option label="交流单枪" value="交流单枪" />
          <el-option label="一体式快充" value="一体式快充" />
        </el-select>
      </el-form-item>
      <el-form-item label="通讯状态" prop="communicationStatus">
        <el-select
          v-model="queryParams.communicationStatus"
          class="!w-220px"
          clearable
          placeholder="所有通讯状态"
        >
          <el-option label="在线" value="在线" />
          <el-option label="离线" value="离线" />
        </el-select>
      </el-form-item>
      <el-form-item label="工作状态" prop="workStatus">
        <el-select
          v-model="queryParams.workStatus"
          class="!w-220px"
          clearable
          placeholder="所有工作状态"
        >
          <el-option label="空闲" value="空闲" />
          <el-option label="工作中" value="工作中" />
          <el-option label="故障" value="故障" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" class="mr-5px" /> 搜索</el-button>
        <el-button type="primary" plain @click="handleCreate">
          <Icon icon="ep:plus" class="mr-5px" /> 新增智能设备
        </el-button>
        <el-button
          type="danger"
          plain
          :disabled="checkedIds.length === 0"
          @click="handleDeleteBatch"
        >
          <Icon icon="ep:delete" class="mr-5px" /> 删除
        </el-button>
        <el-button type="success" plain @click="handleExport">
          <Icon icon="ep:download" class="mr-5px" /> 导出
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-table :data="tableData" @selection-change="handleSelectionChange" style="width: 100%">
      <el-table-column type="selection" width="55" />
      <el-table-column label="编号" align="center" prop="id" min-width="80" />
      <el-table-column label="站点名称" align="center" prop="stationName" min-width="150" />
      <el-table-column label="名称" align="center" prop="name" min-width="140" />
      <el-table-column label="充电桩ID" align="center" prop="pileId" min-width="140" />
      <el-table-column label="枪数量" align="center" prop="gunCount" min-width="90" />
      <el-table-column label="电价" align="center" prop="electricPrice" min-width="100" />
      <el-table-column label="设备类型" align="center" prop="deviceType" min-width="130" sortable />
      <el-table-column
        label="总做状态"
        align="center"
        prop="totalWorkStatus"
        min-width="130"
        sortable
      />
      <el-table-column label="通讯状态" align="center" prop="communicationStatus" min-width="110" />
      <el-table-column label="充电桩状态" align="center" prop="pileStatus" min-width="120" />
      <el-table-column label="操作" align="center" min-width="280" fixed="right">
        <template #default="scope">
          <el-button link type="primary" @click="handleSetting(scope.row)">设置</el-button>
          <el-button link type="primary" @click="handlePrice(scope.row)">设置电价</el-button>
          <el-button link type="warning" @click="handleThirdParty(scope.row)">第三方设置</el-button>
          <el-button link type="success" @click="handleQrcode(scope.row)">二维码</el-button>
        </template>
      </el-table-column>
    </el-table>
  </ContentWrap>

  <el-dialog v-model="dialogVisible" :title="dialogTitle" width="760px" append-to-body>
    <el-form ref="formRef" :model="formData" :rules="formRules" label-width="110px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="名称" prop="name">
            <el-input v-model="formData.name" placeholder="请输入名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="充电桩ID" prop="pileId">
            <el-input v-model="formData.pileId" placeholder="请输入充电桩ID" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="桩功率" prop="pilePower">
            <el-input v-model="formData.pilePower" placeholder="请输入桩功率">
              <template #append>KW</template>
            </el-input>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="桩属性" prop="pileAttribute">
            <el-select v-model="formData.pileAttribute" class="!w-full" placeholder="请选择桩属性">
              <el-option label="公共桩" value="公共桩" />
              <el-option label="专用桩" value="专用桩" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="桩类型" prop="pileType">
            <el-select v-model="formData.pileType" class="!w-full" placeholder="请选择桩类型">
              <el-option label="直流" value="直流" />
              <el-option label="交流" value="交流" />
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
        <el-col :span="12">
          <el-form-item label="型号" prop="model">
            <el-select v-model="formData.model" class="!w-full" placeholder="请选择型号">
              <el-option label="7KW-AC" value="7KW-AC" />
              <el-option label="60KW-DC" value="60KW-DC" />
              <el-option label="120KW-DC" value="120KW-DC" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="创建数量" prop="createCount">
            <el-input-number
              v-model="formData.createCount"
              :min="1"
              :precision="0"
              class="!w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="启用状态" prop="enableStatus">
            <el-select v-model="formData.enableStatus" class="!w-full" placeholder="请选择启用状态">
              <el-option label="启用" value="启用" />
              <el-option label="禁用" value="禁用" />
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

  <el-dialog v-model="priceDialogVisible" title="设置电价" width="620px" append-to-body>
    <el-form ref="priceFormRef" :model="priceFormData" :rules="priceFormRules" label-width="110px">
      <el-form-item label="名称" prop="name">
        <el-input v-model="priceFormData.name" readonly />
      </el-form-item>
      <el-form-item label="电价模板" prop="priceTemplate">
        <el-select
          v-model="priceFormData.priceTemplate"
          class="!w-full"
          placeholder="请选择电价模板"
        >
          <el-option label="标准模板" value="标准模板" />
          <el-option label="峰谷模板" value="峰谷模板" />
          <el-option label="夜间优惠模板" value="夜间优惠模板" />
        </el-select>
      </el-form-item>
      <el-form-item label="下发类型" prop="issueType">
        <el-select v-model="priceFormData.issueType" class="!w-full" placeholder="请选择下发类型">
          <el-option label="两位数小数下发" value="两位数小数下发" />
          <el-option label="四位数小数下发" value="四位数小数下发" />
        </el-select>
      </el-form-item>
      <el-form-item label="点击类型" prop="clickType">
        <el-select v-model="priceFormData.clickType" class="!w-full" placeholder="请选择点击类型">
          <el-option label="普通电价(使用充电桩)" value="普通电价(使用充电桩)" />
          <el-option
            label="功率电价(使用十路慢充及充电柜)"
            value="功率电价(使用十路慢充及充电柜)"
          />
        </el-select>
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitPriceForm">确 定</el-button>
      <el-button @click="priceDialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>

  <el-dialog v-model="thirdPartyDialogVisible" title="第三方设置" width="860px" append-to-body>
    <el-form
      ref="thirdPartyFormRef"
      :model="thirdPartyFormData"
      :rules="thirdPartyFormRules"
      label-width="130px"
    >
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="接入第三方" prop="accessThirdParty">
            <el-select
              v-model="thirdPartyFormData.accessThirdParty"
              class="!w-full"
              placeholder="请选择接入第三方"
            >
              <el-option label="是" value="是" />
              <el-option label="否" value="否" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="接口类型" prop="interfaceType">
            <el-select
              v-model="thirdPartyFormData.interfaceType"
              class="!w-full"
              placeholder="请选择接口类型"
            >
              <el-option label="交流接口插头" value="交流接口插头" />
              <el-option label="直流接口枪头" value="直流接口枪头" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="额定电压上限" prop="ratedVoltageMax">
            <el-input
              v-model="thirdPartyFormData.ratedVoltageMax"
              placeholder="请输入额定电压上限"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="额定电压下限" prop="ratedVoltageMin">
            <el-input
              v-model="thirdPartyFormData.ratedVoltageMin"
              placeholder="请输入额定电压下限"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="额定电流" prop="ratedCurrent">
            <el-input v-model="thirdPartyFormData.ratedCurrent" placeholder="请输入额定电流" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="额定功率" prop="ratedPower">
            <el-input v-model="thirdPartyFormData.ratedPower" placeholder="请输入额定功率" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="每路最高输出电压" prop="maxOutputVoltageEach">
            <el-input
              v-model="thirdPartyFormData.maxOutputVoltageEach"
              placeholder="请输入每路最高输出电压"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="没路最低输出电压" prop="minOutputVoltageEach">
            <el-input
              v-model="thirdPartyFormData.minOutputVoltageEach"
              placeholder="请输入没路最低输出电压"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="每路最高输出电流" prop="maxOutputCurrentEach">
            <el-input
              v-model="thirdPartyFormData.maxOutputCurrentEach"
              placeholder="请输入每路最高输出电流"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="每路最低输出电流" prop="minOutputCurrentEach">
            <el-input
              v-model="thirdPartyFormData.minOutputCurrentEach"
              placeholder="请输入每路最低输出电流"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="厂家名称" prop="manufacturerName">
            <el-input v-model="thirdPartyFormData.manufacturerName" placeholder="请输入厂家名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="投运时间" prop="commissioningTime">
            <el-date-picker
              v-model="thirdPartyFormData.commissioningTime"
              type="datetime"
              value-format="YYYY-MM-DD HH:mm:ss"
              class="!w-full"
              placeholder="请选择投运时间"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="出厂序列号" prop="factorySerialNo">
            <el-input v-model="thirdPartyFormData.factorySerialNo" placeholder="请输入出厂序列号" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="投资金额" prop="investmentAmount">
            <el-input v-model="thirdPartyFormData.investmentAmount" placeholder="请输入投资金额" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="开通时间" prop="openTime">
            <el-date-picker
              v-model="thirdPartyFormData.openTime"
              type="datetime"
              value-format="YYYY-MM-DD HH:mm:ss"
              class="!w-full"
              placeholder="请选择开通时间"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="国家标准" prop="nationalStandard">
            <el-select
              v-model="thirdPartyFormData.nationalStandard"
              class="!w-full"
              placeholder="请选择国家标准"
            >
              <el-option label="2011" value="2011" />
              <el-option label="2015" value="2015" />
              <el-option label="其他" value="其他" />
            </el-select>
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitThirdPartyForm">确 定</el-button>
      <el-button @click="thirdPartyDialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>

  <el-dialog v-model="qrcodeDialogVisible" title="二维码下发" width="580px" append-to-body>
    <el-form
      ref="qrcodeFormRef"
      :model="qrcodeFormData"
      :rules="qrcodeFormRules"
      label-width="110px"
    >
      <el-form-item label="名称">
        <el-input v-model="qrcodeFormData.name" readonly />
      </el-form-item>
      <el-form-item label="编码">
        <el-input v-model="qrcodeFormData.code" readonly />
      </el-form-item>
      <el-form-item label="二维码字符串" prop="qrcodeString">
        <el-input
          v-model="qrcodeFormData.qrcodeString"
          type="textarea"
          :rows="4"
          placeholder="请输入二维码字符串"
        />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitQrcodeForm">下发</el-button>
      <el-button @click="qrcodeDialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>
</template>

<script lang="ts" setup>
import { FormRules } from 'element-plus'
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsAssetDevicesManagement' })

interface DeviceItem {
  id: number
  stationName: string
  name: string
  pileId: string
  iccid: string
  gunCount: number
  electricPrice: string
  pilePower: string
  pileAttribute: string
  pileType: string
  merchantName: string
  deviceType: string
  totalWorkStatus: string
  communicationStatus: string
  pileStatus: string
  agentName: string
  model: string
}

interface DeviceFormData {
  id: number | undefined
  name: string
  pileId: string
  pilePower: string
  pileAttribute: string
  pileType: string
  merchantName: string
  agentName: string
  model: string
  createCount: number
  enableStatus: string
  stationName: string
  totalWorkStatus: string
  communicationStatus: string
}

interface PriceFormData {
  id: number | undefined
  name: string
  priceTemplate: string
  issueType: string
  clickType: string
}

interface ThirdPartyFormData {
  id: number | undefined
  accessThirdParty: string
  interfaceType: string
  ratedVoltageMax: string
  ratedVoltageMin: string
  ratedCurrent: string
  ratedPower: string
  maxOutputVoltageEach: string
  minOutputVoltageEach: string
  maxOutputCurrentEach: string
  minOutputCurrentEach: string
  manufacturerName: string
  commissioningTime: string
  factorySerialNo: string
  investmentAmount: string
  openTime: string
  nationalStandard: string
}

interface QrcodeFormData {
  id: number | undefined
  name: string
  code: string
  qrcodeString: string
}

const message = useMessage()

const agentOptions = ['宁夏北斗代理商', '银川智行代理商', '西北畅行代理商']
const stationOptions = ['双湖站东区', '双湖站西区', '双湖站北区']
const merchantOptions = ['双湖站东区商户', '双湖站西区商户', '双湖站北区商户']

const queryParams = reactive({
  agentName: '',
  stationName: '',
  pileId: '',
  iccid: '',
  keyword: '',
  deviceType: '',
  communicationStatus: '',
  workStatus: ''
})

const sourceList = ref<DeviceItem[]>([
  {
    id: 1,
    stationName: '双湖站东区',
    name: '东区一号桩',
    pileId: 'PILE-001',
    iccid: '8986001234567890001',
    gunCount: 2,
    electricPrice: '1.20元/度',
    pilePower: '60',
    pileAttribute: '公共桩',
    pileType: '直流',
    merchantName: '双湖站东区商户',
    deviceType: '直流双枪',
    totalWorkStatus: '工作中',
    communicationStatus: '在线',
    pileStatus: '运行',
    agentName: '宁夏北斗代理商',
    model: '60KW-DC'
  },
  {
    id: 2,
    stationName: '双湖站西区',
    name: '西区二号桩',
    pileId: 'PILE-002',
    iccid: '8986001234567890002',
    gunCount: 1,
    electricPrice: '1.05元/度',
    pilePower: '7',
    pileAttribute: '专用桩',
    pileType: '交流',
    merchantName: '双湖站西区商户',
    deviceType: '交流单枪',
    totalWorkStatus: '空闲',
    communicationStatus: '在线',
    pileStatus: '待机',
    agentName: '银川智行代理商',
    model: '7KW-AC'
  },
  {
    id: 3,
    stationName: '双湖站北区',
    name: '北区快充桩',
    pileId: 'PILE-003',
    iccid: '8986001234567890003',
    gunCount: 2,
    electricPrice: '1.35元/度',
    pilePower: '120',
    pileAttribute: '公共桩',
    pileType: '直流',
    merchantName: '双湖站北区商户',
    deviceType: '一体式快充',
    totalWorkStatus: '故障',
    communicationStatus: '离线',
    pileStatus: '停用',
    agentName: '西北畅行代理商',
    model: '120KW-DC'
  }
])

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const formData = reactive<DeviceFormData>({
  id: undefined,
  name: '',
  pileId: '',
  pilePower: '',
  pileAttribute: '',
  pileType: '',
  merchantName: '',
  agentName: '',
  model: '',
  createCount: 1,
  enableStatus: '启用',
  stationName: stationOptions[0],
  totalWorkStatus: '空闲',
  communicationStatus: '在线'
})

const formRules = reactive<FormRules>({
  name: [{ required: true, message: '名称不能为空', trigger: 'blur' }],
  pileId: [{ required: true, message: '充电桩ID不能为空', trigger: 'blur' }],
  pilePower: [{ required: true, message: '桩功率不能为空', trigger: 'blur' }],
  pileAttribute: [{ required: true, message: '桩属性不能为空', trigger: 'change' }],
  pileType: [{ required: true, message: '桩类型不能为空', trigger: 'change' }],
  merchantName: [{ required: true, message: '所属商户不能为空', trigger: 'change' }],
  model: [{ required: true, message: '型号不能为空', trigger: 'change' }],
  createCount: [{ required: true, message: '创建数量不能为空', trigger: 'blur' }],
  enableStatus: [{ required: true, message: '启用状态不能为空', trigger: 'change' }]
})

const priceDialogVisible = ref(false)
const priceFormRef = ref()
const priceFormData = reactive<PriceFormData>({
  id: undefined,
  name: '',
  priceTemplate: '',
  issueType: '',
  clickType: ''
})
const priceFormRules = reactive<FormRules>({
  priceTemplate: [{ required: true, message: '电价模板不能为空', trigger: 'change' }],
  issueType: [{ required: true, message: '下发类型不能为空', trigger: 'change' }],
  clickType: [{ required: true, message: '点击类型不能为空', trigger: 'change' }]
})

const thirdPartyDialogVisible = ref(false)
const thirdPartyFormRef = ref()
const thirdPartyFormData = reactive<ThirdPartyFormData>({
  id: undefined,
  accessThirdParty: '',
  interfaceType: '',
  ratedVoltageMax: '',
  ratedVoltageMin: '',
  ratedCurrent: '',
  ratedPower: '',
  maxOutputVoltageEach: '',
  minOutputVoltageEach: '',
  maxOutputCurrentEach: '',
  minOutputCurrentEach: '',
  manufacturerName: '',
  commissioningTime: '',
  factorySerialNo: '',
  investmentAmount: '',
  openTime: '',
  nationalStandard: ''
})
const thirdPartyFormRules = reactive<FormRules>({
  accessThirdParty: [{ required: true, message: '接入第三方不能为空', trigger: 'change' }],
  interfaceType: [{ required: true, message: '接口类型不能为空', trigger: 'change' }],
  nationalStandard: [{ required: true, message: '国家标准不能为空', trigger: 'change' }]
})

const qrcodeDialogVisible = ref(false)
const qrcodeFormRef = ref()
const qrcodeFormData = reactive<QrcodeFormData>({
  id: undefined,
  name: '',
  code: '',
  qrcodeString: ''
})
const qrcodeFormRules = reactive<FormRules>({
  qrcodeString: [{ required: true, message: '二维码字符串不能为空', trigger: 'blur' }]
})

const checkedIds = ref<number[]>([])

const filteredList = computed(() => {
  const pileId = queryParams.pileId.trim()
  const iccid = queryParams.iccid.trim()
  const keyword = queryParams.keyword.trim()

  return sourceList.value.filter((item) => {
    if (queryParams.agentName && item.agentName !== queryParams.agentName) return false
    if (queryParams.stationName && item.stationName !== queryParams.stationName) return false
    if (pileId && !item.pileId.includes(pileId)) return false
    if (iccid && !item.iccid.includes(iccid)) return false
    if (queryParams.deviceType && item.deviceType !== queryParams.deviceType) return false
    if (
      queryParams.communicationStatus &&
      item.communicationStatus !== queryParams.communicationStatus
    ) {
      return false
    }
    if (queryParams.workStatus && item.totalWorkStatus !== queryParams.workStatus) return false
    if (keyword) {
      const joined = `${item.name}${item.pileId}${item.iccid}${item.stationName}`
      if (!joined.includes(keyword)) return false
    }
    return true
  })
})

const tableData = ref<DeviceItem[]>([])

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const handleQuery = () => {
  syncTableData()
}

const handleSelectionChange = (rows: DeviceItem[]) => {
  checkedIds.value = rows.map((row) => row.id)
}

const resetForm = () => {
  formData.id = undefined
  formData.name = ''
  formData.pileId = ''
  formData.pilePower = ''
  formData.pileAttribute = ''
  formData.pileType = ''
  formData.merchantName = ''
  formData.agentName = ''
  formData.model = ''
  formData.createCount = 1
  formData.enableStatus = '启用'
  formData.stationName = stationOptions[0]
  formData.totalWorkStatus = '空闲'
  formData.communicationStatus = '在线'
}

const mapPileTypeToDeviceType = (pileType: string, model: string) => {
  if (pileType === '交流') return '交流单枪'
  if (model.includes('120')) return '一体式快充'
  return '直流双枪'
}

const handleCreate = () => {
  dialogTitle.value = '新增智能设备'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSetting = (row: DeviceItem) => {
  dialogTitle.value = '设置设备'
  resetForm()
  formData.id = row.id
  formData.name = row.name
  formData.pileId = row.pileId
  formData.pilePower = row.pilePower
  formData.pileAttribute = row.pileAttribute
  formData.pileType = row.pileType
  formData.merchantName = row.merchantName
  formData.agentName = row.agentName
  formData.model = row.model
  formData.createCount = 1
  formData.enableStatus = row.pileStatus === '停用' ? '禁用' : '启用'
  formData.stationName = row.stationName
  formData.totalWorkStatus = row.totalWorkStatus
  formData.communicationStatus = row.communicationStatus
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const submitForm = async () => {
  await formRef.value?.validate()

  const createCount = formData.id ? 1 : formData.createCount

  if (formData.id) {
    sourceList.value = sourceList.value.map((item) => {
      if (item.id !== formData.id) return item
      return {
        ...item,
        name: formData.name,
        pileId: formData.pileId,
        pilePower: formData.pilePower,
        pileAttribute: formData.pileAttribute,
        pileType: formData.pileType,
        merchantName: formData.merchantName,
        agentName: formData.agentName,
        model: formData.model,
        gunCount: formData.pileType === '直流' ? 2 : 1,
        deviceType: mapPileTypeToDeviceType(formData.pileType, formData.model),
        pileStatus: formData.enableStatus === '启用' ? '运行' : '停用',
        stationName: formData.stationName,
        totalWorkStatus: formData.totalWorkStatus,
        communicationStatus: formData.communicationStatus
      }
    })
    message.success('设置成功')
  } else {
    const newItems: DeviceItem[] = Array.from({ length: createCount }, (_, index) => {
      const suffix = createCount > 1 ? `-${index + 1}` : ''
      return {
        id: Date.now() + index,
        name: `${formData.name}${suffix}`,
        pileId: `${formData.pileId}${suffix}`,
        iccid: `8986${String(Date.now() + index).slice(-14)}`,
        gunCount: formData.pileType === '直流' ? 2 : 1,
        electricPrice: '1.00元/度',
        pilePower: formData.pilePower,
        pileAttribute: formData.pileAttribute,
        pileType: formData.pileType,
        merchantName: formData.merchantName,
        deviceType: mapPileTypeToDeviceType(formData.pileType, formData.model),
        totalWorkStatus: formData.totalWorkStatus,
        communicationStatus: formData.communicationStatus,
        pileStatus: formData.enableStatus === '启用' ? '运行' : '停用',
        agentName: formData.agentName,
        stationName: formData.stationName,
        model: formData.model
      }
    })
    sourceList.value = [...newItems, ...sourceList.value]
    message.success('新增成功')
  }

  dialogVisible.value = false
  syncTableData()
}

const handlePrice = (row: DeviceItem) => {
  priceFormData.id = row.id
  priceFormData.name = row.name
  priceFormData.priceTemplate = '标准模板'
  priceFormData.issueType = '两位数小数下发'
  priceFormData.clickType = '普通电价(使用充电桩)'
  priceDialogVisible.value = true
  nextTick(() => {
    priceFormRef.value?.clearValidate()
  })
}

const handleThirdParty = (row: DeviceItem) => {
  thirdPartyFormData.id = row.id
  thirdPartyFormData.accessThirdParty = '否'
  thirdPartyFormData.interfaceType = row.pileType === '交流' ? '交流接口插头' : '直流接口枪头'
  thirdPartyFormData.ratedVoltageMax = ''
  thirdPartyFormData.ratedVoltageMin = ''
  thirdPartyFormData.ratedCurrent = ''
  thirdPartyFormData.ratedPower = row.pilePower
  thirdPartyFormData.maxOutputVoltageEach = ''
  thirdPartyFormData.minOutputVoltageEach = ''
  thirdPartyFormData.maxOutputCurrentEach = ''
  thirdPartyFormData.minOutputCurrentEach = ''
  thirdPartyFormData.manufacturerName = ''
  thirdPartyFormData.commissioningTime = ''
  thirdPartyFormData.factorySerialNo = ''
  thirdPartyFormData.investmentAmount = ''
  thirdPartyFormData.openTime = ''
  thirdPartyFormData.nationalStandard = '2015'
  thirdPartyDialogVisible.value = true
  nextTick(() => {
    thirdPartyFormRef.value?.clearValidate()
  })
}

const handleQrcode = (row: DeviceItem) => {
  qrcodeFormData.id = row.id
  qrcodeFormData.name = row.name
  qrcodeFormData.code = row.pileId
  qrcodeFormData.qrcodeString = ''
  qrcodeDialogVisible.value = true
  nextTick(() => {
    qrcodeFormRef.value?.clearValidate()
  })
}

const submitPriceForm = async () => {
  await priceFormRef.value?.validate()
  message.success('电价下发成功')
  priceDialogVisible.value = false
}

const submitThirdPartyForm = async () => {
  await thirdPartyFormRef.value?.validate()
  message.success('第三方设置保存成功')
  thirdPartyDialogVisible.value = false
}

const submitQrcodeForm = async () => {
  await qrcodeFormRef.value?.validate()
  message.success('二维码下发成功')
  qrcodeDialogVisible.value = false
}

const handleDeleteBatch = async () => {
  try {
    await message.delConfirm('确认删除选中的设备信息？')
    sourceList.value = sourceList.value.filter((item) => !checkedIds.value.includes(item.id))
    checkedIds.value = []
    syncTableData()
    message.success('删除成功')
  } catch {}
}

const handleExport = () => {
  if (!filteredList.value.length) {
    message.warning('暂无可导出的数据')
    return
  }

  const exportRows = filteredList.value.map((item) => ({
    编号: item.id,
    站点名称: item.stationName,
    名称: item.name,
    充电桩ID: item.pileId,
    枪数量: item.gunCount,
    电价: item.electricPrice,
    设备类型: item.deviceType,
    总做状态: item.totalWorkStatus,
    通讯状态: item.communicationStatus,
    充电桩状态: item.pileStatus
  }))

  const worksheet = XLSX.utils.json_to_sheet(exportRows)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, '设备管理')
  const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
  XLSX.writeFile(workbook, `设备管理_${timestamp}.xlsx`)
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

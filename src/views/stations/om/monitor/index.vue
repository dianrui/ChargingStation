<template>
  <ContentWrap>
    <el-form :model="queryForm" inline class="flex flex-wrap items-center gap-y-8px">
      <el-form-item>
        <el-select
          v-model="queryForm.station"
          placeholder="请选择站点"
          style="width: 160px"
          clearable
        >
          <el-option label="全部站点" value="" />
          <el-option label="站点 A" value="a" />
          <el-option label="站点 B" value="b" />
        </el-select>
      </el-form-item>

      <el-form-item>
        <el-input
          v-model="queryForm.keyword"
          placeholder="充电桩编号/名称"
          style="width: 180px"
          clearable
        />
      </el-form-item>

      <el-form-item>
        <el-select v-model="queryForm.status" placeholder="设备状态" style="width: 130px" clearable>
          <el-option label="全部状态" value="" />
          <el-option label="在线" value="online" />
          <el-option label="离线" value="offline" />
          <el-option label="充电中" value="charging" />
          <el-option label="占用中" value="occupied" />
          <el-option label="空闲" value="idle" />
          <el-option label="故障" value="fault" />
        </el-select>
      </el-form-item>

      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
      </el-form-item>

      <el-form-item>
        <el-radio-group v-model="queryForm.phase">
          <el-radio-button label="A">电动车充电桩</el-radio-button>
          <el-radio-button label="B">可视化展示</el-radio-button>
        </el-radio-group>
      </el-form-item>

      <el-form-item class="ml-auto">
        <div class="flex items-center gap-16px text-13px text-gray-600 flex-wrap">
          <span>
            状态：
            <span class="text-green-500 font-bold">在线 {{ stats.online }}</span>
            &nbsp;
            <span class="text-gray-400">离线 {{ stats.offline }}</span>
            &nbsp;
            <span class="text-blue-500">充电中 {{ stats.charging }}</span>
            &nbsp;
            <span class="text-orange-400">占用中 {{ stats.occupied }}</span>
            &nbsp;
            <span class="text-teal-500">空闲 {{ stats.idle }}</span>
            &nbsp;
            <span class="text-red-500">故障 {{ stats.fault }}</span>
          </span>
          <span>
            总功率：<span class="font-bold text-blue-600">{{ stats.totalPower.toFixed(2) }}kW</span>
          </span>
        </div>
      </el-form-item>
    </el-form>

    <!-- 电动车充电桩列表 -->
    <div v-if="queryForm.phase === 'A'" class="mt-16px grid grid-cols-2 gap-12px">
      <el-card v-for="pile in pileList" :key="pile.id" shadow="hover">
        <template #header>
          <div class="flex items-center justify-between">
            <span class="font-medium text-14px">充电桩名称：{{ pile.name }}</span>
            <div class="flex items-center gap-6px text-13px text-gray-600">
              <span
                class="inline-block w-8px h-8px rounded-full"
                :style="{ backgroundColor: pile.connStatus === '已连接' ? '#67C23A' : '#909399' }"
              ></span>
              <span class="text-12px text-gray-500">自</span>
              <span>车连接状态：{{ pile.connStatus }}</span>
            </div>
          </div>
        </template>

        <div class="flex gap-16px">
          <!-- 左侧：图片 + 编号 + 枪号 + 状态 -->
          <div class="flex flex-col items-center justify-between" style="min-width: 110px">
            <div
              class="w-80px h-80px flex items-center justify-center bg-gray-100 rounded text-gray-400 text-12px"
            >
              充电桩
            </div>
            <div class="mt-8px text-12px text-gray-500 text-center">
              <div>编号</div>
              <div>{{ pile.code }}</div>
              <div class="mt-4px">{{ pile.gunName }}</div>
              <div class="mt-4px font-bold" :class="statusColor(pile.status)">{{
                pile.status
              }}</div>
            </div>
          </div>

          <!-- 右侧：参数信息 + 按钮 -->
          <div class="flex-1 flex flex-col justify-between">
            <div class="grid grid-cols-2 gap-x-24px gap-y-6px text-13px text-gray-600">
              <div
                >充电电压：<span class="text-gray-800">{{ pile.data.voltage }}V</span></div
              >
              <div
                >充电电流：<span class="text-gray-800">{{ pile.data.current }}A</span></div
              >
              <div
                >本次充电电量：<span class="text-gray-800">{{ pile.data.energy }}度</span></div
              >
              <div
                >充电费用：<span class="text-gray-800">{{ pile.data.fee }}元</span></div
              >
              <div
                >充电开始时间：<span class="text-gray-800">{{ pile.data.startTime }}</span></div
              >
              <div
                >SOC：<span class="text-gray-800">{{ pile.data.soc }}%</span></div
              >
              <div
                >VIN：<span class="text-gray-800">{{ pile.data.vin || '–' }}</span></div
              >
              <div
                >车牌号：<span class="text-gray-800">{{ pile.data.plateNo }}</span></div
              >
              <div
                >自编码：<span class="text-gray-800">{{ pile.data.selfCode }}</span></div
              >
              <div
                >车队：<span class="text-gray-800">{{ pile.data.fleet }}</span></div
              >
              <div
                >持卡人：<span class="text-gray-800">{{ pile.data.cardHolder }}</span></div
              >
              <div
                >手机号：<span class="text-gray-800">{{ pile.data.phone }}</span></div
              >
              <div class="col-span-2"
                >卡号：<span class="text-gray-800">{{ pile.data.cardNo }}</span></div
              >
            </div>

            <div class="flex justify-end gap-8px mt-12px">
              <el-button type="danger" plain size="small" @click="handleRemoteStart(pile)"
                >远程启动</el-button
              >
              <el-button type="danger" size="small" @click="handleRemoteStop(pile)"
                >远程停止</el-button
              >
            </div>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 可视化展示：6列N行 -->
    <div
      v-else
      class="mt-16px grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-6 gap-10px"
    >
      <el-card
        v-for="pile in visualPileList"
        :key="pile.id"
        shadow="hover"
        @click="handleVisualItemClick(pile.id)"
        :body-style="{ padding: '10px 12px' }"
        class="bg-#F2F3F5 rounded-6px border border-solid border-#E5E7EB cursor-pointer"
      >
        <div class="text-13px text-#303133 leading-18px truncate">{{ pile.name }}</div>
        <div class="mt-8px flex items-center gap-10px">
          <div
            class="w-40px h-40px rounded-full bg-#22C55E text-white flex items-center justify-center text-18px"
          >
            ⚡
          </div>
          <div class="text-20px text-#303133 leading-none">{{ pile.rate }}%</div>
        </div>
      </el-card>
    </div>

    <el-dialog v-model="visualPreviewVisible" title="充电桩详情" width="980px">
      <el-card v-if="selectedPile" shadow="never">
        <template #header>
          <div class="flex items-center justify-between">
            <span class="font-medium text-14px">充电桩名称：{{ selectedPile.name }}</span>
            <div class="flex items-center gap-6px text-13px text-gray-600">
              <span
                class="inline-block w-8px h-8px rounded-full"
                :style="{
                  backgroundColor: selectedPile.connStatus === '已连接' ? '#67C23A' : '#909399'
                }"
              ></span>
              <span class="text-12px text-gray-500">自</span>
              <span>车连接状态：{{ selectedPile.connStatus }}</span>
            </div>
          </div>
        </template>

        <div class="flex gap-16px">
          <div class="flex flex-col items-center justify-between" style="min-width: 110px">
            <div
              class="w-80px h-80px flex items-center justify-center bg-gray-100 rounded text-gray-400 text-12px"
            >
              充电桩
            </div>
            <div class="mt-8px text-12px text-gray-500 text-center">
              <div>编号</div>
              <div>{{ selectedPile.code }}</div>
              <div class="mt-4px">{{ selectedPile.gunName }}</div>
              <div class="mt-4px font-bold" :class="statusColor(selectedPile.status)">
                {{ selectedPile.status }}
              </div>
            </div>
          </div>

          <div class="flex-1 flex flex-col justify-between">
            <div class="grid grid-cols-2 gap-x-24px gap-y-6px text-13px text-gray-600">
              <div
                >充电电压：<span class="text-gray-800">{{ selectedPile.data.voltage }}V</span></div
              >
              <div
                >充电电流：<span class="text-gray-800">{{ selectedPile.data.current }}A</span></div
              >
              <div
                >本次充电电量：<span class="text-gray-800"
                  >{{ selectedPile.data.energy }}度</span
                ></div
              >
              <div
                >充电费用：<span class="text-gray-800">{{ selectedPile.data.fee }}元</span></div
              >
              <div
                >充电开始时间：<span class="text-gray-800">{{
                  selectedPile.data.startTime
                }}</span></div
              >
              <div
                >SOC：<span class="text-gray-800">{{ selectedPile.data.soc }}%</span></div
              >
              <div
                >VIN：<span class="text-gray-800">{{ selectedPile.data.vin || '–' }}</span></div
              >
              <div
                >车牌号：<span class="text-gray-800">{{ selectedPile.data.plateNo }}</span></div
              >
              <div
                >自编码：<span class="text-gray-800">{{ selectedPile.data.selfCode }}</span></div
              >
              <div
                >车队：<span class="text-gray-800">{{ selectedPile.data.fleet }}</span></div
              >
              <div
                >持卡人：<span class="text-gray-800">{{ selectedPile.data.cardHolder }}</span></div
              >
              <div
                >手机号：<span class="text-gray-800">{{ selectedPile.data.phone }}</span></div
              >
              <div class="col-span-2"
                >卡号：<span class="text-gray-800">{{ selectedPile.data.cardNo }}</span></div
              >
            </div>

            <div class="flex justify-end gap-8px mt-12px">
              <el-button type="danger" plain size="small" @click="handleRemoteStart(selectedPile)"
                >远程启动</el-button
              >
              <el-button type="danger" size="small" @click="handleRemoteStop(selectedPile)"
                >远程停止</el-button
              >
            </div>
          </div>
        </div>
      </el-card>
    </el-dialog>
  </ContentWrap>
</template>

<script lang="ts" setup>
defineOptions({ name: 'Monitor' })

const queryForm = reactive({
  station: '',
  keyword: '',
  status: '',
  phase: 'A'
})

const stats = reactive({
  online: 2,
  offline: 0,
  charging: 0,
  occupied: 0,
  idle: 2,
  fault: 0,
  totalPower: 0
})

interface PileData {
  voltage: number
  current: number
  energy: number
  fee: number
  startTime: string
  soc: number
  vin: string
  plateNo: string
  selfCode: string
  fleet: string
  cardHolder: string
  phone: string
  cardNo: string
}

interface PileItem {
  id: number
  name: string
  code: string
  gunName: string
  status: string
  connStatus: string
  power: number
  station: string
  data: PileData
}

const emptyData = (): PileData => ({
  voltage: 0,
  current: 0,
  energy: 0,
  fee: 0,
  startTime: '',
  soc: 0,
  vin: '',
  plateNo: '',
  selfCode: '',
  fleet: '',
  cardHolder: '',
  phone: '',
  cardNo: ''
})

const pileList = ref<PileItem[]>([
  {
    id: 1,
    name: 'Y0108-7KW单枪交流桩',
    code: '25010820250520001',
    gunName: '1号桩',
    status: '空闲',
    connStatus: '未连接',
    power: 0,
    station: '站点 A',
    data: emptyData()
  },
  {
    id: 2,
    name: 'Y0108-7KW单枪交流桩',
    code: '25010820250520002',
    gunName: '2号桩',
    status: '充电中',
    connStatus: '已连接',
    power: 7.2,
    station: '站点 A',
    data: {
      voltage: 220,
      current: 32,
      energy: 5.6,
      fee: 8.4,
      startTime: '2026-05-03 10:20',
      soc: 45,
      vin: 'LSVFB2A25N2012345',
      plateNo: '粤A12345',
      selfCode: '',
      fleet: '',
      cardHolder: '',
      phone: '',
      cardNo: ''
    }
  },
  {
    id: 3,
    name: 'Y0108-7KW单枪交流桩',
    code: '25010820250520003',
    gunName: '3号桩',
    status: '离线',
    connStatus: '未连接',
    power: 0,
    station: '站点 A',
    data: emptyData()
  },
  {
    id: 4,
    name: 'Y0108-7KW单枪交流桩',
    code: '25010820250520004',
    gunName: '4号桩',
    status: '空闲',
    connStatus: '未连接',
    power: 0,
    station: '站点 B',
    data: emptyData()
  }
])

const visualPileList = computed(() => {
  return pileList.value.map((pile) => {
    const rate = Math.max(0, Math.min(100, Math.round((pile.power / 7.2) * 100)))
    return {
      id: pile.id,
      name: pile.name,
      rate
    }
  })
})

const visualPreviewVisible = ref(false)
const selectedPile = ref<PileItem | null>(null)

const handleVisualItemClick = (id: number) => {
  const pile = pileList.value.find((item) => item.id === id)
  if (!pile) {
    return
  }
  selectedPile.value = pile
  visualPreviewVisible.value = true
}

const statusType = (status: string) => {
  const map: Record<string, string> = {
    在线: 'success',
    空闲: 'success',
    充电中: 'primary',
    占用中: 'warning',
    离线: 'info',
    故障: 'danger'
  }
  return map[status] ?? 'info'
}

const statusColor = (status: string) => {
  const map: Record<string, string> = {
    空闲: 'text-green-500',
    充电中: 'text-blue-500',
    占用中: 'text-orange-400',
    离线: 'text-gray-400',
    故障: 'text-red-500'
  }
  return map[status] ?? 'text-gray-500'
}

const handleRemoteStart = async (pile: PileItem) => {
  try {
    await ElMessageBox.confirm(`确认启动充电桩 ${pile.code} 吗？`, '', {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      type: 'warning'
    })
    console.log('远程启动', pile.code)
    ElMessage.success('远程启动指令已发送')
  } catch {
    // 用户取消无需提示
  }
}

const handleRemoteStop = async (pile: PileItem) => {
  try {
    await ElMessageBox.confirm(`确认停止充电桩 ${pile.code} 吗？`, '', {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      type: 'warning'
    })
    console.log('远程停止', pile.code)
    ElMessage.success('远程停止指令已发送')
  } catch {
    // 用户取消无需提示
  }
}

const handleQuery = () => {
  // TODO: 查询逻辑
}
</script>

<template>
	<ContentWrap>
		<el-form ref="queryFormRef" :inline="true" :model="queryParams" class="-mb-15px" label-width="100px">
			<el-form-item label="代理商名称" prop="agentName">
				<el-select
					v-model="queryParams.agentName"
					class="!w-220px"
					clearable
					placeholder="请输入代理商名称"
				>
					<el-option label="代理商A" value="agent-a" />
					<el-option label="代理商B" value="agent-b" />
					<el-option label="代理商C" value="agent-c" />
				</el-select>
			</el-form-item>

			<el-form-item label="站名称" prop="stationId">
				<el-select
					v-model="queryParams.stationId"
					class="!w-220px"
					clearable
					placeholder="请选择站名称"
				>
					<el-option label="站点A" value="station-a" />
					<el-option label="站点B" value="station-b" />
					<el-option label="站点C" value="station-c" />
				</el-select>
			</el-form-item>

			<el-form-item label="桩编号" prop="pileCode">
				<el-input
					v-model="queryParams.pileCode"
					class="!w-220px"
					clearable
					placeholder="请输入桩编号"
				/>
			</el-form-item>

			<el-form-item label="车牌号" prop="plateNo">
				<el-input
					v-model="queryParams.plateNo"
					class="!w-220px"
					clearable
					placeholder="请输入车牌号"
				/>
			</el-form-item>

			<el-form-item label="设备类型" prop="deviceType">
				<el-select
					v-model="queryParams.deviceType"
					class="!w-220px"
					clearable
					placeholder="所有设备类型"
				>
					<el-option label="所有设备类型" value="" />
					<el-option label="交流桩" value="ac" />
					<el-option label="直流桩" value="dc" />
				</el-select>
			</el-form-item>

			<el-form-item label="充电类型" prop="chargeType">
				<el-select
					v-model="queryParams.chargeType"
					class="!w-220px"
					clearable
					placeholder="显示所有充电类型"
				>
					<el-option label="显示所有充电类型" value="" />
					<el-option label="快充" value="fast" />
					<el-option label="慢充" value="slow" />
				</el-select>
			</el-form-item>

			<el-form-item label="第三方平台" prop="thirdPlatform">
				<el-select
					v-model="queryParams.thirdPlatform"
					class="!w-220px"
					clearable
					placeholder="所有第三方平台"
				>
					<el-option label="所有第三方平台" value="" />
					<el-option label="平台X" value="platform-x" />
					<el-option label="平台Y" value="platform-y" />
					<el-option label="无" value="none" />
				</el-select>
			</el-form-item>

			<el-form-item label="启动类型" prop="startType">
				<el-select
					v-model="queryParams.startType"
					class="!w-220px"
					clearable
					placeholder="所有启动类型"
				>
					<el-option label="所有启动类型" value="" />
					<el-option label="刷卡启动" value="card" />
					<el-option label="扫码启动" value="scan" />
					<el-option label="远程启动" value="remote" />
				</el-select>
			</el-form-item>

			<el-form-item label="日期段" prop="dateRange">
				<el-date-picker
					v-model="queryParams.dateRange"
					class="!w-260px"
					end-placeholder="结束日期"
					start-placeholder="开始日期"
					type="daterange"
					value-format="YYYY-MM-DD"
				/>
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
		<div class="mb-12px flex items-center gap-10px flex-wrap">
			<span class="text-13px text-gray-600">显示表头</span>
			<el-select
				v-model="selectedColumnProps"
				class="!w-620px"
				multiple
				collapse-tags
				collapse-tags-tooltip
				filterable
				placeholder="请选择显示表头"
			>
				<el-option
					v-for="item in allColumns"
					:key="item.prop"
					:label="item.label"
					:value="item.prop"
				/>
			</el-select>
		</div>

		<div class="w-full overflow-x-auto">
			<el-table v-loading="loading" :data="list" :fit="false" :style="{ minWidth: tableMinWidth }">
				<el-table-column
					v-for="column in visibleColumns"
					:key="column.prop"
					:label="column.label"
					:prop="column.prop"
					align="center"
					min-width="150"
					show-overflow-tooltip
				>
					<template #default="scope">
						{{ formatCell(scope.row[column.prop]) }}
					</template>
				</el-table-column>
			</el-table>
		</div>

		<Pagination
			v-model:limit="queryParams.pageSize"
			v-model:page="queryParams.pageNo"
			:total="total"
			@pagination="getList"
		/>
	</ContentWrap>
</template>

<script lang="ts" setup>
import * as XLSX from 'xlsx'

defineOptions({ name: 'StationsAnalysisDayStats' })

const message = useMessage()

const loading = ref(false)
const exportLoading = ref(false)
const total = ref(0)
const queryFormRef = ref()
const queryParams = reactive({
	pageNo: 1,
	pageSize: 10,
	agentName: '',
	stationId: '',
	pileCode: '',
	plateNo: '',
	deviceType: '',
	chargeType: '',
	thirdPlatform: '',
	startType: '',
	dateRange: [] as string[]
})

const allColumns = [
	{ label: '日期', prop: 'date' },
	{ label: '运营商名称', prop: 'operatorName' },
	{ label: '代理商名称', prop: 'agentName' },
	{ label: '站点名称', prop: 'stationName' },
	{ label: '桩编号', prop: 'pileCode' },
	{ label: '设备类型', prop: 'deviceType' },
	{ label: '充电类型', prop: 'chargeType' },
	{ label: '第三方名称', prop: 'thirdPlatformName' },
	{ label: '启动类型', prop: 'startType' },
	{ label: '车牌号', prop: 'plateNo' }
]

const selectedColumnProps = ref(allColumns.map((item) => item.prop))
const visibleColumns = computed(() =>
	allColumns.filter((item) => selectedColumnProps.value.includes(item.prop))
)
const tableMinWidth = computed(() => `${Math.max(1200, visibleColumns.value.length * 150)}px`)

const sourceList = ref([
	{
		date: '2026-05-06',
		operatorName: '运营商A',
		agentName: '代理商A',
		stationName: '站点A',
		pileCode: '25010820250520001',
		deviceType: '交流桩',
		chargeType: '慢充',
		thirdPlatformName: '平台X',
		startType: '刷卡启动',
		plateNo: '粤A12345'
	},
	{
		date: '2026-05-06',
		operatorName: '运营商A',
		agentName: '代理商B',
		stationName: '站点B',
		pileCode: '25010820250520002',
		deviceType: '直流桩',
		chargeType: '快充',
		thirdPlatformName: '平台Y',
		startType: '扫码启动',
		plateNo: '粤B67890'
	},
	{
		date: '2026-05-05',
		operatorName: '运营商B',
		agentName: '代理商C',
		stationName: '站点C',
		pileCode: '25010820250520003',
		deviceType: '交流桩',
		chargeType: '慢充',
		thirdPlatformName: '无',
		startType: '远程启动',
		plateNo: '粤C95270'
	}
])

const list = ref<Record<string, any>[]>([])

const mapSelectValue = (value: string, mapper: Record<string, string>) => {
	if (!value) {
		return ''
	}
	return mapper[value] ?? value
}

const getTimeValue = (value: unknown) => {
	if (!value || typeof value !== 'string') {
		return NaN
	}
	return new Date(value.replace(/-/g, '/')).getTime()
}

const getFilteredRows = () => {
	const agentValue = mapSelectValue(queryParams.agentName, {
		'agent-a': '代理商A',
		'agent-b': '代理商B',
		'agent-c': '代理商C'
	})
	const stationValue = mapSelectValue(queryParams.stationId, {
		'station-a': '站点A',
		'station-b': '站点B',
		'station-c': '站点C'
	})
	const deviceTypeValue = mapSelectValue(queryParams.deviceType, {
		ac: '交流桩',
		dc: '直流桩'
	})
	const chargeTypeValue = mapSelectValue(queryParams.chargeType, {
		fast: '快充',
		slow: '慢充'
	})
	const thirdPlatformValue = mapSelectValue(queryParams.thirdPlatform, {
		'platform-x': '平台X',
		'platform-y': '平台Y',
		none: '无'
	})
	const startTypeValue = mapSelectValue(queryParams.startType, {
		card: '刷卡启动',
		scan: '扫码启动',
		remote: '远程启动'
	})

	const [rangeStart, rangeEnd] = queryParams.dateRange || []
	const rangeStartTime = getTimeValue(rangeStart)
	const rangeEndTime = getTimeValue(rangeEnd)

	return sourceList.value.filter((row) => {
		if (agentValue && row.agentName !== agentValue) return false
		if (stationValue && row.stationName !== stationValue) return false
		if (queryParams.pileCode && !String(row.pileCode || '').includes(queryParams.pileCode)) return false
		if (queryParams.plateNo && !String(row.plateNo || '').includes(queryParams.plateNo)) return false
		if (deviceTypeValue && row.deviceType !== deviceTypeValue) return false
		if (chargeTypeValue && row.chargeType !== chargeTypeValue) return false
		if (thirdPlatformValue && row.thirdPlatformName !== thirdPlatformValue) return false
		if (startTypeValue && row.startType !== startTypeValue) return false

		if (!Number.isNaN(rangeStartTime) && !Number.isNaN(rangeEndTime)) {
			const rowTime = getTimeValue(row.date)
			if (Number.isNaN(rowTime) || rowTime < rangeStartTime || rowTime > rangeEndTime) {
				return false
			}
		}
		return true
	})
}

const getList = async () => {
	loading.value = true
	try {
		const filteredRows = getFilteredRows()
		total.value = filteredRows.length
		const start = (queryParams.pageNo - 1) * queryParams.pageSize
		const end = start + queryParams.pageSize
		list.value = filteredRows.slice(start, end)
	} finally {
		loading.value = false
	}
}

const handleQuery = () => {
	queryParams.pageNo = 1
	getList()
}

const formatCell = (value: unknown) => {
	if (value === undefined || value === null || value === '') {
		return '-'
	}
	return value
}

const handleExport = async () => {
	exportLoading.value = true
	try {
		const filteredRows = getFilteredRows()
		if (!filteredRows.length) {
			message.warning('暂无可导出的筛选数据')
			return
		}
		if (!visibleColumns.value.length) {
			message.warning('请先选择至少一个导出表头')
			return
		}

		const exportRows = filteredRows.map((row) => {
			const exportRow: Record<string, unknown> = {}
			visibleColumns.value.forEach((column) => {
				exportRow[column.label] = formatCell(row[column.prop])
			})
			return exportRow
		})

		const worksheet = XLSX.utils.json_to_sheet(exportRows)
		worksheet['!cols'] = visibleColumns.value.map((column) => ({
			wch: Math.min(36, Math.max(12, column.label.length * 2))
		}))
		const workbook = XLSX.utils.book_new()
		XLSX.utils.book_append_sheet(workbook, worksheet, '日统计')
		const timestamp = new Date().toISOString().slice(0, 19).replace(/[T:-]/g, '')
		XLSX.writeFile(workbook, `日统计_${timestamp}.xlsx`)
		message.success(`已导出 ${filteredRows.length} 条数据`)
	} finally {
		exportLoading.value = false
	}
}

onMounted(() => {
	getList()
})
</script>

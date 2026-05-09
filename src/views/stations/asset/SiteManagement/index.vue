<template>
  <ContentWrap>
    <el-form :inline="true" :model="queryParams" class="-mb-15px" label-width="110px">
      <el-form-item label="桩群名称" prop="groupName">
        <el-input
          v-model="queryParams.groupName"
          class="!w-220px"
          clearable
          placeholder="请输入桩群名称"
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
      <el-form-item label="地址" prop="address">
        <el-input
          v-model="queryParams.address"
          class="!w-220px"
          clearable
          placeholder="请输入地址"
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="站点类型" prop="siteType">
        <el-select
          v-model="queryParams.siteType"
          class="!w-220px"
          clearable
          placeholder="全部站点类型"
        >
          <el-option label="交流站点" value="交流站点" />
          <el-option label="直流站点" value="直流站点" />
          <el-option label="十路站点" value="十路站点" />
          <el-option label="充电柜站点" value="充电柜站点" />
          <el-option label="换电柜站点" value="换电柜站点" />
        </el-select>
      </el-form-item>
      <el-form-item label="站点标签" prop="siteTag">
        <el-select
          v-model="queryParams.siteTag"
          class="!w-220px"
          clearable
          placeholder="全部站点标签"
        >
          <el-option label="慢充" value="慢充" />
          <el-option label="快充" value="快充" />
          <el-option label="超充" value="超充" />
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
      <el-table-column label="所属商户名" align="center" prop="merchantName" min-width="140" />
      <el-table-column label="桩群名" align="center" prop="groupName" min-width="140" />
      <el-table-column label="设备数量" align="center" prop="deviceCount" min-width="100" />
      <el-table-column label="枪数量" align="center" prop="gunCount" min-width="90" />
      <el-table-column label="站点类型" align="center" prop="siteType" min-width="130" />
      <el-table-column label="站点标签" align="center" prop="siteTag" min-width="100" />
      <el-table-column label="所在地区" align="center" prop="region" min-width="180" />
      <el-table-column label="开放时间" align="center" prop="openTime" min-width="150" />
      <el-table-column label="服务电话" align="center" prop="servicePhone" min-width="130" />
      <el-table-column label="是否穷" align="center" prop="isPoor" min-width="90" />
      <el-table-column label="操作" align="center" min-width="360" fixed="right">
        <template #default="scope">
          <el-button link type="primary" @click="handleSetting(scope.row)">设置</el-button>
          <el-button link type="primary" @click="handleDistribution(scope.row)">分组</el-button>
          <el-button link type="warning" @click="handleThirdParty(scope.row)">第三方设置</el-button>
          <el-button link type="primary" @click="handlePrice(scope.row)">设置电价</el-button>
          <el-button link type="success" @click="handleQrcode(scope.row)">二维码</el-button>
          <el-button link type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </ContentWrap>

  <el-dialog v-model="dialogVisible" :title="dialogTitle" width="900px" append-to-body>
    <el-form ref="formRef" :model="formData" :rules="formRules" label-width="120px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="名称" prop="name">
            <el-input v-model="formData.name" placeholder="请输入名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="是否启用" prop="enabled">
            <el-select v-model="formData.enabled" class="!w-full" placeholder="请选择是否启用">
              <el-option label="启用" value="启用" />
              <el-option label="禁用" value="禁用" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="站点类型" prop="siteType">
            <el-select v-model="formData.siteType" class="!w-full" placeholder="请选择站点类型">
              <el-option label="交流站点" value="交流站点" />
              <el-option label="直流站点" value="直流站点" />
              <el-option label="十路站点" value="十路站点" />
              <el-option label="充电柜站点" value="充电柜站点" />
              <el-option label="换电柜站点" value="换电柜站点" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="站点标签" prop="siteTag">
            <el-select v-model="formData.siteTag" class="!w-full" placeholder="请选择站点标签">
              <el-option label="慢充" value="慢充" />
              <el-option label="快充" value="快充" />
              <el-option label="超充" value="超充" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="定位地址" prop="locationAddress">
            <div class="w-full flex gap-8px">
              <el-input
                v-model="formData.locationAddress"
                readonly
                placeholder="点击右侧按钮定位"
              />
              <el-button type="primary" plain @click="handleLocate">定位</el-button>
            </div>
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="经纬度" prop="lngLat">
            <el-input v-model="formData.lngLat" readonly placeholder="经纬度" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="商户选择" prop="merchantName">
            <el-select v-model="formData.merchantName" class="!w-full" placeholder="请选择商户">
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
          <el-form-item label="服务电话" prop="servicePhone">
            <el-input v-model="formData.servicePhone" maxlength="11" placeholder="请输入服务电话" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="开放时间" prop="openTime">
            <el-input v-model="formData.openTime" placeholder="如：00:00-23:59" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="免费停车" prop="freeParking">
            <el-radio-group v-model="formData.freeParking">
              <el-radio value="有">有</el-radio>
              <el-radio value="无">无</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="休息室" prop="lounge">
            <el-radio-group v-model="formData.lounge">
              <el-radio value="有">有</el-radio>
              <el-radio value="无">无</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="雨篷" prop="canopy">
            <el-radio-group v-model="formData.canopy">
              <el-radio value="有">有</el-radio>
              <el-radio value="无">无</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="洗车" prop="carWash">
            <el-radio-group v-model="formData.carWash">
              <el-radio value="有">有</el-radio>
              <el-radio value="无">无</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="有人值守" prop="staffOnDuty">
            <el-radio-group v-model="formData.staffOnDuty">
              <el-radio value="有">有</el-radio>
              <el-radio value="无">无</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="小程序是否展示" prop="miniProgramShow">
            <el-radio-group v-model="formData.miniProgramShow">
              <el-radio value="展示">展示</el-radio>
              <el-radio value="不展示">不展示</el-radio>
            </el-radio-group>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="站点图片">
            <el-upload
              :show-file-list="false"
              accept="image/*"
              :auto-upload="false"
              :on-change="handleSiteImageChange"
            >
              <el-button type="primary" plain>上传图片</el-button>
            </el-upload>
            <el-image
              v-if="formData.siteImageUrl"
              :src="formData.siteImageUrl"
              fit="cover"
              class="ml-10px h-72px w-72px rounded"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="营业执照">
            <el-upload
              :show-file-list="false"
              accept="image/*"
              :auto-upload="false"
              :on-change="handleLicenseImageChange"
            >
              <el-button type="primary" plain>上传图片</el-button>
            </el-upload>
            <el-image
              v-if="formData.licenseImageUrl"
              :src="formData.licenseImageUrl"
              fit="cover"
              class="ml-10px h-72px w-72px rounded"
            />
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitForm">确 定</el-button>
      <el-button @click="dialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>

  <el-dialog
    v-model="distributionDialogVisible"
    :title="distributionDialogTitle"
    width="980px"
    append-to-body
  >
    <ContentWrap>
      <el-form :inline="true" :model="distributionQueryParams" class="-mb-15px" label-width="100px">
        <el-form-item label="桩名称" prop="name">
          <el-input
            v-model="distributionQueryParams.name"
            class="!w-220px"
            clearable
            placeholder="请输入桩名称"
            @keyup.enter="handleDistributionQuery"
          />
        </el-form-item>
        <el-form-item label="充电桩ID" prop="pileId">
          <el-input
            v-model="distributionQueryParams.pileId"
            class="!w-220px"
            clearable
            placeholder="请输入充电桩ID"
            @keyup.enter="handleDistributionQuery"
          />
        </el-form-item>
        <el-form-item>
          <el-button @click="handleDistributionQuery">
            <Icon icon="ep:search" class="mr-5px" /> 搜索
          </el-button>
        </el-form-item>
      </el-form>
    </ContentWrap>
    <ContentWrap>
      <el-table :data="distributionTableData" style="width: 100%">
        <el-table-column label="编号" align="center" prop="id" min-width="80" sortable />
        <el-table-column label="名称" align="center" prop="name" min-width="160" sortable />
        <el-table-column label="充电桩ID" align="center" prop="pileId" min-width="160" sortable />
        <el-table-column
          label="引入状态"
          align="center"
          prop="includeStatus"
          min-width="110"
          sortable
        />
        <el-table-column label="操作" align="center" min-width="160">
          <template #default="scope">
            <el-button
              link
              type="primary"
              :disabled="scope.row.includeStatus === '已引入'"
              @click="handleIntroduce(scope.row)"
            >
              引入
            </el-button>
            <el-button
              link
              type="danger"
              :disabled="scope.row.includeStatus !== '已引入'"
              @click="handleRemove(scope.row)"
            >
              移除
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </ContentWrap>
  </el-dialog>

  <el-dialog
    v-model="thirdPartyDialogVisible"
    :title="thirdPartyDialogTitle"
    width="900px"
    append-to-body
  >
    <el-form
      ref="thirdPartyFormRef"
      :model="thirdPartyFormData"
      :rules="thirdPartyFormRules"
      label-width="140px"
    >
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="营业执照编码" prop="businessLicenseCode">
            <el-input
              v-model="thirdPartyFormData.businessLicenseCode"
              placeholder="请输入营业执照编码"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="接入第三方" prop="accessThirdParty">
            <el-select
              v-model="thirdPartyFormData.accessThirdParty"
              class="!w-full"
              placeholder="请选择"
            >
              <el-option label="是" value="是" />
              <el-option label="否" value="否" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="辖区编码" prop="districtCode">
            <el-input v-model="thirdPartyFormData.districtCode" placeholder="请输入辖区编码" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="服务电话" prop="servicePhone">
            <el-input
              v-model="thirdPartyFormData.servicePhone"
              maxlength="11"
              placeholder="请输入服务电话"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="站点类型" prop="siteCategory">
            <el-select
              v-model="thirdPartyFormData.siteCategory"
              class="!w-full"
              placeholder="请选择站点类型"
            >
              <el-option label="公共" value="公共" />
              <el-option label="个人" value="个人" />
              <el-option label="公交" value="公交" />
              <el-option label="环卫" value="环卫" />
              <el-option label="物流" value="物流" />
              <el-option label="出租车" value="出租车" />
              <el-option label="其他" value="其他" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="站点状态" prop="siteStatus">
            <el-select
              v-model="thirdPartyFormData.siteStatus"
              class="!w-full"
              placeholder="请选择站点状态"
            >
              <el-option label="位置" value="位置" />
              <el-option label="建设中" value="建设中" />
              <el-option label="关闭下限" value="关闭下限" />
              <el-option label="维护中" value="维护中" />
              <el-option label="正常" value="正常" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="车位数量" prop="parkingSpaceCount">
            <el-input-number
              v-model="thirdPartyFormData.parkingSpaceCount"
              :min="0"
              :precision="0"
              class="!w-full"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="建设场所" prop="constructionPlace">
            <el-select
              v-model="thirdPartyFormData.constructionPlace"
              class="!w-full"
              placeholder="请选择建设场所"
            >
              <el-option label="居民区" value="居民区" />
              <el-option label="公共机构" value="公共机构" />
              <el-option label="企事业单位" value="企事业单位" />
              <el-option label="写字楼" value="写字楼" />
              <el-option label="工业园区" value="工业园区" />
              <el-option label="交通枢纽" value="交通枢纽" />
              <el-option label="大型文体设施" value="大型文体设施" />
              <el-option label="城市绿地" value="城市绿地" />
              <el-option label="大型建筑配建停车场" value="大型建筑配建停车场" />
              <el-option label="路边停车位" value="路边停车位" />
              <el-option label="城际高速服务区" value="城际高速服务区" />
              <el-option label="其他" value="其他" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="是否引入第三方规则" prop="useThirdPartyRule">
            <el-select
              v-model="thirdPartyFormData.useThirdPartyRule"
              class="!w-full"
              placeholder="请选择"
            >
              <el-option label="是" value="是" />
              <el-option label="否" value="否" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="电站电价" prop="stationElectricPrice">
            <el-input
              v-model="thirdPartyFormData.stationElectricPrice"
              placeholder="请输入电站电价"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="电站服务费" prop="stationServiceFee">
            <el-input
              v-model="thirdPartyFormData.stationServiceFee"
              placeholder="请输入电站服务费"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="是否支持预约" prop="supportReservation">
            <el-select
              v-model="thirdPartyFormData.supportReservation"
              class="!w-full"
              placeholder="请选择"
            >
              <el-option label="是" value="是" />
              <el-option label="否" value="否" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="停车规则" prop="parkingRule">
            <el-input v-model="thirdPartyFormData.parkingRule" placeholder="请输入停车规则" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="停车费描述" prop="parkingFeeDesc">
            <el-input v-model="thirdPartyFormData.parkingFeeDesc" placeholder="请输入停车费描述" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="支付方式" prop="payMethod">
            <el-input v-model="thirdPartyFormData.payMethod" placeholder="请输入支付方式" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="供电局用户编号" prop="powerBureauUserNo">
            <el-input
              v-model="thirdPartyFormData.powerBureauUserNo"
              placeholder="请输入供电局用户编号"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="供电类型" prop="powerSupplyType">
            <el-select
              v-model="thirdPartyFormData.powerSupplyType"
              class="!w-full"
              placeholder="请选择供电类型"
            >
              <el-option label="直供" value="直供" />
              <el-option label="转供" value="转供" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="表号" prop="meterNo">
            <el-input v-model="thirdPartyFormData.meterNo" placeholder="请输入表号" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="外电功率" prop="externalPower">
            <el-input v-model="thirdPartyFormData.externalPower" placeholder="请输入外电功率" />
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="充电站全省唯一备案号" prop="provinceRecordNo">
            <el-input
              v-model="thirdPartyFormData.provinceRecordNo"
              placeholder="请输入充电站全省唯一备案号"
            />
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitThirdPartyForm">确 定</el-button>
      <el-button @click="thirdPartyDialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>

  <el-dialog v-model="priceDialogVisible" :title="priceDialogTitle" width="620px" append-to-body>
    <el-form ref="priceFormRef" :model="priceFormData" :rules="priceFormRules" label-width="120px">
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
          <el-option label="节假日模板" value="节假日模板" />
        </el-select>
      </el-form-item>
      <el-form-item label="下发类型" prop="issueType">
        <el-select v-model="priceFormData.issueType" class="!w-full" placeholder="请选择下发类型">
          <el-option label="两位小数下发" value="两位小数下发" />
          <el-option label="四位小数下发" value="四位小数下发" />
        </el-select>
      </el-form-item>
      <el-form-item label="电价类型" prop="priceType">
        <el-select v-model="priceFormData.priceType" class="!w-full" placeholder="请选择电价类型">
          <el-option label="普通电价(适合充电桩)" value="普通电价(适合充电桩)" />
          <el-option
            label="功率电价(使用十路慢充及充电柜)"
            value="功率电价(使用十路慢充及充电柜)"
          />
        </el-select>
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="submitPriceForm">下发电价</el-button>
      <el-button @click="priceDialogVisible = false">取 消</el-button>
    </template>
  </el-dialog>

  <el-dialog v-model="qrcodeDialogVisible" :title="qrcodeDialogTitle" width="560px" append-to-body>
    <el-form
      ref="qrcodeFormRef"
      :model="qrcodeFormData"
      :rules="qrcodeFormRules"
      label-width="110px"
    >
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
import type { UploadFile, UploadFiles } from 'element-plus'
import { FormRules } from 'element-plus'

defineOptions({ name: 'StationsAssetSiteManagement' })

interface SiteItem {
  id: number
  merchantName: string
  groupName: string
  deviceCount: number
  gunCount: number
  siteType: string
  siteTag: string
  region: string
  openTime: string
  servicePhone: string
  isPoor: string
  agentName: string
  address: string
  enabled: string
  locationAddress: string
  lngLat: string
  freeParking: string
  lounge: string
  canopy: string
  carWash: string
  staffOnDuty: string
  miniProgramShow: string
  siteImageUrl: string
  licenseImageUrl: string
}

interface SiteFormData {
  id: number | undefined
  name: string
  enabled: string
  siteType: string
  siteTag: string
  locationAddress: string
  lngLat: string
  merchantName: string
  agentName: string
  servicePhone: string
  openTime: string
  freeParking: string
  lounge: string
  canopy: string
  carWash: string
  staffOnDuty: string
  miniProgramShow: string
  siteImageUrl: string
  licenseImageUrl: string
}

interface DistributionPileItem {
  id: number
  name: string
  pileId: string
  includeStatus: string
}

interface ThirdPartySiteFormData {
  siteId: number | undefined
  businessLicenseCode: string
  accessThirdParty: string
  districtCode: string
  servicePhone: string
  siteCategory: string
  siteStatus: string
  parkingSpaceCount: number
  constructionPlace: string
  useThirdPartyRule: string
  stationElectricPrice: string
  stationServiceFee: string
  supportReservation: string
  parkingRule: string
  parkingFeeDesc: string
  payMethod: string
  powerBureauUserNo: string
  powerSupplyType: string
  meterNo: string
  externalPower: string
  provinceRecordNo: string
}

interface PriceSettingFormData {
  siteId: number | undefined
  name: string
  priceTemplate: string
  issueType: string
  priceType: string
}

interface QrcodeIssueFormData {
  siteId: number | undefined
  qrcodeString: string
}

const message = useMessage()

const agentOptions = ['宁夏北斗代理商', '银川智行代理商', '西北畅行代理商']
const merchantOptions = ['双湖站东区商户', '双湖站西区商户', '双湖站北区商户']

const queryParams = reactive({
  groupName: '',
  agentName: '',
  address: '',
  siteType: '',
  siteTag: ''
})

const sourceList = ref<SiteItem[]>([
  {
    id: 1,
    merchantName: '双湖站东区商户',
    groupName: '东区桩群',
    deviceCount: 12,
    gunCount: 24,
    siteType: '直流站点',
    siteTag: '快充',
    region: '宁夏 银川 金凤区',
    openTime: '00:00-23:59',
    servicePhone: '13800000001',
    isPoor: '否',
    agentName: '宁夏北斗代理商',
    address: '双湖站东区停车场',
    enabled: '启用',
    locationAddress: '双湖站东区停车场',
    lngLat: '106.23112, 38.48732',
    freeParking: '有',
    lounge: '有',
    canopy: '有',
    carWash: '无',
    staffOnDuty: '有',
    miniProgramShow: '展示',
    siteImageUrl: '',
    licenseImageUrl: ''
  },
  {
    id: 2,
    merchantName: '双湖站西区商户',
    groupName: '西区桩群',
    deviceCount: 8,
    gunCount: 12,
    siteType: '交流站点',
    siteTag: '慢充',
    region: '宁夏 银川 西夏区',
    openTime: '06:00-23:00',
    servicePhone: '13800000002',
    isPoor: '否',
    agentName: '银川智行代理商',
    address: '双湖站西区入口处',
    enabled: '启用',
    locationAddress: '双湖站西区入口处',
    lngLat: '106.17823, 38.49913',
    freeParking: '无',
    lounge: '无',
    canopy: '有',
    carWash: '有',
    staffOnDuty: '无',
    miniProgramShow: '展示',
    siteImageUrl: '',
    licenseImageUrl: ''
  }
])

const tableData = ref<SiteItem[]>([])
const dialogVisible = ref(false)
const dialogTitle = ref('')
const formRef = ref()
const distributionDialogVisible = ref(false)
const distributionDialogTitle = ref('')
const currentDistributionSiteId = ref<number | undefined>(undefined)

const distributionQueryParams = reactive({
  name: '',
  pileId: ''
})

const distributionSourceList = ref<DistributionPileItem[]>([
  { id: 1, name: '东区1号桩', pileId: 'PILE-001', includeStatus: '已引入' },
  { id: 2, name: '东区2号桩', pileId: 'PILE-002', includeStatus: '未引入' },
  { id: 3, name: '西区1号桩', pileId: 'PILE-003', includeStatus: '已引入' },
  { id: 4, name: '北区快充桩', pileId: 'PILE-004', includeStatus: '未引入' }
])
const distributionTableData = ref<DistributionPileItem[]>([])
const thirdPartyDialogVisible = ref(false)
const thirdPartyDialogTitle = ref('第三方设置')
const thirdPartyFormRef = ref()
const thirdPartyConfigs = ref<ThirdPartySiteFormData[]>([])
const priceDialogVisible = ref(false)
const priceDialogTitle = ref('设置电价')
const priceFormRef = ref()
const priceConfigs = ref<PriceSettingFormData[]>([])
const qrcodeDialogVisible = ref(false)
const qrcodeDialogTitle = ref('二维码下发')
const qrcodeFormRef = ref()

const thirdPartyFormData = reactive<ThirdPartySiteFormData>({
  siteId: undefined,
  businessLicenseCode: '',
  accessThirdParty: '否',
  districtCode: '',
  servicePhone: '',
  siteCategory: '公共',
  siteStatus: '正常',
  parkingSpaceCount: 0,
  constructionPlace: '居民区',
  useThirdPartyRule: '否',
  stationElectricPrice: '',
  stationServiceFee: '',
  supportReservation: '是',
  parkingRule: '',
  parkingFeeDesc: '',
  payMethod: '',
  powerBureauUserNo: '',
  powerSupplyType: '直供',
  meterNo: '',
  externalPower: '',
  provinceRecordNo: ''
})

const thirdPartyFormRules = reactive<FormRules>({
  servicePhone: [{ pattern: /^$|^1\d{10}$/, message: '请输入正确的11位服务电话', trigger: 'blur' }]
})

const priceFormData = reactive<PriceSettingFormData>({
  siteId: undefined,
  name: '',
  priceTemplate: '',
  issueType: '',
  priceType: ''
})

const priceFormRules = reactive<FormRules>({
  priceTemplate: [{ required: true, message: '电价模板不能为空', trigger: 'change' }],
  issueType: [{ required: true, message: '下发类型不能为空', trigger: 'change' }],
  priceType: [{ required: true, message: '电价类型不能为空', trigger: 'change' }]
})

const qrcodeFormData = reactive<QrcodeIssueFormData>({
  siteId: undefined,
  qrcodeString: ''
})

const qrcodeFormRules = reactive<FormRules>({
  qrcodeString: [{ required: true, message: '二维码字符串不能为空', trigger: 'blur' }]
})

const formData = reactive<SiteFormData>({
  id: undefined,
  name: '',
  enabled: '启用',
  siteType: '交流站点',
  siteTag: '慢充',
  locationAddress: '',
  lngLat: '',
  merchantName: '',
  agentName: '',
  servicePhone: '',
  openTime: '00:00-23:59',
  freeParking: '无',
  lounge: '无',
  canopy: '无',
  carWash: '无',
  staffOnDuty: '无',
  miniProgramShow: '展示',
  siteImageUrl: '',
  licenseImageUrl: ''
})

const formRules = reactive<FormRules>({
  name: [{ required: true, message: '名称不能为空', trigger: 'blur' }],
  enabled: [{ required: true, message: '是否启用不能为空', trigger: 'change' }],
  siteType: [{ required: true, message: '站点类型不能为空', trigger: 'change' }],
  siteTag: [{ required: true, message: '站点标签不能为空', trigger: 'change' }],
  locationAddress: [{ required: true, message: '定位地址不能为空', trigger: 'change' }],
  lngLat: [{ required: true, message: '经纬度不能为空', trigger: 'change' }],
  merchantName: [{ required: true, message: '商户选择不能为空', trigger: 'change' }],
  servicePhone: [
    { required: true, message: '服务电话不能为空', trigger: 'blur' },
    { pattern: /^1\d{10}$/, message: '请输入正确的11位服务电话', trigger: 'blur' }
  ],
  openTime: [{ required: true, message: '开放时间不能为空', trigger: 'blur' }],
  freeParking: [{ required: true, message: '免费停车不能为空', trigger: 'change' }],
  lounge: [{ required: true, message: '休息室不能为空', trigger: 'change' }],
  canopy: [{ required: true, message: '雨篷不能为空', trigger: 'change' }],
  carWash: [{ required: true, message: '洗车不能为空', trigger: 'change' }],
  staffOnDuty: [{ required: true, message: '有人值守不能为空', trigger: 'change' }],
  miniProgramShow: [{ required: true, message: '小程序是否展示不能为空', trigger: 'change' }]
})

const filteredList = computed(() => {
  const groupName = queryParams.groupName.trim()
  const address = queryParams.address.trim()

  return sourceList.value.filter((item) => {
    if (groupName && !item.groupName.includes(groupName)) return false
    if (queryParams.agentName && item.agentName !== queryParams.agentName) return false
    if (address && !item.address.includes(address)) return false
    if (queryParams.siteType && item.siteType !== queryParams.siteType) return false
    if (queryParams.siteTag && item.siteTag !== queryParams.siteTag) return false
    return true
  })
})

const syncTableData = () => {
  tableData.value = [...filteredList.value]
}

const handleQuery = () => {
  syncTableData()
}

const resetForm = () => {
  formData.id = undefined
  formData.name = ''
  formData.enabled = '启用'
  formData.siteType = '交流站点'
  formData.siteTag = '慢充'
  formData.locationAddress = ''
  formData.lngLat = ''
  formData.merchantName = ''
  formData.agentName = ''
  formData.servicePhone = ''
  formData.openTime = '00:00-23:59'
  formData.freeParking = '无'
  formData.lounge = '无'
  formData.canopy = '无'
  formData.carWash = '无'
  formData.staffOnDuty = '无'
  formData.miniProgramShow = '展示'
  formData.siteImageUrl = ''
  formData.licenseImageUrl = ''
}

const handleCreate = () => {
  dialogTitle.value = '新增站点'
  resetForm()
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSetting = (row: SiteItem) => {
  dialogTitle.value = '设置站点'
  resetForm()
  formData.id = row.id
  formData.name = row.groupName
  formData.enabled = row.enabled
  formData.siteType = row.siteType
  formData.siteTag = row.siteTag
  formData.locationAddress = row.locationAddress
  formData.lngLat = row.lngLat
  formData.merchantName = row.merchantName
  formData.agentName = row.agentName
  formData.servicePhone = row.servicePhone
  formData.openTime = row.openTime
  formData.freeParking = row.freeParking
  formData.lounge = row.lounge
  formData.canopy = row.canopy
  formData.carWash = row.carWash
  formData.staffOnDuty = row.staffOnDuty
  formData.miniProgramShow = row.miniProgramShow
  formData.siteImageUrl = row.siteImageUrl
  formData.licenseImageUrl = row.licenseImageUrl
  dialogVisible.value = true
  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleDistribution = (row: SiteItem) => {
  currentDistributionSiteId.value = row.id
  distributionDialogTitle.value = `分组 - ${row.groupName}`
  distributionQueryParams.name = ''
  distributionQueryParams.pileId = ''
  distributionDialogVisible.value = true
  syncDistributionTableData()
}

const handleThirdParty = (row: SiteItem) => {
  thirdPartyDialogTitle.value = `第三方设置 - ${row.groupName}`
  const existed = thirdPartyConfigs.value.find((item) => item.siteId === row.id)
  if (existed) {
    Object.assign(thirdPartyFormData, existed)
  } else {
    Object.assign(thirdPartyFormData, {
      siteId: row.id,
      businessLicenseCode: '',
      accessThirdParty: '否',
      districtCode: '',
      servicePhone: row.servicePhone,
      siteCategory: '公共',
      siteStatus: '正常',
      parkingSpaceCount: row.gunCount,
      constructionPlace: '居民区',
      useThirdPartyRule: '否',
      stationElectricPrice: '',
      stationServiceFee: '',
      supportReservation: '是',
      parkingRule: '',
      parkingFeeDesc: '',
      payMethod: '',
      powerBureauUserNo: '',
      powerSupplyType: '直供',
      meterNo: '',
      externalPower: '',
      provinceRecordNo: ''
    })
  }
  thirdPartyDialogVisible.value = true
  nextTick(() => {
    thirdPartyFormRef.value?.clearValidate()
  })
}

const submitThirdPartyForm = async () => {
  await thirdPartyFormRef.value?.validate()
  if (!thirdPartyFormData.siteId) {
    message.warning('站点标识缺失，无法保存')
    return
  }
  const payload = { ...thirdPartyFormData }
  const index = thirdPartyConfigs.value.findIndex((item) => item.siteId === payload.siteId)
  if (index > -1) {
    thirdPartyConfigs.value[index] = payload
  } else {
    thirdPartyConfigs.value.push(payload)
  }
  thirdPartyDialogVisible.value = false
  message.success('第三方设置保存成功')
}

const handlePrice = (row: SiteItem) => {
  priceDialogTitle.value = `设置电价 - ${row.groupName}`
  const existed = priceConfigs.value.find((item) => item.siteId === row.id)
  if (existed) {
    Object.assign(priceFormData, existed)
  } else {
    Object.assign(priceFormData, {
      siteId: row.id,
      name: row.groupName,
      priceTemplate: '',
      issueType: '',
      priceType: ''
    })
  }
  priceDialogVisible.value = true
  nextTick(() => {
    priceFormRef.value?.clearValidate()
  })
}

const submitPriceForm = async () => {
  await priceFormRef.value?.validate()
  if (!priceFormData.siteId) {
    message.warning('站点标识缺失，无法下发电价')
    return
  }
  const payload = { ...priceFormData }
  const index = priceConfigs.value.findIndex((item) => item.siteId === payload.siteId)
  if (index > -1) {
    priceConfigs.value[index] = payload
  } else {
    priceConfigs.value.push(payload)
  }
  priceDialogVisible.value = false
  message.success('下发电价成功')
}

const handleQrcode = (row: SiteItem) => {
  qrcodeDialogTitle.value = `二维码下发 - ${row.groupName}`
  qrcodeFormData.siteId = row.id
  qrcodeFormData.qrcodeString = ''
  qrcodeDialogVisible.value = true
  nextTick(() => {
    qrcodeFormRef.value?.clearValidate()
  })
}

const submitQrcodeForm = async () => {
  await qrcodeFormRef.value?.validate()
  if (!qrcodeFormData.siteId) {
    message.warning('站点标识缺失，无法下发二维码')
    return
  }
  qrcodeDialogVisible.value = false
  message.success('二维码下发成功')
}

const handleDelete = async (id: number) => {
  try {
    await message.delConfirm('确认删除该站点信息？')
    sourceList.value = sourceList.value.filter((item) => item.id !== id)
    syncTableData()
    message.success('删除成功')
  } catch {}
}

const filteredDistributionList = computed(() => {
  const name = distributionQueryParams.name.trim()
  const pileId = distributionQueryParams.pileId.trim()
  return distributionSourceList.value.filter((item) => {
    if (name && !item.name.includes(name)) return false
    if (pileId && !item.pileId.includes(pileId)) return false
    return true
  })
})

const syncDistributionTableData = () => {
  distributionTableData.value = [...filteredDistributionList.value]
}

const handleDistributionQuery = () => {
  syncDistributionTableData()
}

const handleIntroduce = async (row: DistributionPileItem) => {
  try {
    await message.confirm(`确认引入充电桩【${row.name}】吗？`)
    distributionSourceList.value = distributionSourceList.value.map((item) =>
      item.id === row.id ? { ...item, includeStatus: '已引入' } : item
    )
    syncDistributionTableData()
    message.success('引入成功')
  } catch {}
}

const handleRemove = async (row: DistributionPileItem) => {
  try {
    await message.confirm(`确认移除充电桩【${row.name}】吗？`)
    distributionSourceList.value = distributionSourceList.value.map((item) =>
      item.id === row.id ? { ...item, includeStatus: '未引入' } : item
    )
    syncDistributionTableData()
    message.success('移除成功')
  } catch {}
}

const handleLocate = () => {
  formData.locationAddress = '银川市金凤区双湖充电站'
  formData.lngLat = '106.23789, 38.49522'
}

const toPreviewUrl = (file: UploadFile) => {
  if (file.raw) {
    return URL.createObjectURL(file.raw)
  }
  return ''
}

const handleSiteImageChange = (uploadFile: UploadFile, _uploadFiles: UploadFiles) => {
  formData.siteImageUrl = toPreviewUrl(uploadFile)
}

const handleLicenseImageChange = (uploadFile: UploadFile, _uploadFiles: UploadFiles) => {
  formData.licenseImageUrl = toPreviewUrl(uploadFile)
}

const submitForm = async () => {
  await formRef.value?.validate()

  const payload: SiteItem = {
    id: formData.id ?? Date.now(),
    merchantName: formData.merchantName,
    groupName: formData.name,
    deviceCount: formData.id
      ? sourceList.value.find((i) => i.id === formData.id)?.deviceCount || 0
      : 0,
    gunCount: formData.id ? sourceList.value.find((i) => i.id === formData.id)?.gunCount || 0 : 0,
    siteType: formData.siteType,
    siteTag: formData.siteTag,
    region: formData.locationAddress,
    openTime: formData.openTime,
    servicePhone: formData.servicePhone,
    isPoor: '否',
    agentName: formData.agentName,
    address: formData.locationAddress,
    enabled: formData.enabled,
    locationAddress: formData.locationAddress,
    lngLat: formData.lngLat,
    freeParking: formData.freeParking,
    lounge: formData.lounge,
    canopy: formData.canopy,
    carWash: formData.carWash,
    staffOnDuty: formData.staffOnDuty,
    miniProgramShow: formData.miniProgramShow,
    siteImageUrl: formData.siteImageUrl,
    licenseImageUrl: formData.licenseImageUrl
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

watch(
  filteredList,
  () => {
    syncTableData()
  },
  { immediate: true }
)

watch(
  filteredDistributionList,
  () => {
    if (distributionDialogVisible.value) {
      syncDistributionTableData()
    }
  },
  { immediate: true }
)
</script>

# ChongChongYouDian API Documentation (Synced from api.json)

> Generated on: 2026-05-08 HAR entries: 109, Unique endpoints: 21

## Basic Info

- Base URL: `https://www.chongchongyoudian.cn`
- HTTP Method: `POST`
- Content-Type: `application/json`

## Request Headers (Example)

```http
token: xxxxxxxxxxxxx
Content-Type: application/json
Accept: application/json, text/plain, */*
```

## Common Response Schema

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

## Endpoint Overview

| No. | Name | Method | Path | Sample Count |
| --- | --- | --- | --- | --- |
| 1 | Get Charging Card List | POST | `/main/car/getCardList` | 2 |
| 2 | Get Card Recharge List | POST | `/main/car/getCardRechargeList` | 2 |
| 3 | Get Vehicle List | POST | `/main/car/getVehicleList` | 3 |
| 4 | Get Station Utilization Rate | POST | `/main/chart/getStationUtilizationRate` | 8 |
| 5 | Get Fee Statistics | POST | `/main/chart/getStatisticsFee` | 2 |
| 6 | Get Kwh Statistics | POST | `/main/chart/getStatisticsKwh` | 2 |
| 7 | Get Bus Company List | POST | `/main/equipment/getBusCompanyList` | 6 |
| 8 | Get Car Park List | POST | `/main/equipment/getCarParkList` | 3 |
| 9 | Get Group List | POST | `/main/equipment/getGroupList` | 2 |
| 10 | Get Device List | POST | `/main/equipment/getIedList` | 2 |
| 11 | Get Daily Chart | POST | `/main/main/getChartDay` | 2 |
| 12 | Get Group State Summary | POST | `/main/main/getIedGroupAllState` | 2 |
| 13 | Get Charge Record List | POST | `/main/manage/getChargeRecordList` | 1 |
| 14 | Get Charge Record Summary | POST | `/main/manage/getChargeRecordSummaryList` | 2 |
| 15 | Get IED Group CEC List | POST | `/main/manage/getIEDGroupCecList` | 2 |
| 16 | Get Invoice List | POST | `/main/manage/getInvoiceList` | 2 |
| 17 | Get Price Template List | POST | `/main/manage/getPriceTemplateList` | 2 |
| 18 | Get Transfer Record List | POST | `/main/manage/getTransferRecordList` | 1 |
| 19 | Query Data Model | POST | `/main/manage/query_data_model` | 61 |
| 20 | Get Station Realtime Data | POST | `/main/monitor/getStationRealTime` | 1 |
| 21 | Find Operator Agent Select All | POST | `/main/operators/findTowAgentSelectAll` | 1 |

---

# 1. Get Charging Card List

## Endpoint

`POST /main/car/getCardList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "pageNum": 1,
  "pageSize": 10,
  "cardNo": "",
  "status": "",
  "phone": "",
  "cardName": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "summary": null,
    "total": 0,
    "list": []
  }
}
```

---

# 2. Get Card Recharge List

## Endpoint

`POST /main/car/getCardRechargeList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "cardNo": "",
  "stationId": 159,
  "agentId": 2389,
  "pageNum": 1,
  "pageSize": 10,
  "order_str": "desc",
  "startTime": "2026-04-07 00:00:00",
  "endTime": "2026-05-08 23:59:59"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 0,
    "list": []
  }
}
```

---

# 3. Get Vehicle List

## Endpoint

`POST /main/car/getVehicleList`

- Sample count: 3
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "selfSerial": "",
  "cardNo": "",
  "vehiclePlate": "",
  "companyId": "",
  "status": "",
  "pageNum": 1,
  "pageSize": 10,
  "vin": "",
  "groupId": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 0,
    "list": []
  }
}
```

---

# 4. Get Station Utilization Rate

## Endpoint

`POST /main/chart/getStationUtilizationRate`

- Sample count: 8
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "groupId": "",
  "typeId": "1",
  "time": "2026-05"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "chargeStatistics": {
      "id": "AGENT2389@D2026_5_8",
      "kwh": 0,
      "kwhWX": 0,
      "seconds": 0,
      "usedRate": 0,
      "fee": 0,
      "feeWX": 0,
      "kWh_wlk": null,
      "fee_wlk": null,
      "kwhAlipay": null,
      "feeAlipay": null,
      "chargeServiceFee": null,
      "chargeTimes": 0,
      "time1Seconds": 0,
      "time2Seconds": 0,
      "time3Seconds": 0,
      "time4Seconds": 0,
      "time5Seconds": 0,
      "time6Seconds": 0,
      "time7Seconds": 0,
      "time8Seconds": 0,
      "time9Seconds": 0,
      "time10Seconds": 0,
      "time11Seconds": 0,
      "time12Seconds": 0,
      "time13Seconds": 0,
      "time14Seconds": 0,
      "time15Seconds": 0,
      "time16Seconds": 0,
      "time17Seconds": 0,
      "time18Seconds": 0,
      "time19Seconds": 0,
      "time20Seconds": 0,
      "time21Seconds": 0,
      "time22Seconds": 0,
      "time23Seconds": 0,
      "time24Seconds": 0,
      "time1Kwh": 0,
      "time2Kwh": 0,
      "time3Kwh": 0,
      "time4Kwh": 0,
      "time5Kwh": 0,
      "time1Money": 0,
      "time2Money": 0,
      "time3Money": 0,
      "time4Money": 0,
      "time5Money": 0,
      "serviceFee": 0,
      "cardFee": null,
      "mimaFee": null
    }
  }
}
```

---

# 5. Get Fee Statistics

## Endpoint

`POST /main/chart/getStatisticsFee`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "pileGroup": "",
  "pile": "",
  "stationId": 159,
  "agentId": 2389,
  "groupId": "",
  "payType": "",
  "typeId": "1",
  "queryType": 0
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 72.73,
    "chartDataList": [
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-01"
      },
      {
        "valuefloat": 16.67,
        "timehhmmstr": "2026-05-02"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-03"
      },
      {
        "valuefloat": 13.7,
        "timehhmmstr": "2026-05-04"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-05"
      },
      {
        "valuefloat": 33.18,
        "timehhmmstr": "2026-05-06"
      },
      {
        "valuefloat": 9.18,
        "timehhmmstr": "2026-05-07"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-08"
      }
    ],
    "time": "2026年5月",
    "day": 31
  }
}
```

---

# 6. Get Kwh Statistics

## Endpoint

`POST /main/chart/getStatisticsKwh`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "pileGroup": "",
  "pile": "",
  "payType": "",
  "groupId": "",
  "typeId": "1",
  "queryType": 0
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 96.964,
    "chartDataList": [
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-01"
      },
      {
        "valuefloat": 22.228,
        "timehhmmstr": "2026-05-02"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-03"
      },
      {
        "valuefloat": 18.26,
        "timehhmmstr": "2026-05-04"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-05"
      },
      {
        "valuefloat": 44.233,
        "timehhmmstr": "2026-05-06"
      },
      {
        "valuefloat": 12.243,
        "timehhmmstr": "2026-05-07"
      },
      {
        "valuefloat": 0,
        "timehhmmstr": "2026-05-08"
      }
    ],
    "time": "2026年5月",
    "day": 31
  }
}
```

---

# 7. Get Bus Company List

## Endpoint

`POST /main/equipment/getBusCompanyList`

- Sample count: 6
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "groupId": "",
  "search": "",
  "status": "",
  "pageNum": 1,
  "pageSize": 10,
  "order_str": "asc"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 0,
    "list": []
  }
}
```

---

# 8. Get Car Park List

## Endpoint

`POST /main/equipment/getCarParkList`

- Sample count: 3
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "search": "",
  "ticketType": "",
  "online": "",
  "pageNum": 1,
  "pageSize": 10,
  "order_str": "asc",
  "groupId": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 0,
    "list": []
  }
}
```

---

# 9. Get Group List

## Endpoint

`POST /main/equipment/getGroupList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "address": "",
  "agentName": "",
  "stationId": 159,
  "agentId": 2389,
  "search": "",
  "pageNum": 1,
  "pageSize": 10,
  "groupId": "",
  "typeId": "1",
  "iedGroupType": "",
  "stationTag": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "iedtotal": 2,
    "total": 3,
    "detail": null,
    "list": [
      {
        "id": 3482,
        "stationId": 159,
        "pileName": "山西省职业鉴定中心",
        "piles": "{\"piles\": [88505, 88504]}",
        "location": "112.582687, 37.780265",
        "gdLocation": "112.582687, 37.780265",
        "address": "山西省太原市小店区龙城街道山西省职业技能鉴定中心中国海油加油站",
        "addComp": "山西省@太原市@小店区@",
        "stationName": "充充有电",
        "objType": "charge",
        "openingHours": "24小时",
        "agentId": 2389,
        "agentName": "致诚伟业能源科技有限公司",
        "serviceTel": "13623411112",
        "chargeEnable": 1,
        "image": "{\"image\": []}",
        "isPush": 0,
        "isShow": 1,
        "freeParkFlag": 1,
        "loungeFlag": 2,
        "canopyFlag": 2,
        "carWashFlag": 2,
        "hasPeopleFlag": 2,
        "isSop": 2,
        "iedGroupType": 1,
        "stationTag": 1,
        "iedTotal": 2,
        "gunCount": 2
      },
      {
        "id": 3504,
        "stationId": 159,
        "pileName": "7KW慢充桩",
        "piles": "{}",
        "location": "112.582977, 37.780408",
        "gdLocation": "112.582977, 37.780408",
        "address": "山西省太原市小店区龙城街道中国海油加油站",
        "addComp": "山西省@太原市@小店区@",
        "stationName": "充充有电",
        "objType": "charge",
        "openingHours": "24",
        "agentId": 2389,
        "agentName": "致诚伟业能源科技有限公司",
        "serviceTel": "18834195553",
        "chargeEnable": 1,
        "image": "{\"image\": []}",
        "isPush": 0,
        "isShow": 1,
        "freeParkFlag": 2,
        "loungeFlag": 2,
        "canopyFlag": 2,
        "carWashFlag": 2,
        "hasPeopleFlag": 2,
        "isSop": 2,
        "iedGroupType": 1,
        "stationTag": 1,
        "iedTotal": 0
      },
      {
        "id": 3618,
        "stationId": 159,
        "pileName": "潞城服务区",
        "piles": "{}",
        "location": "113.162502, 36.34895",
        "gdLocation": "113.162502, 36.34895",
        "address": "潞城服务区(青兰高速青岛方向)",
        "addComp": "山西省@长治市@潞城区@",
        "stationName": "充充有电",
        "objType": "charge",
        "openingHours": "24小时",
        "agentId": 2389,
        "agentName": "致诚伟业能源科技有限公司",
        "serviceTel": "13623411112",
        "chargeEnable": 1,
        "image": "{\"image\": []}",
        "isPush": 0,
        "isShow": 1,
        "freeParkFlag": 1,
        "loungeFlag": 2,
        "canopyFlag": 2,
        "carWashFlag": 2,
        "hasPeopleFlag": 2,
        "isSop": 2,
        "iedGroupType": 2,
        "stationTag": 2,
        "iedTotal": 0
      }
    ],
    "gunTotal": 2
  }
}
```

---

# 10. Get Device List

## Endpoint

`POST /main/equipment/getIedList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "pageNum": 1,
  "pageSize": 10,
  "order_str": "asc",
  "agent": "",
  "channelId": "",
  "iccid": "",
  "groupId": "",
  "search": "",
  "online": "",
  "workStatus": "",
  "typeId": "1"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 2,
    "list": [
      {
        "id": 88504,
        "channelId": "25010820250520001",
        "spaceName": "Y0108-7KW单枪交流桩",
        "stationId": 159,
        "stationName": "充充有电",
        "online": 1,
        "pilePower": "7",
        "state": 3482,
        "pileName": "山西省职业鉴定中心",
        "electricType": 1,
        "devModel": 6,
        "gunCount": 1,
        "agentId": 2389,
        "agentName": "致诚伟业能源科技有限公司",
        "typeId": 1,
        "electrovalence": "7KW充电桩-2026-02-07 16:19:29",
        "weixinQrcodUrl": "https://www.chongchongyoudian.cn/station/ccld/",
        "price": "{\"time\": \"2026-02-07 16:19:29\", \"priceTemplateId\": 3543, \"priceTemplateName\": \"7KW充电桩\"}",
        "chargeEnable": 1,
        "workStatus": 0,
        "isDualGunCharge": 0,
        "typeIdName": "电动车",
        "electricTypeName": "交流",
        "chargeEnableName": "启用",
        "isDualGunChargeName": "否",
        "enableCecName": "否"
      },
      {
        "id": 88505,
        "channelId": "25010820250520002",
        "spaceName": "Y0108-7KW单枪交流桩",
        "stationId": 159,
        "stationName": "充充有电",
        "online": 1,
        "pilePower": "7",
        "state": 3482,
        "pileName": "山西省职业鉴定中心",
        "electricType": 1,
        "devModel": 6,
        "gunCount": 1,
        "agentId": 2389,
        "agentName": "致诚伟业能源科技有限公司",
        "typeId": 1,
        "electrovalence": "7KW充电桩-2026-02-07 16:19:44",
        "weixinQrcodUrl": "https://www.chongchongyoudian.cn/station/ccld/",
        "price": "{\"time\": \"2026-02-07 16:19:44\", \"priceTemplateId\": 3543, \"priceTemplateName\": \"7KW充电桩\"}",
        "chargeEnable": 1,
        "workStatus": 0,
        "isDualGunCharge": 0,
        "typeIdName": "电动车",
        "electricTypeName": "交流",
        "chargeEnableName": "启用",
        "isDualGunChargeName": "否",
        "enableCecName": "否"
      }
    ],
    "totalGunCount": 2
  }
}
```

---

# 11. Get Daily Chart

## Endpoint

`POST /main/main/getChartDay`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389,
  "groupId": "",
  "typeId": "1"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "chartDataList": [
      {
        "kwhvalue": 0,
        "feevalue": 0,
        "count": 0,
        "timehhmmstr": "2026-05-01"
      },
      {
        "kwhvalue": 22.228,
        "feevalue": 16.67,
        "count": 1,
        "timehhmmstr": "2026-05-02"
      },
      {
        "kwhvalue": 0,
        "feevalue": 0,
        "count": 0,
        "timehhmmstr": "2026-05-03"
      },
      {
        "kwhvalue": 18.26,
        "feevalue": 13.7,
        "count": 1,
        "timehhmmstr": "2026-05-04"
      },
      {
        "kwhvalue": 0,
        "feevalue": 0,
        "count": 0,
        "timehhmmstr": "2026-05-05"
      },
      {
        "kwhvalue": 44.233,
        "feevalue": 33.18,
        "count": 4,
        "timehhmmstr": "2026-05-06"
      },
      {
        "kwhvalue": 12.243,
        "feevalue": 9.18,
        "count": 1,
        "timehhmmstr": "2026-05-07"
      },
      {
        "kwhvalue": 0,
        "feevalue": 0,
        "count": 0,
        "timehhmmstr": "2026-05-08"
      }
    ],
    "todayData": [
      {
        "fee": 0,
        "chargetimes": 0,
        "kwh": 0
      }
    ],
    "day": 31
  }
}
```

---

# 12. Get Group State Summary

## Endpoint

`POST /main/main/getIedGroupAllState`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": "159",
  "agentId": "2389",
  "groupId": "",
  "typeId": "1"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "offLine": 0,
    "freecount": 2,
    "chargecount": 0,
    "pileCount": 2,
    "count": 2,
    "errorcount": 0,
    "occupycount": 0,
    "IEDGroupCount": 3
  }
}
```

---

# 13. Get Charge Record List

## Endpoint

`POST /main/manage/getChargeRecordList`

- Sample count: 1
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "busName": "",
  "selfSerial": "",
  "agentName": "",
  "agentId": 2389,
  "search": "",
  "channelId": "",
  "cardNo": "",
  "ids": "",
  "enterprisesType": "",
  "payType": [],
  "timeType": 1,
  "typeId": "1",
  "isDiscount": "",
  "chargeType": "",
  "isSafe": "",
  "exportType": 1,
  "order_str": "desc",
  "pageNum": 1,
  "pageSize": 10,
  "carNumber": "",
  "stationId": 159,
  "operatorName": "",
  "startTime": "2026-04-07 00:00:00",
  "endTime": "2026-05-08 23:59:59.999",
  "groupId": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "summary": {
      "chargeKwh": 555.25,
      "chargeFee": 416.46,
      "safeFee": 1.5,
      "serviceFee": 138.83,
      "kwhFee": 277.63
    },
    "total": 39,
    "list": [
      {
        "ids": "2501082025052000220260507072312",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-05-07 07:23:13",
        "endTime": "2026-05-07 11:19:09",
        "chargeKwh": 12.243,
        "chargeFee": 9.18,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00018636155501_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-07 11:19:11",
        "time1": "",
        "time2": "3小时",
        "time3": "36分钟47秒",
        "time4": "19分钟9秒",
        "time5": "",
        "totalTime": "3小时55分钟56秒",
        "time1Kwh": 0,
        "time2Kwh": 9.825,
        "time3Kwh": 1.995,
        "time4Kwh": 0.423,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 4.91,
        "time3Money": 1,
        "time4Money": 0.21,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "无电流关机/电流过小",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AD06985",
        "agentId": 2389,
        "serviceFee": 3.06,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 9.18,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "18636155501",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 6.12,
        "tendTime": 1778123949,
        "tbeginTime": 1778109793
      },
      {
        "ids": "2501082025052000120260506150046",
        "electricType": 1,
        "devId": 88504,
        "gunId": 1,
        "beginTime": "2026-05-06 15:00:47",
        "endTime": "2026-05-06 17:43:58",
        "chargeKwh": 17.893,
        "chargeFee": 13.42,
        "safeFee": 0.5,
        "isSafe": "1",
        "cardNo": "wx00013994233230_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-06 17:44:01",
        "time1": "",
        "time2": "43分钟58秒",
        "time3": "1小时59分钟13秒",
        "time4": "",
        "time5": "",
        "totalTime": "2小时43分钟11秒",
        "time1Kwh": 0,
        "time2Kwh": 4.835,
        "time3Kwh": 13.058,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 2.42,
        "time3Money": 6.53,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "枪已拔出",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AFU2980",
        "agentId": 2389,
        "serviceFee": 4.47,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 13.42,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520001",
        "cardPhone": "13994233230",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 8.95,
        "tendTime": 1778060638,
        "tbeginTime": 1778050847
      },
      {
        "ids": "2501082025052000120260506084423",
        "electricType": 1,
        "devId": 88504,
        "gunId": 1,
        "beginTime": "2026-05-06 08:44:18",
        "endTime": "2026-05-06 11:42:41",
        "chargeKwh": 18.98,
        "chargeFee": 14.24,
        "safeFee": 0.5,
        "isSafe": "1",
        "cardNo": "wx00013994233230_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-06 11:42:44",
        "time1": "",
        "time2": "2小时15分钟42秒",
        "time3": "",
        "time4": "42分钟41秒",
        "time5": "",
        "totalTime": "2小时58分钟23秒",
        "time1Kwh": 0,
        "time2Kwh": 14.475,
        "time3Kwh": 0,
        "time4Kwh": 4.505,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 7.24,
        "time3Money": 0,
        "time4Money": 2.25,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "枪已拔出",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AFU2980",
        "agentId": 2389,
        "serviceFee": 4.75,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 14.24,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520001",
        "cardPhone": "13994233230",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 9.49,
        "tendTime": 1778038961,
        "tbeginTime": 1778028258
      },
      {
        "ids": "2501082025052000220260506082039",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-05-06 08:20:26",
        "endTime": "2026-05-06 10:52:40",
        "chargeKwh": 7.36,
        "chargeFee": 5.52,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00018636155501_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-06 10:52:42",
        "time1": "",
        "time2": "2小时32分钟14秒",
        "time3": "",
        "time4": "",
        "time5": "",
        "totalTime": "2小时32分钟14秒",
        "time1Kwh": 0,
        "time2Kwh": 7.36,
        "time3Kwh": 0,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 3.68,
        "time3Money": 0,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "电池请求停止",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AD06985",
        "agentId": 2389,
        "serviceFee": 1.84,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 5.52,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "18636155501",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 3.68,
        "tendTime": 1778035960,
        "tbeginTime": 1778026826
      },
      {
        "ids": "2501082025052000220260506081852",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-05-06 08:18:43",
        "endTime": "2026-05-06 08:20:01",
        "chargeKwh": 0,
        "chargeFee": 0,
        "cardNo": "wx00018636155501_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-06 08:20:15",
        "time1": "",
        "time2": "1分钟18秒",
        "time3": "",
        "time4": "",
        "time5": "",
        "totalTime": "1分钟18秒",
        "time1Kwh": 0,
        "time2Kwh": 0,
        "time3Kwh": 0,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 0,
        "time3Money": 0,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "枪已拔出",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AD06985",
        "agentId": 2389,
        "serviceFee": 0,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 0,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "18636155501",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 0,
        "tendTime": 1778026801,
        "tbeginTime": 1778026723
      },
      {
        "ids": "2501082025052000220260504184756",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-05-04 18:47:56",
        "endTime": "2026-05-04 21:55:46",
        "chargeKwh": 18.26,
        "chargeFee": 13.7,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00015513619779_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-04 21:55:48",
        "time1": "",
        "time2": "3小时7分钟50秒",
        "time3": "",
        "time4": "",
        "time5": "",
        "totalTime": "3小时7分钟50秒",
        "time1Kwh": 0,
        "time2Kwh": 18.26,
        "time3Kwh": 0,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 9.13,
        "time3Money": 0,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "电池请求停止",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AF15216",
        "agentId": 2389,
        "serviceFee": 4.57,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 13.7,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "15513619779",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 9.13,
        "tendTime": 1777902946,
        "tbeginTime": 1777891676
      },
      {
        "ids": "2501082025052000120260501222045",
        "electricType": 1,
        "devId": 88504,
        "gunId": 1,
        "beginTime": "2026-05-01 22:20:45",
        "endTime": "2026-05-02 02:01:33",
        "chargeKwh": 22.228,
        "chargeFee": 16.67,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00015513619779_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-05-02 02:01:36",
        "time1": "",
        "time2": "39分钟15秒",
        "time3": "1小时",
        "time4": "2小时1分钟33秒",
        "time5": "",
        "totalTime": "3小时40分钟48秒",
        "time1Kwh": 0,
        "time2Kwh": 4.113,
        "time3Kwh": 6.317,
        "time4Kwh": 11.798,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 2.06,
        "time3Money": 3.16,
        "time4Money": 5.9,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "电池请求停止",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AF15216",
        "agentId": 2389,
        "serviceFee": 5.56,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 16.67,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520001",
        "cardPhone": "15513619779",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 11.11,
        "tendTime": 1777658493,
        "tbeginTime": 1777645245
      },
      {
        "ids": "2501082025052000220260430072400",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-04-30 07:23:59",
        "endTime": "2026-04-30 09:48:52",
        "chargeKwh": 7.372,
        "chargeFee": 5.53,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00018636155501_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-04-30 09:48:54",
        "time1": "",
        "time2": "1小时48分钟52秒",
        "time3": "36分钟1秒",
        "time4": "",
        "time5": "",
        "totalTime": "2小时24分钟53秒",
        "time1Kwh": 0,
        "time2Kwh": 5.4,
        "time3Kwh": 1.972,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 2.7,
        "time3Money": 0.99,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "无电流关机/电流过小",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AD06985",
        "agentId": 2389,
        "serviceFee": 1.84,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 5.53,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "18636155501",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 3.69,
        "tendTime": 1777513732,
        "tbeginTime": 1777505039
      },
      {
        "ids": "2501082025052000120260429174457",
        "electricType": 1,
        "devId": 88504,
        "gunId": 1,
        "beginTime": "2026-04-29 17:44:57",
        "endTime": "2026-04-29 22:33:10",
        "chargeKwh": 29,
        "chargeFee": 21.75,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00018035848820_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-04-29 22:33:13",
        "time1": "",
        "time2": "4小时48分钟13秒",
        "time3": "",
        "time4": "",
        "time5": "",
        "totalTime": "4小时48分钟13秒",
        "time1Kwh": 0,
        "time2Kwh": 29,
        "time3Kwh": 0,
        "time4Kwh": 0,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 14.5,
        "time3Money": 0,
        "time4Money": 0,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "电池请求停止",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AF15216",
        "agentId": 2389,
        "serviceFee": 7.25,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 21.75,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520001",
        "cardPhone": "18035848820",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 14.5,
        "tendTime": 1777473190,
        "tbeginTime": 1777455897
      },
      {
        "ids": "2501082025052000220260429071754",
        "electricType": 1,
        "devId": 88505,
        "gunId": 1,
        "beginTime": "2026-04-29 07:17:52",
        "endTime": "2026-04-29 11:32:51",
        "chargeKwh": 13.292,
        "chargeFee": 9.97,
        "safeFee": 0,
        "isSafe": "2",
        "cardNo": "wx00018636155501_159",
        "newBalance": 0,
        "carNumber": "",
        "createTime": "2026-04-29 11:32:54",
        "time1": "",
        "time2": "3小时",
        "time3": "42分钟8秒",
        "time4": "32分钟51秒",
        "time5": "",
        "totalTime": "4小时14分钟59秒",
        "time1Kwh": 0,
        "time2Kwh": 9.953,
        "time3Kwh": 2.177,
        "time4Kwh": 1.162,
        "time5Kwh": 0,
        "time1Money": 0,
        "time2Money": 4.98,
        "time3Money": 1.09,
        "time4Money": 0.58,
        "time5Money": 0,
        "beginSoc": 0,
        "endSoc": 0,
        "crgMemo": "无电流关机/电流过小",
        "payType": "1",
        "stationId": 159,
        "vehiclePlate": "晋AD06985",
        "agentId": 2389,
        "serviceFee": 3.32,
        "agentName": "致诚伟业能源科技有限公司",
        "pileName": "山西省职业鉴定中心",
        "type": "电动车",
        "discountPrice": 9.97,
        "isInvoice": 0,
        "enterprisesType": 0,
        "statistics": 1,
        "mname": "充充有电",
        "chargeStationName": "Y0108-7KW单枪交流桩",
        "channelId": "25010820250520002",
        "cardPhone": "18636155501",
        "cecOperatorName": "无",
        "chargeType": "1",
        "kwhFee": 6.65,
        "tendTime": 1777433571,
        "tbeginTime": 1777418272
      }
    ]
  }
}
```

---

# 14. Get Charge Record Summary

## Endpoint

`POST /main/manage/getChargeRecordSummaryList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "payType": [],
  "isSafe": "",
  "order_str": "asc",
  "pileGroup": "",
  "pile": "",
  "stationId": 159,
  "agentId": 2389,
  "groupId": "",
  "operatorName": "",
  "chargeType": "",
  "pageNum": 1,
  "pageSize": 50,
  "groups": ["day"],
  "typeId": "1",
  "pileGroupName": "",
  "agentName": "",
  "channelId": "",
  "vehiclePlate": "",
  "startTime": "2026-05-01",
  "endTime": "2026-05-8"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "summary": {
      "chargeKwh": 96.964,
      "chargeFee": 48.48,
      "safeFee": 1,
      "safeCount": 2,
      "serviceFee": 24.25,
      "orderCount": 7,
      "chargeTotal": 72.73,
      "occupancyFee": 0
    },
    "total": 4,
    "list": [
      {
        "chargeKwh": 22.228,
        "chargeFee": 11.11,
        "safeFee": 0,
        "isSafe": "普通充电",
        "safeCount": 0,
        "serviceFee": 5.56,
        "operatorName": "无",
        "orderCount": 1,
        "day": "2026-05-02",
        "chargeTotal": 16.67,
        "chargeType": "充电",
        "occupancyFee": 0
      },
      {
        "chargeKwh": 18.26,
        "chargeFee": 9.13,
        "safeFee": 0,
        "isSafe": "普通充电",
        "safeCount": 0,
        "serviceFee": 4.57,
        "operatorName": "无",
        "orderCount": 1,
        "day": "2026-05-04",
        "chargeTotal": 13.7,
        "chargeType": "充电",
        "occupancyFee": 0
      },
      {
        "chargeKwh": 44.233,
        "chargeFee": 22.12,
        "safeFee": 1,
        "isSafe": "普通充电",
        "safeCount": 2,
        "serviceFee": 11.06,
        "operatorName": "无",
        "orderCount": 4,
        "day": "2026-05-06",
        "chargeTotal": 33.18,
        "chargeType": "充电",
        "occupancyFee": 0
      },
      {
        "chargeKwh": 12.243,
        "chargeFee": 6.12,
        "safeFee": 0,
        "isSafe": "普通充电",
        "safeCount": 0,
        "serviceFee": 3.06,
        "operatorName": "无",
        "orderCount": 1,
        "day": "2026-05-07",
        "chargeTotal": 9.18,
        "chargeType": "充电",
        "occupancyFee": 0
      }
    ]
  }
}
```

---

# 15. Get IED Group CEC List

## Endpoint

`POST /main/manage/getIEDGroupCecList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "groupId": "",
  "stationId": 159,
  "agentId": 2389
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "list": [
      {
        "id": "440306HW00002",
        "pileName": "泰辉超充威尔斯酒店站"
      },
      {
        "id": "440309HW00001",
        "pileName": "泰辉超充观湖创新硅谷站"
      },
      {
        "id": "153",
        "pileName": "充充有电长圳充电站"
      },
      {
        "id": "2359",
        "pileName": "原安充电站"
      },
      {
        "id": "202512150013",
        "pileName": "广州市番禺区大石街充电站"
      },
      {
        "id": "202512150044",
        "pileName": "力赫充电（颖川电气站）"
      },
      {
        "id": "1990",
        "pileName": "充充有电雄丰充电站"
      },
      {
        "id": "202601161417",
        "pileName": "晶润荣充电站（横岗）"
      },
      {
        "id": "210700",
        "pileName": "充充有电福永充电站（慢充）"
      },
      {
        "id": "2764",
        "pileName": "充充有电福永充电站（快充）"
      },
      {
        "id": "440306HW00001",
        "pileName": "泰辉超充福永光辉家居站（华为技术支持）"
      },
      {
        "id": "101437000_91487",
        "pileName": "松岗地铁站停车场超充站"
      },
      {
        "id": "101437000_69049",
        "pileName": "晶润荣-横岗充电站"
      }
    ]
  }
}
```

---

# 16. Get Invoice List

## Endpoint

`POST /main/manage/getInvoiceList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "emailNumber": "",
  "groupId": "",
  "isSop": "",
  "type": "",
  "order_str": "desc",
  "mobilePhone": "",
  "pageNum": 1,
  "isCec": 0,
  "pageSize": 10,
  "stationId": 159,
  "agentId": 2389,
  "startTime": "2026-04-08 00:00:00",
  "endTime": "2026-05-08 23:59:59.99999999",
  "status": ""
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "summary": null,
    "total": 0,
    "list": []
  }
}
```

---

# 17. Get Price Template List

## Endpoint

`POST /main/manage/getPriceTemplateList`

- Sample count: 2
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "pageNum": 1,
  "pageSize": 10,
  "search": "",
  "status": "",
  "groupId": "",
  "stationId": 159,
  "agentId": 2389,
  "order": "asc",
  "type": "1"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "total": 2,
    "list": [
      {
        "id": 3501,
        "name": "测试",
        "price": "{\"price0\": 0.0, \"price1\": 0.0, \"price2\": 0.0, \"price3\": 0.0, \"price4\": 0.0, \"service0\": 0.0, \"service1\": 0.0, \"service2\": 0.0, \"service3\": 0.0, \"timeLine\": \"111111111111111111111111111111111111111111111111\", \"electricRate\": 1.0}",
        "stationId": 159,
        "createTime": "2025-06-13 09:13:57",
        "updateTime": "2025-06-19 11:04:20",
        "stationName": "充充有电",
        "agentId": 2389,
        "cardName": "致诚伟业能源科技有限公司",
        "type": 1,
        "calculateType": 1,
        "agentName": "致诚伟业能源科技有限公司",
        "priceType": 1
      },
      {
        "id": 3543,
        "name": "7KW充电桩",
        "price": "{\"price0\": 0.5, \"price1\": 0.5, \"price2\": 0.5, \"price3\": 0.5, \"price4\": 0.0, \"service0\": 0.25, \"service1\": 0.25, \"service2\": 0.25, \"service3\": 0.25, \"service4\": 0.0, \"timeLine\": \"333333333333332211111133332222222211111111111122\", \"electricRate\": 0.0}",
        "stationId": 159,
        "createTime": "2025-07-02 15:21:43",
        "updateTime": "2026-02-07 16:18:48",
        "stationName": "充充有电",
        "agentId": 2389,
        "cardName": "致诚伟业能源科技有限公司",
        "type": 1,
        "calculateType": 1,
        "agentName": "致诚伟业能源科技有限公司",
        "priceType": 1
      }
    ]
  }
}
```

---

# 18. Get Transfer Record List

## Endpoint

`POST /main/manage/getTransferRecordList`

- Sample count: 1
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "order_str": "desc",
  "agentId": 2389,
  "tranType": "",
  "name": "",
  "search": "",
  "pageNum": 1,
  "pageSize": 10,
  "stationId": 159,
  "startTime": "2026-04-08 00:00:00",
  "endTime": "2026-05-08 23:59:59"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "summary": {
      "money": 412.29,
      "agentExpense": 4.17,
      "chargeFee": 416.46,
      "kwhFee": 277.63,
      "kwhServiceFee": 138.83
    },
    "total": 24,
    "list": [
      {
        "id": 4931470,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177820803808187939902",
        "paymentTime": "2026-05-08 10:40:38",
        "result": "二级客户号不能为空",
        "money": 9.09,
        "agentId": 2389,
        "agentExpense": 0.09,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 9.18,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 6.12,
        "kwhServiceFee": 3.06,
        "isUp": 1
      },
      {
        "id": 4929977,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177812344268225185828",
        "paymentTime": "2026-05-07 11:10:42",
        "result": "二级客户号不能为空",
        "money": 32.85,
        "agentId": 2389,
        "agentExpense": 0.33,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 33.18,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 22.12,
        "kwhServiceFee": 11.06,
        "isUp": 1
      },
      {
        "id": 4926969,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177795068636027712570",
        "paymentTime": "2026-05-05 11:11:26",
        "result": "二级客户号不能为空",
        "money": 13.56,
        "agentId": 2389,
        "agentExpense": 0.14,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 13.7,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 9.13,
        "kwhServiceFee": 4.57,
        "isUp": 1
      },
      {
        "id": 4924403,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177777781421495713428",
        "paymentTime": "2026-05-03 11:10:14",
        "result": "二级客户号不能为空",
        "money": 16.5,
        "agentId": 2389,
        "agentExpense": 0.17,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 16.67,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 11.11,
        "kwhServiceFee": 5.56,
        "isUp": 1
      },
      {
        "id": 4921695,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177760510238430698385",
        "paymentTime": "2026-05-01 11:11:42",
        "result": "二级客户号不能为空",
        "money": 5.47,
        "agentId": 2389,
        "agentExpense": 0.06,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 5.53,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 3.69,
        "kwhServiceFee": 1.84,
        "isUp": 1
      },
      {
        "id": 4919847,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177751874637500162277",
        "paymentTime": "2026-04-30 11:12:26",
        "result": "二级客户号不能为空",
        "money": 31.4,
        "agentId": 2389,
        "agentExpense": 0.32,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 31.72,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 21.15,
        "kwhServiceFee": 10.57,
        "isUp": 1
      },
      {
        "id": 4918065,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177743225829521796863",
        "paymentTime": "2026-04-29 11:10:58",
        "result": "二级客户号不能为空",
        "money": 8.03,
        "agentId": 2389,
        "agentExpense": 0.08,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 8.11,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 5.41,
        "kwhServiceFee": 2.7,
        "isUp": 1
      },
      {
        "id": 4916510,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177734591081286921987",
        "paymentTime": "2026-04-28 11:11:50",
        "result": "二级客户号不能为空",
        "money": 8.39,
        "agentId": 2389,
        "agentExpense": 0.08,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 8.47,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 5.65,
        "kwhServiceFee": 2.82,
        "isUp": 1
      },
      {
        "id": 4914888,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177725948704592022722",
        "paymentTime": "2026-04-27 11:11:27",
        "result": "二级客户号不能为空",
        "money": 16.92,
        "agentId": 2389,
        "agentExpense": 0.17,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 17.09,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 11.39,
        "kwhServiceFee": 5.7,
        "isUp": 1
      },
      {
        "id": 4913390,
        "stationId": 159,
        "phone": "13623411112",
        "paymentNo": "BF177717303695723390504",
        "paymentTime": "2026-04-26 11:10:37",
        "result": "二级客户号不能为空",
        "money": 15.17,
        "agentId": 2389,
        "agentExpense": 0.15,
        "stationName": "充充有电",
        "agentName": "致诚伟业能源科技有限公司",
        "type": 1,
        "chargeFee": 15.32,
        "transferDay": 1,
        "tranType": 0,
        "payType": 13,
        "name": "宝付分账",
        "kwhFee": 10.21,
        "kwhServiceFee": 5.11,
        "isUp": 1
      }
    ]
  }
}
```

---

# 19. Query Data Model

## Endpoint

`POST /main/manage/query_data_model`

- Sample count: 61
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "type": "GROUP",
  "groupId": "",
  "stationId": 159,
  "agentId": 2389
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "iedGroups": [
      {
        "id": 3482,
        "pileName": "山西省职业鉴定中心"
      },
      {
        "id": 3504,
        "pileName": "7KW慢充桩"
      },
      {
        "id": 3618,
        "pileName": "潞城服务区"
      }
    ]
  }
}
```

---

# 20. Get Station Realtime Data

## Endpoint

`POST /main/monitor/getStationRealTime`

- Sample count: 1
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "groupId": 3482,
  "channelId": "",
  "stationId": 159,
  "agentId": 2389,
  "typeId": "1"
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "offLine": 0,
    "freecount": 2,
    "dcchargecount": 0,
    "chargecount": 0,
    "iedList": [
      {
        "workStatus": "0",
        "chargeFee": 0,
        "devModel": 6,
        "carStatus": "0",
        "soc": 0,
        "protocolType": null,
        "type": "电动车",
        "CurrentA": 0,
        "electricType": 1,
        "spaceName": "Y0108-7KW单枪交流桩",
        "VoltageA": 0,
        "chargeKwh": 0,
        "gunId": 1,
        "online": 1,
        "vin": "-",
        "state": 3482,
        "id": 88504,
        "power": 0,
        "channelId": "25010820250520001"
      },
      {
        "workStatus": "0",
        "chargeFee": 0,
        "devModel": 6,
        "carStatus": "0",
        "soc": 0,
        "protocolType": null,
        "type": "电动车",
        "CurrentA": 0,
        "electricType": 1,
        "spaceName": "Y0108-7KW单枪交流桩",
        "VoltageA": 0,
        "chargeKwh": 0,
        "gunId": 1,
        "online": 1,
        "vin": "-",
        "state": 3482,
        "id": 88505,
        "power": 0,
        "channelId": "25010820250520002"
      }
    ],
    "occupycount": 0,
    "dcerrorcount": 0,
    "dcoffLine": 0,
    "dcfreecount": 0,
    "online": 2,
    "errorcount": 0,
    "dconline": 0,
    "power": "0.00"
  }
}
```

---

# 21. Find Operator Agent Select All

## Endpoint

`POST /main/operators/findTowAgentSelectAll`

- Sample count: 1
- Example status: 200

## Request Headers (Example)

```http
Accept: application/json, text/plain, */*
Content-Type: application/json
token: xxxxxxxxxxxxx
```

## Request Body (Example)

```json
{
  "stationId": 159,
  "agentId": 2389
}
```

## Response Body (Example)

```json
{
  "code": 200,
  "data": {
    "list": []
  }
}
```

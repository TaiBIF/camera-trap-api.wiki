#### 取得相機異常值
- endpoint
`/project/location-month-abnormal`
- post data
```
{
  "projectTitle": "測試計畫1",
  "year": 2017,
  "site": "新竹", // 20181108 已改為 optional
  "fullCameraLocationMd5": optional
}
```
- response
```
{
  "ret": [
    {
      "projectTitle": "測試計畫1",
      "site": "新竹",
      "subSite": "南庄30林班",
      "cameraLocation": "HC21A",
      "fullCameraLocationMd5": "4d3d38693056909db46c564531a63e8c",
      "wgs84dec_x": 121.5,
      "wgs84dec_y": 23.56,
      "year": 2017,
      "month": [
        3,
        2
      ],
      "abnormalType": "其他",
      "abnormalStartDate": "2017/02/08",
      "abnormalEndDate": "2017/03/01",
      "remarks": "資料沒錯，只是測試用"
    }
  ]
}
```
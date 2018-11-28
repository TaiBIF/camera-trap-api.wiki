#### 相機異常回報 WF 2.10.1
- endpoint
/abnormal-data/bulk-replace
- post data
```
[{
  "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968", // 測試計畫1 的 projectId
  "projectTitle": "測試計畫1", // 計畫名稱
  "site": "新竹", // 樣區
  "subSite": "南庄30林班", // 子樣區
  "cameraLocation": "HC20A", // 相機位置
  "fullCameraLocationMd5": md5("$projectId/$site/$subSite/cameraLocation"), // 前端產生, $subSite 若為空值，帶入字串的 'NULL', 
  "abnormalStartDate": "2017/02/08", // 異常資料時間 起
  "abnormalEndDate": "2017/03/01", // 異常資料時間 迄
  "abnormalType": 選自 `相機故障 (空拍過多)`, `相機故障 (沒有影像)`, `相機失竊`, `相機電量耗損過快`, `其他`,
  "remarks": "備註"
}]
  
```
- response
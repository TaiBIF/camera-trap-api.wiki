#### 編輯特定 array item 的寫法
或已知當下在編輯 cameraLocations 下的特定 array item, 例如設定第 2 個 item

##### 替換整個 item

```
[{
  "_id": "d8064aa7-9643-44fb-bed9-1f23a690f968", // 測試計畫1 的 projectId
  "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968", // for access control
  "$set": {
    "cameraLocations.2": {
      "fullCameraLocationMd5": "md5 string of `$project/$site/$sub_site/$location`, use `NULL` for null value",
      "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968",
      "projectTitle": "測試計畫1",
      "site": "苗栗",
      "subSite": "南庄鄉田美村",
      "cameraLocation": "HC20A",
      "original_x": "122",
      "original_y": "23.5",
      "original_geodatum": "wgs84",
      "elevation": 56,
      "wgs84dec_x": 122,
      "wgs84dec_y": 23.5,
      "twd97tm2_x": 223456,
      "twd97tm2_y": 2345678,
      "dailyTestTime": [
        {
          "since": 1539593959,
          "time": "12:00:00"
        }
      ],
      "vegetation": "榕楠林帶",
      "land_cover": "森林"
    }
  }
}]
```
##### 編輯特定 item 的特定欄位值：
```
[{
  "_id": "d8064aa7-9643-44fb-bed9-1f23a690f968", // 測試計畫1 的 projectId
  "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968", // for access control
  "$set": {
    "cameraLocations.2.wgs84dec_x": 122.56, // 原本是 122
    "cameraLocations.2.elevation": 78 // 原本是 56
  }
}]
```

- response
`default db response`
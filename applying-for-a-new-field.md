#### 申請新增欄位 WF 3.2.1.c, (WF 3.2.3, WF 3.2.4)
To be implemented. See https://github.com/TaiBIF/camera-trap-api/issues/21#issue-382118024

#### update 特定欄位的寫法 WF 3, WF 4 全體適用
如果確定文件存在，只想修改其中特定欄位，例如：增加欄位、地點，則改用 bulk-update，並需要特定的 spec for access control
**_id**： 必要篩選條件，篩選出欲更新的目標文件；
**projectId**：權限管控並保護資料一致性，不會真的用在資料更新上
**\$set**： 設定文件屬性值。

- endpoint
`/project/bulk-update`
- post data
```
[{
  "_id": "d8064aa7-9643-44fb-bed9-1f23a690f968", // 測試計畫1 的 projectId
  "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968",
  "$set": {
    "dataFieldEnabled": [ // 欄位設定 WF 3.2.1.b, WF 3.2.1.d, WF 3.2.1.e
      "sex", // 性別
      "lifeStage", // 年齡
      "antler", // 角況
      "remarks" // 備註
    ],
    "speciesList": [ // 常見物種順序 WF 3.3.2, default 值如下
      "空拍",
      "定時測試",
      "工作照",
      "山羌",
      "水鹿",
      "獼猴",
      "鼬獾",
      "山羊",
      "野豬",
      "鼠類",
      "白鼻心",
      "人",
      "藍腹鷴",
      "食蟹獴",
      "狗"
    ],
    "cameraLocations": [ // 相機位置管理 WF 3.4, WF 3.5
      {
        "fullCameraLocationMd5": "這是算出來的 camera location id, md5 string of `$project/$site/$sub_site/$location`, use string `NULL` for null value",
        "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968",
        "projectTitle": "測試計畫1 // 計畫名稱",
        "site": "苗栗 // 樣區",
        "subSite": "南庄鄉田美村 // 子樣區",
        "cameraLocation": "HC20A // 相機位置",
        "original_x": "122", // 使用者輸入的原始 x 值
        "original_y": "23.5", // 使用者輸入的原始 y 值
        "original_geodatum": "WGS84" // 使用者選定的大地基準 WF 3.4.4,
        "elevation": 56, // 海拔(公尺)
        "wgs84dec_x": 122, // (轉換後的) WGS84 十進位經度座標
        "wgs84dec_y": 23.5, // (轉換後的) WGS84 十進位緯度座標
        "twd97tm2_x": 223456, // (轉換後的) TWD97TM2 X值
        "twd97tm2_y": 2345678, // (轉換後的) TWD97TM2 Y值
        "dailyTestTime": [ // 可先略過這個
          {
            "since": 1539593959,
            "time": "12:00:00"
          }
        ],
        "vegetation": "榕楠林帶", // 植被
        "land_cover": "森林" // 土地覆蓋類型
      },
      { // 另一個相機地點
        "fullCameraLocationMd5": "another location ...",
        ...
      },
      ...
    ]
  }
}]
```

### 通知 WF 11.1, WF 11.2
需要先登入，才會得到完整的個人化資訊；否則只會看到系統通知(collection==Announcement)。
回傳的 collection 屬性對應到 MongoDB 的資料表。也提供使用者點選通知時，介面上應如何反應的依據。collection 為 UploadSession 者會多一個 status 屬性代表上傳結果。回傳結果預設照 modified 降冪排序。
- endpoint
`GET /announcement/notifications`
- response
```
{
  "ret": [
    {
      "_id": "test_upload_session_02",
      "status": "ERROR",
      "modified": 1542706883.083,
      "created": 1541750624.016,
      "level": "WARNING",
      "message": "測試計畫1 臺東處-NULL<br/>TD03A 2018-01-01 00:00:00-2018-03-23 11:07:20",
      "collection": "UploadSession"
    },
    {
      "_id": "69d10deccf4b8f449204731df940ca57",
      "message": "(使用者) 回報相機異常：相機電量耗損過快<br/>測試計畫1 新竹-南庄30林班<br/>HC21A 2018/10/01-2018/11/16",
      "level": "WARNING",
      "modified": 1542563213.889,
      "created": 1542563213.889,
      "collection": "AbnormalData"
    },
    ...
    {
      "_id": "06fc82ba-2ea6-433e-9980-c5b9c7e04d44",
      "message": "系統今夜緊急維修，請暫停使用",
      "level": "WARNING",
      "created": 1541508803.35,
      "modified": 1541508803.35,
      "collection": "Announcement"
    },
    ...
  ]
}
```
資料篩選
- POST to `/media/annotation/query`
- POST data (application/json)

```
{
  "query": {
    "$and": [
      {
        "$or": [
          // 每一組是一個資料來源
          {
            "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968",
            "site": "苗栗",
            "subSite": "南庄田美區",
            "cameraLocation": "HC20A"
          },
          {
            "projectId": "d8064aa7-9643-44fb-bed9-1f23a690f968",
            "site": "新竹"
          }
        ]
      },
      // 選定物種
      {
        "tokens.species_shortcut": {"$in": ["山羌", "鼬獾", "白鼻心"]}
      },
      // 資料起始與結束時間
      {
        "date_time_corrected_timestamp": {
          "$gte": 1469207520,
          "$lte": 1519207520
        }
      },
      {
        "$and": [
          // 進階篩選性別(sex)、年齡(lifeStage)、角況(antler)、備註(remarks)，使用者有設定這邊才塞物件
          {
            "tokens.data.key": "sex",
            "tokens.data.value": "male"
          },
          {
            "tokens.data.key": "lifeStage",
            "tokens.data.value": "adult"
          },
          {
            "tokens.data.key": "antler",
            "tokens.data.value": "some description"
          },
          {
            "tokens.data.key": "remarks",
            "tokens.data.value": {
              "$regex": "斷角" // regex match
            }
          }
        ]
      },
      {
        // 拍攝時段，值是 0 ~ 23 的 number
        // 如果跨日，設定法如下 (22時到跨日的5時)
        // 只用 hour 篩選，不用 minute
        "$or": [
          {
            "hour": {
              "$gte": 22,
              "$lte": 23
            }
          },
          {
            "hour": {
              "$gte": 0,
              "$lte": 5
            }
          }
        ]
      }
    ]
  }
}
```

- 暫時略過需要 join 的海拔、植被、土地覆蓋類型
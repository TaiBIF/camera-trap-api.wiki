#### 影像辨識狀況 (特定年度特定計畫) WF 2.6, WF 2.7, WF 2.8
fullCameraLocationMd5 與 site 值為 optional, 若不給定此值，則會針對所有 sites 與 camera locations 進行統計
- endpoint
`/project/location-month-identified-num`
- post data
```
{
  "year": 2017,
  "projectId": "12ff1adf-5523-49df-b91b-854e2bf6bb2c", // 不再使用 projectTitle
  "site": "新竹", // optional
  "fullCameraLocationMd5": "4d3d38693056909db46c564531a63e8c" // optional
}
```
- response
```
{
  "ret": [
    {
      "_id": "4d3d38693056909db46c564531a63e8c",
      "projectId": "12ff1adf-5523-49df-b91b-854e2bf6bb2c",
      "projectTitle": "測試計畫1",
      "site": "新竹",
      "subSite": "南庄30林班",
      "cameraLocation": "HC21A",
      "monthly_num": [
        {
          "month": 3,
          "num": 6
        },
        {
          "month": 2,
          "num": 115
        },
        {
          "month": 1,
          "num": 21
        }
      ],
      "fullCameraLocationMd5": "4d3d38693056909db46c564531a63e8c",
      "wgs84dec_x": 122.563,
      "wgs84dec_y": 23.7,
      "lastUpdatedOn": "2017-02-28" // YYYY-MM-DD
    }
  ]
}
```
#### 計畫已辨識物種 WF 2.11.2

- endpoint
`/project/image-species-group`

- post data
```
{
  "projectTitle": "$projectTitle" // 計畫名稱，例如：測試計畫1
}
```

- response
```
{
  "ret": [
    {
      "species_group": [
        {
          "species": "松鼠",
          "count": 3
        },
        {
          "species": "獼猴",
          "count": 63
        },
        {
          "species": "食蟹獴",
          "count": 3
        },
        {
          "species": "無法辨識",
          "count": 3
        },
        ...,
        {
          "species": "鼬獾",
          "count": 150
        }
      ],
      "total": 1895,
      "modified": 1542014476.298
    }
  ]
}
```
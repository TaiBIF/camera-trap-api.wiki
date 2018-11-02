## API ROOT
`/api`

## [登入](#login)
### 讓後端取得權限
前端登入 AWS 後隨即應將 idToken 送給後端，讓後端也有相應權限
- endpoint
`/ctp-user/sign-in`
- post data
`{"idToken": $idToken}`
- response
`{"ret": $user_id}`

**@TODO：定期用 refreshToken 更新登入狀態**

## [計畫](#project)
### 列出與已登入使用者相關的計畫
- endpoint
`/project/related-to-me`
- post data
`Optional, null or`
`{"sort_key": "projectTitle"}`
- response
`{"ret": [$project_metadata, ...]}`

### 把使用者加入計畫
- endpoint
`/project/add-user-to-project`
- post data
```
{
  "user_id": $user_id,
  "projectTitle": $projectTitle,
  "role": $role
}
```
- response
`default db response`

### 新增計畫前
由於權限控制機制會依使用者在特定計畫的角色決定使用者可進行的操作，使用者在新增計畫前必須要被設定為新計畫的 Project Manager。前提是計畫名稱不存在，也沒有其他使用者擁有與此計畫相關的任何角色。
- endpoint
`/project/init`
- post data
`{"projectTitle": $project}`
- response
`default db response`

### 新增或修改計畫資料
**bulk-insert** 或 **bulk-replace**： bulk-* 系列的操作，post data 的 json root 都是 array，必要時可批次操作；
- endpoint
`/project/bulk-insert`
`/project/bulk-replace`
- post data
```
[
  {
    "projectTitle": "測試計畫1",
    "shortTitle": "測1",
    "funder": "林務局",
    "projectId": "FB-test-cameratrap-01",
    "principalInvestimator": "測試principalInvestimator",
    "projectStartDate": "2018-10-15",
    "projectEndDate": "2018-12-10",
    "adminArea": [
      "苗栗縣",
      "新竹縣"
    ],
    "abstract": "這是一個測試資料用的計畫，填好填滿",
    "remarks": "不曾發生過",
    "coverImage": "http://example.org/kinda_animal_cover.jpg",
    "license": {
      "metadata": "CC BY 4.0",
      "data": "CC BY 4.0",
      "multimedia": "CC BY-NC 4.0"
    },
    "dataFieldEnabled": [
      "additional-field-key-01",
      "additional-field-key-02"
    ],
    "cameraLocations": [
      {
        "fullCameraLocationMd5": "md5 string of `$projectTitle/$site/$subSite/$cameraLocation`, use `NULL` for null value",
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
    ],
    "dailyTestTime": [
      {
        "since": 1539593959,
        "time": "12:00:00"
      }
    ]
  }
]
```
- response
`default db response`

如果確定文件存在，只想修改其中特定欄位，例如：增加欄位、地點，則改用 bulk-update，並需要特定的 spec for access control
**_id**： 必要篩選條件，篩選出欲更新的目標文件；
**projectTitle**：權限管控並保護資料一致性，不會真的用在資料更新上
**\$set**： 設定文件屬性值。

- endpoint
`/project/bulk-update`
- post data
```
[{
  "_id": "測試計畫1",
  "projectTitle": "測試計畫1",
  "$set": {
    "dataFieldEnabled": [
      "additional-field-key-01",
      "additional-field-key-02",
      "additional-field-key-03"
    ],
    "cameraLocations": [
      {
        "fullCameraLocationMd5": "md5 string of `$project/$site/$sub_site/$location`, use `NULL` for null value",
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
      },
      {
        "fullCameraLocationMd5": "another location ...",
        ...
      },
      ...
    ]
  }
}]
```
或已知當下在編輯 cameraLocations 下的特定 array element, 例如設定第 2 個 element
```
[{
  "_id": "測試計畫1",
  "projectTitle": "測試計畫1",
  "$set": {
    "cameraLocations.2": {
      "fullCameraLocationMd5": "md5 string of `$project/$site/$sub_site/$location`, use `NULL` for null value",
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
編輯特定 element 的特定欄位值的方式：
```
[{
  "_id": "測試計畫1",
  "projectTitle": "測試計畫1",
  "$set": {
    "cameraLocations.2.wgs84dec_x": 122.56, // 原本是 122
    "cameraLocations.2.elevation": 78 // 原本是 56
  }
}]
```

- response
`default db response`

### 特定年度特定計畫的相機位置檔案回收狀況
fullCameraLocationMd5 值為 optional, 若不給定此值，則會針對所有 camera locations 進行統計
- endpoint
`/project/location-month-retrieved-num`
- post data
```
{
  "year": 2017,
  "projectTitle": "狂犬病監測",
  "fullCameraLocationMd5": "7621f2d15b1fb16ff04424baa6b08831"
}
```
- response
```
{
  "ret": [
    {
      "_id": "7621f2d15b1fb16ff04424baa6b08831",
      "cameraLocation": "20A",
      "projectTitle": "狂犬病監測",
      "site": "苗栗縣",
      "subSite": "南庄鄉田美村",
      "monthly_num": [
        {
          "month": 2,
          "num": 4
        },
        {
          // 另一個月的統計
          ...
        },
        ...
      ]
    },
    {
      // 另一個 camera location
      ...
    },
    ...
  ]
}
```

### 特定年度特定計畫的多媒體資料辨識狀況
fullCameraLocationMd5 值為 optional, 若不給定此值，則會針對所有 camera locations 進行統計
- endpoint
`/project/location-month-identified-num`
- post data
```
{
  "year": 2017,
  "projectTitle": "狂犬病監測",
  "fullCameraLocationMd5": "7621f2d15b1fb16ff04424baa6b08831"
}
```
- response
```
{
  "ret": [
    {
      "_id": "7621f2d15b1fb16ff04424baa6b08831",
      "cameraLocation": "20A",
      "projectTitle": "狂犬病監測",
      "site": "苗栗縣",
      "subSite": "南庄鄉田美村",
      "monthly_num": [
        {
          "month": 2,
          "num": 3
        },
        {
          // 另一個月的統計
          ...
        },
        ...
      ]
    },
    {
      // 另一個 camera location
      ...
    },
    ...
  ]
}
```

## [檔案上傳](#file-upload)

### 產生 upload session id，安排上傳路徑
於前端產生 upload session id (uuid v4) 值，以下簡稱 sessid，並依檔案類型上傳至：
ZIP：`upload/$sessid/zip/`
CSV：`upload/$sessid/csv/`
JPG：`upload/$sessid/image/`
MP4：`upload/$sessid/video/`

s3 bucket: camera-trap

### 更新上傳事件狀態資訊
- endpoint
`/upload-session/bulk-replace`
- post data
```
[{
  "upload_session_id": $sessid,
  "fullCameraLocationMd5": $fullCameraLocationMd5,
  "projectTitle": $projectTitle,
  "by": $user_id,
  "status": "created|uploading|success|error"
}]
```
- response
`default db response`

### 檢視與特定上傳事件相關的資料
**query**：查詢條件
**projection**：回傳欄位 (default 是回傳完整文件)
- endpoint
`/media/annotation/query`
- post data
```
[{
  "query": {
    "related_upload_sessions": $sessid
  },
  "projection": {}
}]
```
- response
`{"ret": [ $multimedia_annotations ]}`

### 上傳時加上 tags
於前端上傳檔案至 AWS S3 時，加入 projectTitle, site, subSite, cameraLocation, user_id 等 tags；如果 subSite 是空值，請填入字串的 "NULL"
```
var upload = new AWS.S3.ManagedUpload({
  params: {Bucket: 'bucket', Key: 'key', Body: stream},
  tags: [
    {Key: "projectTitle", Value: $project},
    {Key: "site", Value: $site},
    {Key: "subSite", Value: $subSite},
    {Key: "cameraLocation", Value: $cameraLocation},
    {Key: "user_id", Value: $user_id}
  ]
});
```



### [計畫成員數量](#project-member-count)
- endpoint
`/ctp-user/query`
- post data
```
{
  "query": {
    "project_roles.projectTitle": $projectTitle
  }
}
```
- response
`{"ret": [ $ctp-user ]}`

## [多媒體資料編輯](#media)

### 上鎖/解鎖資料
**fullCameraLocationMd5**：location id
**projectTitle**：計畫名稱，除了當雙保險，還用來限制本操作的權限


- endpoint
`/camera-location/data-lock/bulk-replace`
- post data
```
[{
  "fullCameraLocationMd5": "qwertyuiop",
  "projectTitle": "測試計畫1",
  "locked": false,
  "locked_by": "OrcID_0000-0003-1335-0184",
  "locked_on": 0
}]
```
- response
`default db response`

### 多媒體資料批次更新
bulk-update 方法需要特定的 spec for access control
**_id**： update 的對象
**projectTitle**：權限管控並保護資料一致性，不會真的用在資料更新上
**fullCameraLocationMd5**：同 project
**\$set**：裡面若有設定 project 與 fullCameraLocationMd5，後端會為了維護一致性將之清除
- endpoint
`/media/annotaion/bulk-update`
- post data
```
[{
  "_id": $url_md5,
  "projectTitle": $projectTitle,
  "fullCameraLocationMd5": $fullCameraLocationMd5,
  "$set": {
    "tokens": [
      {
        "data": [
          {
            "label": "物種",
            "key": "species",
            "value": "鼬獾",
            "unit": "",
            "data_error_flag": false|true,
            "last_validated_timestamp": now(),
            "context": "camera-trap"
          },
          {
            // 其他 data
          },
          ...
        ],
        "species_shortcut": "鼬獾",
        ... // 其他屬性維持不變
      },
      {
        // 其他 tokens
      },
      ...
    ]
  }
}]
```

### 多媒體資料查詢
- endpoint
`/media/annotation/query`
- post data
MongoDB 的 find patterns，可利用 limit 與 skip 分頁。
```
{
  "query": { 
    "$or": [
      {     
        "$and": [
          {         
            "tokens.data.key": "species"
          },        
          {         
            "$or": [    
              {             
                "tokens.data.value": "鼬獾"
              },            
              {             
                "tokens.data.value": "鼬貛"
              }             
            ]           
          }
        ]       
      },
      {     
        "$and": [
          {         
            "tokens.data.key": "life-stage"
          },        
          {
            "tokens.data.value": "young"
          }         
        ]       
      }
    ]   
  },
  "projection": {
    "url": "$url",
    "projectTitle": "$projectTitle",
    "cameraLocation": "$cameraLocation"
  },
  "limit": 1000,
  "skip": 5000
}
```
- response
```
{
  "ret": [
    {
      "type": "StillImage",
      "url": "string",
      "url_md5": "string",
      "multimedia_error_flag": false,
      "related_upload_sessions": [],
      "tokens": [
        {
          "token_id": "string",
          "token_error_flag": false,
          "species_shortTitlecut": "string",
          "description_level": "individual",
          "bbox": {
            "full_scope": true,
            "original_point": "topleft"
          },
          "meta": {
            "virtual_individual_id": "string",
            "virtual_part_id": "string"
          },
          "data": [
            {
              "key": "",
              "label": "",
              "value": "",
              "unit": "",
              "data_error_flag": false,
              "last_validated_timestamp": 0,
              "context": "camera-trap"
            }
          ]
        }
      ],
      "projectTitle": "string",
      "site": "string",
      "subSite": "",
      "cameraLocation": "string",
      "fullCameraLocationMd5": "string",
      "timezone": "string",
      "date_time_original": "string",
      "date_time_original_timestamp": 0,
      "year_original": "string",
      "month_original": "string",
      "day_original": "string",
      "hour_original": "string",
      "create_date": "string",
      "wgs84dec_x": 0,
      "wgs84dec_y": 0
    }
  ]
}
```
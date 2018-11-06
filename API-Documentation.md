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
### 計畫總覽 WF 2.2 
列出與已登入使用者相關的計畫
- endpoint
`/project/related-to-me`
- post data
`Optional, null or`
`{"sort_key": "projectTitle"}`
- response
`{"ret": [$project_metadata, ...]}`


### 系統公告 WF 2.2.1
#### 塞資料（介面上好像不用管）
- endpoint
`/announcement/bulk-insert`
- post data
```
{
  "message": 公告內容,
  "announcement_type": 公告類型，目前只有 SYSTEM,
  "level": 公告等級，暫時先分 INFO, WARNING,
  "target_id": optional, 先不管這個
}
```
- response
#### 讀資料
- endpoint
`/announcement/query`
- post data
讀取最近 3 筆 (可自行改 limit)
```
{
  "query":{},
  "limit": 3,
  "sort": {"modified": -1}
}
```
- response
```
{ ret: [$announcement]}
```

### 新增計畫 WF 2.3
#### 新增前
由於權限控制機制會依使用者在特定計畫的角色決定使用者可進行的操作，使用者在新增計畫前必須要被設定為新計畫的 Project Manager。前提是計畫名稱不存在，也沒有其他使用者擁有與此計畫相關的任何角色。
- endpoint
`/project/init`
- post data
`{"projectTitle": "新計畫的名稱"}`
- response
`default db response`

### 新增計畫資料 WF 2.3.1 ~ 2.3.14
**bulk-insert** 或 **bulk-replace**： bulk-* 系列的操作，post data 的 json root 都是 array，必要時可批次操作；
- endpoint
`/project/bulk-insert`
- post data
```
[
  {
    "projectTitle": "測試計畫1 // 計畫名稱",
    "shortTitle": "測1 // 計畫簡稱",
    "funder": "林務局 // 委辦單位",
    "projectId": "FB-test-cameratrap-01 // 計畫編號",
    "principalInvestigator": "測試principalInvestigator // 計畫主持人",
    "projectStartDate": "2018-10-15 // 計畫時間：起",
    "projectEndDate": "2018-12-10 // 計畫時間：迄",
    "adminArea": [ // 計畫地區, 見 WF 2.3.7
      "苗栗縣",
      "新竹縣"
    ],
    "abstract": "// 計畫摘要",
    "remarks": "// 備註",
    "coverImage": "http://example.org/kinda_animal_cover.jpg //計畫封面",
    "license": { 創用 CC 授權 // WF 2.3.11 ~ WF 2.3.13
      "metadata": "CC BY 4.0", // 詮釋資料授權
      "data": "CC BY 4.0", // 鑑定資訊授權
      "multimedia": "CC BY-NC 4.0" // 影像資料授權
    },
    "dataFieldEnabled": [ // 欄位設定 WF 3.2.1
      "sex", // 性別
      "lifeStage", // 年齡
      "antler", // 角況
      "remarks" // 備註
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
        "dailyTestTime": [ // 可先略過這項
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
    ],
    "timezone": "+8",
    "dataPublicDate": "// 資料公開日期，計畫起始時間的兩年後"
  }
]
```
- response
`default db response`

#### 計畫地區 WF 2.3.7
```
let adminAreaOptions = [
  "台北市",
  "新北市",
  "桃園市",
  "台中市",
  "台南市",
  "高雄市",
  "基隆市",
  "新竹市",
  "嘉義市",
  "新竹縣",
  "苗栗縣",
  "彰化縣",
  "雲林縣",
  "嘉義縣",
  "屏東縣",
  "宜蘭縣",
  "花蓮縣",
  "台東縣",
  "澎湖縣",
  "金門縣",
  "連江縣"
];
```

#### 創用CC授權選項 WF 2.3.7
```
let adminAreaOptions = [
  "CC0", // 無著作權 (CC0)
  "CC BY 4.0", // 姓名標示
  "CC BY-NC" // 姓名標示-非商業性
];
```

#### 影像辨識狀況 (特定年度特定計畫) WF 2.6, WF 2.7, WF 2.8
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

#### 影像回收狀況 (特定年度特定計畫) WF 2.6, WF 2.7, WF 2.8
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

#### 相機異常回報 WF 2.10.1
- endpoint
/abnormal-data/bulk-replace
- post data
```
[{
  "projectTitle": "測試計畫1", // 計畫名稱
  "site": "新竹", // 樣區
  "subSite": "南庄30林班", // 子樣區
  "cameraLocation": "HC20A", // 相機位置
  "fullCameraLocationMd5": md5("$projectTitle/$site/$subSite/cameraLocation"), // 前端產生, $subSite 若為空值，帶入字串的 'NULL', 
  "abnormalStartDate": "2017/02/08", // 異常資料時間 起
  "abnormalEndDate": "2017/03/01", // 異常資料時間 迄
  "abnormalType": 選自 `相機故障 (空拍過多)`, `相機故障 (沒有影像)`, `相機失竊`, `相機電量耗損過快`, `其他`,
  "remarks": "備註"
}]
  
```
- response

#### 相機異常值
- endpoint
`/project/location-month-abnormal`
- post data
```
{
  "projectTitle": "測試計畫1",
  "year": 2017,
  "site": "新竹"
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
          "species": "野豬",
          "count": 20
        },
        {
          "species": "狗",
          "count": 2
        },
        {
          "species": "山羌",
          "count": 284
        },
        {
          "species": "鼠",
          "count": 71
        },
        {
          "species": "鼬獾",
          "count": 114
        }
      ],
      "total": 491,
      "modified": 1541500659.92
    }
  ]
}
```


### 計畫管理 WF 3

#### 申請新增欄位 WF 3.2.1.c, (WF 3.2.3, WF 3.2.4)
這塊先跳過

#### update 特定欄位的寫法 WF 3, WF 4 全體適用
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

#### 欄位設定 WF 3.2.1 的可用欄位
- endpoint
`GET /data-field-available`

#### 編輯特定 array item 的寫法
或已知當下在編輯 cameraLocations 下的特定 array item, 例如設定第 2 個 item

##### 替換整個 item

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
##### 編輯特定 item 的特定欄位值：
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


### [計畫成員](#project-member-count) WF 3.6

#### 加入計畫成員 WF 3.6.1.1
OrcID 不提供 email 資訊，沒辦法用 email 加人，先做使用 OrcID 加人
- endpoint
`/project/add-user-to-project`
- post data
```
{
  "user_id": $user_id, // OrcID_XXXX-XXXX-XXXX-XXXX
  "projectTitle": $projectTitle, // 欲加入的計畫名稱
  "role": $role // 角色，待建立對應表
}
```
- response
`default db response`

##### 角色對應表

```
// 計畫相關角色 (允許在 3.6.1.1 加入)
ProjectManager 計畫管理員
Researcher 研究人員
ResearchAssistant 研究助理
CaseOfficer 林管處承辦人

// 機能型角色 (不允許在 3.6.1.1 加入)
SysAdmin 系統管理員
ProjectInitiator 可建立新計畫的人
```

#### 列出計畫下的所有成員資訊(總筆數即成員數) WF 3.6.1.2
- endpoint
`/ctp-user/query`
- post data
```
{
  "query": {
    "project_roles.projectTitle": $projectTitle,
    "project_roles.roles": {"$in": ["ProjectManager", "Researcher", "ResearchAssistant", "CaseOfficer"]}
  }
}
```
- response
`{"ret": [ $ctp-user ]}`

#### 刪除計畫成員 WF 3.6.1.2.d
暫時略過刪除，API 開發中


## [資料編輯](#media) WF 4

#### 上鎖/解鎖資料 WF 4.3.2
**fullCameraLocationMd5**：相機地點 id
**projectTitle**：計畫名稱，除了當雙保險，還用來限制本操作的權限


- endpoint
`/camera-location/data-lock/bulk-replace`
- post data
```
[{
  "fullCameraLocationMd5": "qwertyuiop", // 相機位置 id
  "projectTitle": "測試計畫1", // 計畫名稱
  "locked": false, // 上鎖 true / 解鎖 false
  "locked_by": "OrcID_0000-0002-7446-3249", // 當下登入的使用者 id
  "locked_on": Date.now() / 1000 請於前端給值
}]
```
- response
`default db response`

#### 整份文件更新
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

#### 部分文件更新請暫時先參考 project 的部分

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
  "
  ion": {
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
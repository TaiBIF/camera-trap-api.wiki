# Base URI
```
http://52.192.70.91/api/v1
```

# Status Code
- 200 成功。
- 204 成功且不回覆內容，用於回覆 cross site access 的 OPTIONS request，以及 DELETE request。
- 400 表單驗證失敗，前端必須在發送前驗證使用者的輸入，後端返回訊息僅供開發使用。
- 401 未登入，前端可顯示需登入提示或直接轉跳到 oauthUrl 進行登入。
- 403 已登入，但仍然沒有權限，如存取自己沒有權限的計畫，或用計畫執行者權限編輯常見物種...等。
- 404 找不到，網址錯誤或資源不存在。
- 500 後端發生錯誤。

# Time Format
資料傳輸一律使用 ISO 8601 UTC 時區 `2019-01-01T00:00:00.000Z`。  
僅 CSV 匯出、匯入時使用設定檔的預設時區 GMT+8。

# Location
經緯度使用 WGS84，需要呈現 TWD97 時在前端轉換。  
請尋找類似的程式：<https://github.com/yichunsung/trans97.js>

# APIs

+ [GET /projects/:projectId/camera-locations](#get-projectsprojectidcamera-locations)
+ [GET /projects/:projectId/study-areas/:studyAreaId/camera-locations](#get-projectsprojectidstudy-areasstudyareaidcamera-locations)
+ [POST /projects/:projectId/study-areas/:studyAreaId/camera-locations](#post-projectsprojectidstudy-areasstudyareaidcamera-locations)
+ [PUT /projects/:projectId/camera-locations/:cameraLocationId](#put-projectsprojectidcamera-locationscameralocationid)
+ [DELETE /projects/:projectId/camera-locations/:cameraLocationId](#delete-projectsprojectidcamera-locationscameralocationid)

+ [GET /projects/:projectId/annotations](#get-projectsprojectidannotations)
+ [PUT /projects/:projectId/annotations/:annotationId](#put-projectsprojectidannotationsannotationid)
+ [GET /annotations](#get-annotations)
+ [GET /data-fields](#get-data-fields)
+ [POST /data-fields](#post-data-fields)
+ [GET /data-fields/:dataFieldId](#get-data-fieldsdatafieldid)
+ [POST /files](#post-files)


## GET /projects/:projectId/camera-locations
檢查相機位置名稱是否已被使用。  
同一計畫底下相機位置名稱不可重複，新增或修改相機位置前請先檢查是否有重複。
### auth
The user's permission should be 'administrator' or 'general-account'.  
The administrator gets all projects.  
The general-account gets the project who joined.
### query
| Field  | Type   | Required | Default | Note |
| ------ | ------ | -------- | ------- | ---- |
|index|Number| |0
|size|Number| |100
|sort|string| |name|enum: name
|name|string| | |使用相機位置名稱搜尋
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|index|Number|The page index.
|size|Number|The page size.
|total|Number|Total of all documents.
|items|Array|Documents.

| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|相機位置名稱
|settingTime|Date|架設日期
|latitude|Number|緯度 (WGS84)
|longitude|Number|經度 (WGS84)
|altitude|Number|海拔（公尺）
|vegetation|string|植被
|landCover|string|土地覆蓋類型
#### example
```json
{
  "index": 0,
  "size": 100,
  "total": 1,
  "items": [
    {
      "id": "5c9f28070d9cee99f8a11a12",
      "name": "PT02A",
      "settingTime": "2019-01-01T00:00:00.000Z",
      "latitude": 58.28,
      "longitude": 121.462417,
      "altitude": 100,
      "vegetation": "植被",
      "landCover": "土地覆蓋類型"
    }
  ]
}
```

## GET /projects/:projectId/study-areas/:studyAreaId/camera-locations
取得樣區底下啟用的相機位置。  
如果指定的樣區是母樣區時會連子樣區的相機位置一起取得。
### auth
The user's permission should be 'administrator' or 'general-account'.  
The administrator gets all projects.  
The general-account gets the project who joined.
### query
| Field  | Type   | Required | Default | Note |
| ------ | ------ | -------- | ------- | ---- |
|index|Number| |0
|size|Number| |100
|sort|string| |name|enum: name

### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|index|Number|The page index.
|size|Number|The page size.
|total|Number|Total of all documents.
|items|Array|Documents.

| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|相機位置名稱
|settingTime|Date|架設日期
|latitude|Number|緯度 (WGS84)
|longitude|Number|經度 (WGS84)
|altitude|Number|海拔（公尺）
|vegetation|string|植被
|landCover|string|土地覆蓋類型
#### example
```json
{
  "index": 0,
  "size": 100,
  "total": 2,
  "items": [
    {
      "id": "5c9f268cd8605e99862339ff",
      "name": "pT03B",
      "latitude": 25.014051,
      "longitude": 121.462417
    },
    {
      "id": "5c9f28070d9cee99f8a11a12",
      "name": "PT02A",
      "settingTime": "2019-01-01T00:00:00.000Z",
      "latitude": 58.28,
      "longitude": 121.462417,
      "altitude": 100,
      "vegetation": "植被",
      "landCover": "土地覆蓋類型"
    }
  ]
}
```

## POST /projects/:projectId/study-areas/:studyAreaId/camera-locations
在指定的樣區新增相機位置。
### auth
The user's permission should be 'administrator' or 'general-account'.  
The administrator gets all projects.  
The general-account gets the project who joined and who is a project manager.
### payload
| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|name|string|required|相機位置名稱
|settingTime|Date| |架設日期
|latitude|Number|required|緯度 (WGS84)
|longitude|Number|required|經度 (WGS84)
|altitude|Number| |海拔（公尺）
|vegetation|string| |植被
|landCover|string| |土地覆蓋類型
#### example
```json
{
  "name": "PT02A",
  "settingTime": "2019-01-01T00:00:00.000Z",
  "latitude": 58.28,
  "longitude": 121.462417,
  "altitude": 100,
  "vegetation": "植被",
  "landCover": "土地覆蓋類型"
}
```
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|相機位置名稱
|settingTime|Date|架設日期
|latitude|Number|緯度 (WGS84)
|longitude|Number|經度 (WGS84)
|altitude|Number|海拔（公尺）
|vegetation|string|植被
|landCover|string|土地覆蓋類型
#### example
```json
{
  "id": "5c9f28070d9cee99f8a11a12",
  "name": "PT02A",
  "settingTime": "2019-01-01T00:00:00.000Z",
  "latitude": 58.28,
  "longitude": 121.462417,
  "altitude": 100,
  "vegetation": "植被"
}
```

## PUT /projects/:projectId/camera-locations/:cameraLocationId
更新相機位置。（因為操作相機位置時前端有可能不知道關聯的樣區所以省略指定樣區）
### auth
The user's permission should be 'administrator' or 'general-account'.  
The administrator gets all projects.  
The general-account gets the project who joined and who is a project manager.
### payload
| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|name|string|required|相機位置名稱
|settingTime|Date| |架設日期
|latitude|Number|required|緯度 (WGS84)
|longitude|Number|required|經度 (WGS84)
|altitude|Number| |海拔（公尺）
|vegetation|string| |植被
|landCover|string| |土地覆蓋類型
#### example
```json
{
  "name": "PT02A",
  "settingTime": "2019-01-01T00:00:00.000Z",
  "latitude": 58.28,
  "longitude": 121.462417,
  "altitude": 100,
  "vegetation": "植被",
  "landCover": "土地覆蓋類型"
}
```
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|相機位置名稱
|settingTime|Date|架設日期
|latitude|Number|緯度 (WGS84)
|longitude|Number|經度 (WGS84)
|altitude|Number|海拔（公尺）
|vegetation|string|植被
|landCover|string|土地覆蓋類型
#### example
```json
{
  "id": "5c9f28070d9cee99f8a11a12",
  "name": "PT02A",
  "settingTime": "2019-01-01T00:00:00.000Z",
  "latitude": 58.28,
  "longitude": 121.462417,
  "altitude": 100,
  "vegetation": "植被"
}
```

## DELETE /projects/:projectId/camera-locations/:cameraLocationId
刪除相機位置。（因為操作相機位置時前端有可能不知道關聯的樣區所以省略指定樣區）
### auth
The user's permission should be 'administrator' or 'general-account'.  
The administrator gets all projects.  
The general-account gets the project who joined and who is a project manager.
### response
Status Code: **204**

## GET /projects/:projectId/annotations
取得計畫的標註資料。

## PUT /projects/:projectId/annotations/:annotationId
更新標註資料。

## GET /annotations
跨計畫搜尋標註。

## GET /data-fields
取得可用的欄位列表。
### auth
The user's permission should be 'administrator' or 'general-account'.  
### query
| Field  | Type   | Required | Default | Note |
| ------ | ------ | -------- | ------- | ---- |
|index|Number| |0
|size|Number| |100
|sort|string| |name|enum: name
|filter|string| | |enum: system, custom
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|index|Number|The page index.
|size|Number|The page size.
|total|Number|Total of all documents.
|items|Array|Documents.

| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|systemCode|string|供判斷為何種系統預設欄位使用，空為客製化欄位。<br/>enum: study-area (樣區), camera-location (相機位置), file-name (檔名), time (時間), species (物種)
|title|Object|欄位名稱
|widgetType|string|欄位形式<br/>enum: text (輸入框), select (下拉選單), time (日期時間)
|description|Object|輸入格式內容
|options|Array&lt;{id: {string}, zh-TW: {string}&gt;|欄位形式為下拉選單時儲存輸入格式內容
|note|string|備註
#### example
```json
{
  "index": 0,
  "size": 100,
  "total": 7,
  "items": [
    {
      "id": "5c9af16a4ee1b606477f9229",
      "systemCode": "study-area",
      "title": {
        "zh-TW": "樣區"
      },
      "widgetType": "select",
      "description": {
        "zh-TW": "樣區-子樣區"
      },
      "options": []
    },
    {
      "id": "5c9af16a4ee1b606477f922a",
      "systemCode": "camera-location",
      "title": {
        "zh-TW": "相機位置"
      },
      "widgetType": "select",
      "description": {
        "zh-TW": "相機位置名稱"
      },
      "options": []
    },
    {
      "id": "5c9af16a4ee1b606477f922b",
      "systemCode": "file-name",
      "title": {
        "zh-TW": "檔名"
      },
      "widgetType": "text",
      "description": {
        "zh-TW": "01234.jpg"
      },
      "options": []
    },
    {
      "id": "5c9af16a4ee1b606477f922c",
      "systemCode": "time",
      "title": {
        "zh-TW": "日期時間"
      },
      "widgetType": "time",
      "description": {
        "zh-TW": "YY/MM/DD hh:mm"
      },
      "options": []
    },
    {
      "id": "5c9af16a4ee1b606477f922d",
      "systemCode": "species",
      "title": {
        "zh-TW": "物種"
      },
      "widgetType": "select",
      "description": {
        "zh-TW": ""
      },
      "options": []
    },
    {
      "id": "5c9af16a4ee1b606477f922e",
      "title": {
        "zh-TW": "性別"
      },
      "widgetType": "select",
      "description": {
        "zh-TW": "公、母"
      },
      "options": [
        {
          "id": "5c9af16a4ee1b606477f9230",
          "zh-TW": "公"
        },
        {
          "id": "5c9af16a4ee1b606477f922f",
          "zh-TW": "母"
        }
      ]
    },
    {
      "id": "5c9af16a4ee1b606477f9235",
      "title": {
        "zh-TW": "備註"
      },
      "widgetType": "text",
      "description": {
        "zh-TW": ""
      },
      "options": []
    }
  ]
}
```

## POST /data-fields
申請新欄位。
### auth
The user's permission should be 'administrator' or 'general-account'.  
### payload
| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|title|Object|欄位名稱
|widgetType|string|欄位形式<br/>enum: text (輸入框), select (下拉選單), time (日期時間)
|description|Object|輸入格式內容
|options|Array&lt;{id: {string}, zh-TW: {string}&gt;|欄位形式為下拉選單時儲存輸入格式內容
|note|string|備註
#### example
```json
{
  "title": {
    "zh-TW": "title"
  },
  "widgetType": "select",
  "description": {
    "zh-TW": "description"
  },
  "options": [
    {"zh-TW": "xx"}
  ]
}
```
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|title|Object|欄位名稱
|widgetType|string|欄位形式<br/>enum: text (輸入框), select (下拉選單), time (日期時間)
|description|Object|輸入格式內容
|options|Array&lt;{id: {string}, zh-TW: {string}&gt;|欄位形式為下拉選單時儲存輸入格式內容
|note|string|備註
#### example
```json
{
  "id": "5c9f31037ef1509d50d2911f",
  "title": {
    "zh-TW": "title"
  },
  "widgetType": "select",
  "description": {
    "zh-TW": "description"
  },
  "options": [
    {
      "id": "5c9f31037ef1509d50d29120",
      "zh-TW": "xx"
    }
  ]
}
```

## GET /data-fields/:dataFieldId
取得欄位詳細資料。
### auth
The user's permission should be 'administrator' or 'general-account'.  
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|systemCode|string|供判斷為何種系統預設欄位使用，空為客製化欄位。<br/>enum: study-area (樣區), camera-location (相機位置), file-name (檔名), time (時間), species (物種)
|state|string|狀態<br/>enum: wait-for-review (等待審核), approved (審核通過並發布), rejected (審核未通過)
|title|Object|欄位名稱
|widgetType|string|欄位形式<br/>enum: text (輸入框), select (下拉選單), time (日期時間)
|description|Object|輸入格式內容
|options|Array&lt;{id: {string}, zh-TW: {string}&gt;|欄位形式為下拉選單時儲存輸入格式內容
|note|string|備註
#### example
```json
{
  "id": "5c9af16a4ee1b606477f922e",
  "state": "approved",
  "title": {
    "zh-TW": "性別"
  },
  "widgetType": "select",
  "description": {
    "zh-TW": "公、母"
  },
  "options": [
    {
      "id": "5c9af16a4ee1b606477f9230",
      "zh-TW": "公"
    },
    {
      "id": "5c9af16a4ee1b606477f922f",
      "zh-TW": "母"
    }
  ]
}
```

## POST /files
上傳檔案。
### auth
The user's permission should be 'administrator' or 'general-account'.  
### query
| Field  | Type   | Required | Default | Note |
| ------ | ------ | -------- | ------- | ---- |
|type|string|required| |enum: project-cover-image
### payload
**Content-Type: multipart/form-data**  
The input name is "file" of the form.

| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|file|file|required|
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|type|string|檔案類別
|originalFilename|string|原始檔名
|filename|string|儲存於 S3 使用的檔名
|url|string|資源網址
|size|Number|檔案大小
#### example
```json
{
  "id": "5c9afa256c59080852644719",
  "type": "project-cover-image",
  "originalFilename": "432x324c.jpg",
  "filename": "5c9afa256c59080852644719.jpg",
  "url": "https://s3-ap-northeast-1.amazonaws.com/camera-trap-api-dev/project-covers/5c9afa256c59080852644719.jpg",
  "size": 26172
}
```

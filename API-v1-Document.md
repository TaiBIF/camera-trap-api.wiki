**Base URI**
```
/api/v1
```

**Status Code**
- 200 成功。
- 400 表單驗證失敗，前端必須在發送前驗證使用者的輸入，後端返回訊息僅供開發使用。
- 401 未登入，前端可顯示需登入提示或直接轉跳到 oauthUrl 進行登入。
- 403 已登入，但仍然沒有權限，如存取自己沒有權限的計畫，或用計畫執行者權限編輯常見物種...等。
- 404 找不到，網址錯誤或資源不存在。
- 500 後端發生錯誤。

## GET /config
Get system config.
### auth
Anonymous can access.
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|languages|Object|目前支援的語系
|oauthUrl|string|登入網址，前端將瀏覽器轉跳到此網址讓使用者進行登入程序。<br/>登入完成後使用者會導回前端網址，前端網址在[camera-trap-credentials](https://github.com/TaiBIF/camera-trap-credentials/blob/master/default.js#L1)設定
#### example
```json
{
  "languages": {
    "zh-TW": {
      "title": "繁體中文"
    }
  },
  "oauthUrl": "https://orcid.org/oauth/authorize?client_id=APP-J9YGHZ0YL4KAMGKV&redirect_uri=http%3A%2F%2Flocalhost%3A3000%2Fcallback%2Forcid%2Fauth&response_type=code&scope=%2Fauthenticate"
}
```

## GET /me
Get my profile.
### auth
user.permission in ['administrator', 'general-account']
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|
|email|string|
|permission|string|enum: "administrator", "general-account"
#### example
```json
{
  "id": "5c949bbbe5d5377f98c81ab0",
  "name": "Your Name",
  "email": "email@example.com",
  "permission": "general-account"
}
```

## PUT /me
Update my profile.
### auth
user.permission in ['administrator', 'general-account']
### payload
| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|name|string|required|
|email|string|
#### example
```json
{
  "name": "Your Name",
  "email": "email@example.com"
}
```
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|
|email|string|
|permission|string|enum: "administrator", "general-account"
#### example
```json
{
  "id": "5c949bbbe5d5377f98c81ab0",
  "name": "Your Name",
  "email": "email@example.com",
  "permission": "general-account"
}
```

## POST /logout
Logout.
### auth
user.permission in ['administrator', 'general-account']
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
#### example
```json
{}
```

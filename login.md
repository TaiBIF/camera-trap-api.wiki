## [登入](#login)
### 讓後端取得權限
前端登入 AWS 後隨即應將 idToken 送給後端，讓後端也有相應權限
- endpoint
`/ctp-user/sign-in`
- post data
`{"idToken": $idToken}`
- response
`{"ret": $user_id}`

### 取得已登入者的使用者資訊
- endpoint
`GET /ctp-user/me`
- response
```
{
  "ret": {
    "user_id": "OrcID_0000-0002-7446-3249",
    "name": "Thomas Yu",
    "email": "diabloevagto@gmail.com",
    "created": 1541310244.411,
    "modified": 1542562247.975
  }
}
```
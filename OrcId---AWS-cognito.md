# 前端透過 OrcID 登入 Cognito 並取得 AWS S3 操作權限的方式
## 範例程式根目錄
`/client`

## AWS 相關的 SDK
`dist/aws-cognito-sdk.min.js`
`dist/amazon-cognito-auth.min.js`

## 參數設定
`js/cognito-config.js`

## 登入頁面 (改自 AWS 官方範例)
`login.html`

### login.html: onLoad 注意項目
取得使用者登入狀況
`var auth = initCognitoSDK();`

判斷 idToken 是否 expired，並行相對處理
```
let session = auth.signInUserSession;
let dateNow = Date.now() / 1000;
if (!!session.idToken.jwtToken && session.idToken.payload.exp > dateNow) {
  // signed-in
  showSignedIn(session);
}
else if (!!session.idToken.jwtToken && session.idToken.payload.exp <= dateNow) {
  // to refresh id token
  auth.getSession();
}
else {
  // 解讀 oauth returned error status
  let curUrl = window.location.href;
  auth.parseCognitoWebResponse(curUrl);
}

```

### login.html: initCognitoSDK 注意項目
```
// 從 AWS 取得登入狀況，準備登入
var auth = new AmazonCognitoIdentity.CognitoAuth(authData);
...

// 以 AWS 產生的 cookie 做為 OAuth 的 state
auth.setState(getCookie('AWSELB'));
...

onSuccess: function(awsCognitoSession) {
  // 登入成功
  ...
  
  // 把 idToken 存進 localStorage，以與其他頁面交換登入狀況
  localStorage.setItem('awsIdToken', awsCognitoSession.getIdToken().getJwtToken());

  // 取得後端 API 的權限
  jQuery.post("https://camera-trap.tw/api/ctp-user/sign-in ...
  ...
  
  // 準備取得 federated identity credentials
  AWSCognito.config.credentials = new AWSCognito.CognitoIdentityCredentials({
    IdentityPoolId: identityPoolId,
    Logins: logins
  });

  ...
  
  // 取得 credentials
  AWSCognito.config.credentials.get(function(err){ ...
  ...
  
  // 登入後要做的事放後面
  
}

```


## js/fe_get_credentials.js: checkSignedIn 注意項目
- 在需要直接使用 AWS 服務時 (例如 managed_uploader.html) 需要透過此 function 取得 credentials (利用先前成功登入後存 localStorage 的 idToken)
- 如果 idToken expired，回到登入頁面登入。由於 idToken 是存在 localStorage，因此登入後也需要重新呼叫此 function 才能繼續後續資料上傳工作

## managed_uploader.html
- 直接上傳檔案到 AWS 的範例。


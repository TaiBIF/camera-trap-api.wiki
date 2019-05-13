# Status Code
- 200 成功。
- 204 成功且不回覆內容，用於回覆 cross site access 的 OPTIONS request，以及 DELETE request。
- 400 表單驗證失敗，前端必須在發送前驗證使用者的輸入，後端返回訊息僅供開發使用。
- 401 未登入，前端可顯示需登入提示或直接轉跳到 oauthUrl 進行登入。
- 403 已登入，但仍然沒有權限，如存取自己沒有權限的計畫，或用計畫執行者權限編輯常見物種...等。
- 404 找不到，網址錯誤或資源不存在。
- 500 後端發生錯誤。

# Error Code
-
-

API - 錯誤訊息
|**File**|**Status Code**|**Message**|**Frontend**|
|---|---|---|---|
|tasks/media-worker.js:152:|400|||
|tasks/media-worker.js:155:|400|||
|tasks/media-worker.js:158:|400|||
|tasks/media-worker.js:161:|400|||
|tasks/media-worker.js:269:|400|||
|handlers/species-handler.js:19:|400|errorMessage||
|handlers/species-handler.js:45:|400|errorMessage||
|handlers/species-handler.js:84:|400|||
|handlers/species-handler.js:91:|400|errorMessage||
|handlers/species-handler.js:94:|400|'Title is required||
|handlers/species-handler.js:105:|400|`${form.title['zh-TW']} is duplicate.`||
|handlers/species-handler.js:135:|400|`${form.title['zh-TW']} is duplicate.`||
|handlers/species-handler.js:145:|400|`Missing ${projectSpecies.species._id}.`||
|handlers/species-handler.js:155:|400|`Can't find species ${form.id}.`||
|handlers/account-handler.js:39:|400|errorMessage||
|handlers/account-handler.js:47:|400|'Some species are not found.||
|handlers/study-area-handler.js:175:|400|errorMessage||
|handlers/study-area-handler.js:195:|400|'Can not add the three-tier study-area.||
|handlers/notification-handler.js:19:|400|errorMessage||
|handlers/notification-handler.js:98:|400|errorMessage||
|handlers/project-area-handler.js:15:|400|errorMessage||
|handlers/project-handler.js:34:|400|errorMessage||
|handlers/project-handler.js:85:|400|errorMessage||
|handlers/project-handler.js:108:|400|'The cover image file is not found.||
|handlers/project-handler.js:170:|400|errorMessage||
|handlers/project-handler.js:200:|400|'The cover image file is not found.||
|handlers/project-handler.js:203:|400|'Some data fields are not found.||
|handlers/project-handler.js:210:|400|||
|handlers/project-handler.js:236:|400|errorMessage||
|handlers/project-handler.js:239:|400|'user is required.||
|handlers/project-handler.js:263:|400|`User ${user._id} is already exists.`||
|handlers/project-handler.js:290:|400|'members: This field is required.||
|handlers/project-handler.js:293:|400|`Can't delete all members.`||
|handlers/project-handler.js:299:|400|errorMessage||
|handlers/project-handler.js:303:|400|'Require at least one manager.||
|handlers/project-handler.js:325:|400|||
|handlers/camera-location-handler.js:21:|400|errorMessage||
|handlers/camera-location-handler.js:65:|400|errorMessage||
|handlers/camera-location-handler.js:120:|400|errorMessage||
|handlers/camera-location-handler.js:159:|400|errorMessage||
|handlers/camera-location-handler.js:252:|400|'It already locked by others.||
|handlers/annotation-handler.js:34:|400|errorMessage||
|handlers/annotation-handler.js:37:|400|||
|handlers/annotation-handler.js:102:|400|'Some data fields are not found.||
|handlers/annotation-handler.js:134:|400|||
|handlers/annotation-handler.js:155:|400|||
|handlers/annotation-handler.js:392:|400|errorMessage||
|handlers/annotation-handler.js:446:|400|||
|handlers/annotation-handler.js:451:|400|`${field.dataField} is duplicate.`||
|handlers/annotation-handler.js:521:|400|errorMessage||
|handlers/annotation-handler.js:524:|400|'The camera location is required.||
|handlers/annotation-handler.js:527:|400|'The filename is required.||
|handlers/annotation-handler.js:530:|400|'The time is required.||
|handlers/annotation-handler.js:545:|400|'Not found the camera location.||
|handlers/annotation-handler.js:548:|400|||
|handlers/annotation-handler.js:562:|400|'Not found the file.||
|handlers/annotation-handler.js:565:|400|||
|handlers/annotation-handler.js:605:|400|||
|handlers/annotation-handler.js:610:|400|`${field.dataField} is duplicate.`||
|handlers/file-handler.js:57:|400|errorMessage||
|handlers/file-handler.js:64:|400|'The cameraLocation is required.||
|handlers/file-handler.js:85:|400|'Missing the file.||
|handlers/file-handler.js:97:|400|'Just allow jpg and png files.||
|handlers/file-handler.js:102:|400|'Just allow zip files.||
|handlers/file-handler.js:107:|400|'Just allow csv files.||
|handlers/file-handler.js:128:|400|||
|handlers/file-handler.js:167:|400|||
|handlers/file-handler.js:235:|400|||
|handlers/data-field-handler.js:21:|400|errorMessage||
|handlers/data-field-handler.js:27:|400|||
|handlers/data-field-handler.js:62:|400|errorMessage||
|handlers/issue-handler.js:20:|400|errorMessage||
|handlers/issue-handler.js:27:|400|'The attachment file not found.||
|handlers/annotation-revision-handler.js:17:|400|errorMessage||
|handlers/user-handler.js:16:|400|errorMessage||
|handlers/upload-session-handler.js:19:|400|errorMessage||
|handlers/upload-session-handler.js:82:|400|||
|handlers/upload-session-handler.js:143:|400|||

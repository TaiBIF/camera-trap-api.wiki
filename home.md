We are moving towards to [V1 API](https://cameratraptw.docs.apiary.io/)!

[Status code and error code](https://github.com/TaiBIF/camera-trap-api/wiki/Status-Code-and-Error-Code)

# API dev tools

 * API 測試 工具（chrome extension）[Restlet Client](https://chrome.google.com/webstore/detail/restlet-client-rest-api-t/aejoelaoggembcahagimdiliamlcdmfm)

send POST process:

    Body => Text, fill wish JSON (must double quote)

    Headers => Content-Type: application/json

[example](https://files.slack.com/files-pri/T72568CHZ-FJ5FNS420/_____________2019-04-25_______3.44.15.png)

send POST with files:

    Body => File

    Headers => Content-Type: multipart/form-data

[example](https://files.slack.com/files-pri/T72568CHZ-FHZNQ1WBB/_____________2019-04-25_______3.50.43.png)
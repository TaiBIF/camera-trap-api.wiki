### 聯絡我們 WF 12.2
- endpoint
/user-report/submit
- post data
```
{
  "reportType": 問題回報/意見反饋,
  "reportContentType": [系統操作/帳號相關/計畫管理/檔案上傳/資料編輯/篩選及下載/其他問題],
  "description": 問題描述,
  "email": 電子郵件,
  "attachments": [上傳到S3的附件連結們,...]
}
```
- response
`default db response`

**20181128** reportContentType 改為 array (介面設計為多選)


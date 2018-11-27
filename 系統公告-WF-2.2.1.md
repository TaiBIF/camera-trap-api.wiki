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
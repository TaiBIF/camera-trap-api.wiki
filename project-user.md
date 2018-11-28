### [計畫成員](#project-member-count) WF 3.6

#### 加入計畫成員 WF 3.6.1.1
OrcID 不提供 email 資訊，沒辦法用 email 加人，先做使用 OrcID 加人

參考 **[角色權限](https://github.com/TaiBIF/camera-trap-api/wiki/role-permission)**

- endpoint
`/project/add-user-to-project`
- post data
```
{
  "userId": $userId, // OrcID_XXXX-XXXX-XXXX-XXXX
  "projectId": $projectId, // 欲加入的計畫id
  "role": $role // 見角色權限
}
```
- response
`default db response`


#### 列出計畫下的所有成員資訊(總筆數即成員數) WF 3.6.1.2
- endpoint
`/ctp-user/query`
- post data
```
{
  "query": {
    "project_roles.projectId": $projectId,
    "project_roles.roles": {"$in": ["ProjectManager", "Researcher", "ResearchAssistant", "CaseOfficer"]}
  }
}
```
- response
`{"ret": [ $ctp-user ]}`

#### 刪除計畫成員 WF 3.6.1.2.d
暫時略過刪除，API 開發中
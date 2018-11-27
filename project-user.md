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
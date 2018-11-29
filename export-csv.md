## 資料匯出 WF 8

#### 版本紀錄 WF 4.1.3.4, WF 4.16
目前設計是針對檔案，由於每個檔案可能有 1~N 個 tokens，故每個 revisions 也可能有  1~N 個 tokens。
- method `GET`
- endpoint
`/project/{id}/multimedia-annotations.csv?site=&subSite=`
- response
```
樣區,相機位置,檔名,時間,物種,年齡,性別,角況,備註
苗栗-南庄鄉田美村,HC20A,IMG_0002.JPG,2017-02-07 11:33:34,定時測試,,F,Unknown,mark
苗栗-南庄鄉田美村,HC20A,IMG_0003.JPG,2017-02-07 11:33:35,,NA,NA,TBD,mark-1
```

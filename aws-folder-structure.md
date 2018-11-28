### 上傳檔案 S3 folder structure

#### 檔案上傳 WF 5
- Bucket: `camera-trap`
- Key
  - JPG: `upload/${uploadSessionId}/image/${filename}`
  - MP4, AVI: `upload/${uploadSessionId}/video/${filename}`
  - CSV: `upload/${uploadSessionId}/csv/${filename}`
  - ZIP: `upload/${uploadSessionId}/zip/${filename}`

#### 計畫封面照片 WF 3.1.3
- Bucket: `camera-trap`
- key: `cover_images/${projectId}.jpg`

#### 使用者回報上傳截圖 WF 12.2, WF 12.3
- Bucket: `camera-trap`
- key: `user_report_images/${回報類型}_${YYYYMMDD_HHIISS}_XX.jpg`
- 例如: `report_image_20181128_204405_01.jpg`

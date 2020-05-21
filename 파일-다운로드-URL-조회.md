## 파일 다운로드 URL 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/v1/fileUrl/{fileName}|파일 다운로드 URL 조회|

## 요청 헤더 
```
 Content-Type: application/json
```

## 요청 파라미터
```
{
  fileName: 등록된 file의 이름
}
```

## 응답 바디
### 파일 조회 성공 
```
[
  {
    "fileDownloadUrl": "http://localhost:8080/downloadFile/file1.mp3"
  }
]
```


###  파일 조회 실패(등록된 file이 아닐 때)
```
{
  "timestamp": "2020-05-21T02:34:32.405+0000",
  "status": 500,
  "error": "Internal Server Error",
  "message": "등록된 file이 아닙니다.",
  "path": "/api/v1/fileUrl/file2"
}
```



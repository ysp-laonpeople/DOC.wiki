### 설치파일 다운로드
* https://dl.min.io/server/minio/release/windows-amd64/minio.exe
![image](https://user-images.githubusercontent.com/84366784/118613667-f039ed80-b7f9-11eb-9a72-9085a4e10bcd.png)
* 설치 파일을 다운로드 받습니다.
---
### MinIO 서버 실행
```
minio.exe server d:\
```
![image](https://user-images.githubusercontent.com/84366784/118613973-3abb6a00-b7fa-11eb-9bb9-7c265828d45c.png)
* 다운로드 받은 파일로 서버를 실행합니다.
![image](https://user-images.githubusercontent.com/84366784/118616955-22991a00-b7fd-11eb-84ed-696dd2bd684e.png)
* 127.0.0.1:9000 접속해서 확인합니다.
* minioadmin / minioadmin 입력해서 로그인합니다.
![image](https://user-images.githubusercontent.com/84366784/118617607-c08ce480-b7fd-11eb-8570-dec2d33cfb54.png)
* 계정과 암호를 변경합니다.
![image](https://user-images.githubusercontent.com/84366784/118618416-90921100-b7fe-11eb-8b58-a86594fbf8b6.png)
* 정상 구동되었음을 확인합니다.
![image](https://user-images.githubusercontent.com/84366784/118618681-d6e77000-b7fe-11eb-825f-8b7dcec8bd8b.png)
---
![image](https://user-images.githubusercontent.com/84366784/118615572-d5687880-b7fb-11eb-8731-01d288b7360e.png)
* 실행이 되면 해당 경로에 설정 파일이 생성됩니다.
---
### MinIO 설정 파일
* **추후 채워 넣을것!!**
### C# nugetPkg 설치
* https://github.com/minio/minio-dotnet
![image](https://user-images.githubusercontent.com/84366784/118616239-79eaba80-b7fc-11eb-8c7f-214af83109e7.png)
* nugetpkg를 사용하여 해당 프로젝트에 설치합니다.
### zookeeper 다운로드
* https://www.apache.org/dyn/closer.lua/zookeeper/zookeeper-3.7.0/apache-zookeeper-3.7.0-bin.tar.gz
* ![image](https://user-images.githubusercontent.com/84366784/118621329-38104300-b801-11eb-987a-aebb3bb26e4e.png)
* ![image](https://user-images.githubusercontent.com/84366784/118621462-58400200-b801-11eb-9c96-452be298c782.png)
---
### zookeeper 설치
* 원하는 위치에 압축을 풀어줍니다.
* /data 폴더를 생성합니다.
* ![image](https://user-images.githubusercontent.com/84366784/118622041-e4eac000-b801-11eb-8ae5-52ad55f9a97f.png)
* /conf/zoo_sample.cfg 파일을 /conf/zoo.cfg로 복사합니다.
* /conf/zoo.cfg파일의 DataDir값을 변경합니다.
* ![image](https://user-images.githubusercontent.com/84366784/118621820-b66ce500-b801-11eb-8d96-d69e6d2148a5.png)
---
### Java 설치 및 환경설정
* java 다운로드(x64)
* https://java.com/ko/download/manual.jsp
* ![image](https://user-images.githubusercontent.com/84366784/119063574-6a45be80-ba14-11eb-8014-ccd51b396dbf.png)
* java 환경 변수 설정
* ![image](https://user-images.githubusercontent.com/84366784/119063625-8cd7d780-ba14-11eb-9578-ff07d6649385.png)
* ![image](https://user-images.githubusercontent.com/84366784/118899806-8e3ccd80-b94a-11eb-8575-8b9dd21f2f4b.png)
---

### zookeeper 환경 변수 설정
* 제어판 -> 시스템 및 보안 -> 시스템 -> 고급 시스템 설정 -> 환경 변수
* 시스템 변수 새로 만들기 -> 변수 이름에 ZOOKEEPER_HOME, 변수 값에 zookeeper 경로 입력 후 확인
* ![image](https://user-images.githubusercontent.com/84366784/118899466-c2fc5500-b949-11eb-94d4-48c72fa140fa.png)
* 시스템 변수 Path 클릭 -> 편집
* 새로 만들기 -> %ZOOKEEPER_HOME%\bin 입력 -> 확인
* ![image](https://user-images.githubusercontent.com/84366784/118899488-cdb6ea00-b949-11eb-89aa-d29eca4d93ef.png)
---
# zookeeper 실행
* /bin/zkServer.cmd 파일을 실행합니다.
* ![image](https://user-images.githubusercontent.com/84366784/118900164-3fdbfe80-b94b-11eb-954f-bb9a72fbece1.png)

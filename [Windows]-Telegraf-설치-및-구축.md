## Telegraf 다운로드
* https://dl.influxdata.com/telegraf/releases/telegraf-1.19.0_windows_amd64.zip
* ![image](https://user-images.githubusercontent.com/84366784/122698954-6612f800-d283-11eb-9dab-4fba0c33a06b.png)
  
## 환경 설정
* 아래 2가지 방법 중 선택하여 설정합니다.
* 환경변수 설정
  * 시스템 환경변수에서 TELEGRAF_CONFIG_PATH 라는 이름으로 conf파일 위치를 잡아준다.
  * ![image](https://user-images.githubusercontent.com/84366784/122698158-b7ba8300-d281-11eb-944f-9c8eefcbcaff.png)
* C:\Program Files\Telegraf 설정
  * ![image](https://user-images.githubusercontent.com/84366784/122698427-416a5080-d282-11eb-8b34-19fe7bf24aa8.png)  
* Config 설정
``` 
telegraf.exe -service install -config ./ 
```  

## 실행
![image](https://user-images.githubusercontent.com/84366784/122698317-0b2cd100-d282-11eb-8105-baef2cc02f92.png)
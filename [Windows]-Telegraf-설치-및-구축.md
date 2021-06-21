## Telegraf 다운로드
* https://dl.influxdata.com/influxdb/releases/influxdb2-2.0.7-windows-amd64.zip
* ![image](https://user-images.githubusercontent.com/84366784/122697724-e8e68380-d280-11eb-9f8d-c409c19c3008.png)
  
## 환경 설정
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
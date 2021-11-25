## NTP(Network Time Protocol) Client 설치

* NTP 서버가 있는 경우 클라이언트에서 시간동기화를 위해 설정한다.
* 윈도우 레지스트리 값을 변경하서 재시작하여 설정한다.
* 서버의 IP를 설정합니다.
  *  /manualpeerlist:"192.168.100.233" 
  
### ntp_client.bat
```
@echo off 

net start w32time 

w32tm /config /syncfromflags:manual /manualpeerlist:"192.168.100.233" /reliable:yes /update 

reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpClient" /v "SpecialPollInterval" /t REG_DWORD /d 600 /f 
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Config" /v "MaxPosPhaseCorrection" /t REG_DWORD /d 600 /f 
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Config" /v "MaxNegPhaseCorrection" /t REG_DWORD /d 600 /f 

net stop w32time 

net start w32time
```

* 배치파일을 생성해서 실행하면 적용 및 재시작을 진행합니다.
* 동기화 상태를 확인합니다.
``` command
w32tm /query /status
```
* ![image](https://user-images.githubusercontent.com/84366784/143389925-f9355196-30d1-4d73-b68c-7ba91f01a80f.png)
  
* 정상 동작하지 않는경우 방화벽을 확인합니다.
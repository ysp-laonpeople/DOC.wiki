## docker를 이용한 rabbitMQ
* docker를 사용해 rabbitMQ를 구동합니다.
  
### docker-compose.yml
``` yml
version: "3.2"
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: "rabbitmq"
    ports:
        - "5672:5672"
        - "15672:15672"
    volumes:
        - "d:/docker/rabbitmq:/var/lib/rabbitmq/"
        - "d:/docker/rabbitmq:/var/log/rabbitmq"

```
  
### 실행
* docker-compose.yml 파일의 폴더로 이동합니다.
* docker를 실행합니다.
```
docker-compose up -d 
```
  
### rabbitMQ 화면
* guest/guest 로 접속합니다.
* ![image](https://user-images.githubusercontent.com/84366784/151462555-626ee783-f8c1-4863-9491-9d6a332d9d7f.png)
* ![image](https://user-images.githubusercontent.com/84366784/151462481-3f410d90-4770-4e0e-8b73-3a7ccac6878f.png)
# Akka 시작하기
## Akka .net 설치하기
* Console Application 프로젝트를 생성합니다.
* 솔루션 선택 후 마우스 우클릭 합니다.
* NugetPacket 관리를 선택합니다.
* ![image](https://user-images.githubusercontent.com/84366784/120420651-b6431c80-c39f-11eb-9ce3-e44928482749.png)
* Akka를 검색하고 설치합니다.
* ![image](https://user-images.githubusercontent.com/84366784/120420809-0b7f2e00-c3a0-11eb-8b63-de1034e27dae.png)
## TestCode
* ActorA.cs를 생성합니다.
* ReceiveActor를 상속받습니다.
* 기본 string 타입 수신을 구현합니다.
``` csharp
using Akka.Actor;
using System;

namespace AkkaTest
{
    public class ActorA: ReceiveActor
    {
        public ActorA()
        {
            Events();
        }
        void Events()
        {
            Receive<string>(msg => {
                Console.WriteLine($"Receive Message:{msg}");
            });
        }
    }
}
```
* Program.cs 에 Actor를 생성합니다.
* 사용자 키를 입력 받아 해당 내용을 ActorA로 Tell 합니다.
```csharp
using Akka.Actor;
using System;

namespace AkkaTest
{
    class Program
    {
        static void Main(string[] args)
        {
            var system = ActorSystem.Create("AkkaTest");
            IActorRef actorA = system.ActorOf(Props.Create<ActorA>(), "ActorA");            

            while (true)
            {
                Console.WriteLine("Write message...");
                var readLine = Console.ReadLine();
                actorA.Tell(readLine);
            };
        }
    }
}

```
* 프로그램을 실행합니다.
* 입력한 내용을 ActorA가 정상적으로 수신받아 처리하는지 확인합니다.
* ![image](https://user-images.githubusercontent.com/84366784/120442388-82c4ba00-c3c0-11eb-9d37-b50151c830eb.png)
# 정리
* Actor는 각 개별 Thread로 MessageQueue를 가지고 있습니다.
* Actor는 비동기로 처리되기 때문에 다음 "Write message..."가 "Receive Message:testcode"보다 먼저 처리됩니다.

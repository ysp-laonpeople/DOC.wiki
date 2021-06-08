# PinnedDispathcer
* https://getakka.net/articles/actors/dispatchers.html
* ThreadPool관련 사용자 설정이 필요한 경우 Dispather를 사용합니다.
* 특정 Actor를 지정된 Thread로 사용하기 위해 사용합니다.
* Akka.net 연습 코드를 기반으로 합니다.
  * https://github.com/ysp-laonpeople/DOC/wiki/%5BC%23%5D-Akka.net

# TestCode
## app.config
* HOCON 설정을 사용합니다.
``` csharp
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
	<configSections>
		<section name="akka" type="Akka.Configuration.Hocon.AkkaConfigurationSection, Akka" />
	</configSections>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2" />
    </startup>
	<akka>
		<hocon>
			<![CDATA[
        akka {  
		    actor{
                pinned-dispatcher 
		        {
                      type = "PinnedDispatcher"
                      executor = "fork-join-executor"
                }
	        }
        }
            
    ]]>
		</hocon>
	</akka>	
</configuration>
```
# program.cs
* ActorB를 Pinned하여 사용합니다.
``` csharp
var system = ActorSystem.Create("AkkaTest");
IActorRef actorB = system.ActorOf(Props.Create<ActorB>().WithDispatcher("akka.actor.pinned-dispatcher"), "ActorB");
IActorRef actorA = system.ActorOf(Props.Create<ActorA>(actorB), "ActorA");           
```
# Thread
* ActorB는 Pinned되어 ThreadID가 변경되지 않습니다.
* ![image](https://user-images.githubusercontent.com/84366784/121141453-ec880c80-c875-11eb-99ae-53fe1d94e109.png)
* ActorA는 ThreadID가 변경됨을 확인합니다.
* ![image](https://user-images.githubusercontent.com/84366784/121141751-48529580-c876-11eb-9e3c-4875716d7e46.png)
* ![image](https://user-images.githubusercontent.com/84366784/121141855-61f3dd00-c876-11eb-9599-55c95aa333ee.png)



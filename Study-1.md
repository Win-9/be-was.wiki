## HTTP Body읽기

HTTP Body를 읽을 때 BufferdReader대신 InputStream으로 읽는 것이 권장된다. 우선 body의 값이 텍스트 데이터일 경우는 아무 상관이 없다.    
그러나 byte데이터가 담아지게 될 경우 이를 읽는 것이 문제가 될 수 있다.


### InputStream

InputStream을 읽을 경우 1byte씩 데이터를 읽어오기 때문에 이진 데이터를 읽어 오는데 적합하다.   
데이터를 읽어온 후에 이를 사람이 읽어 올 수 있도록 charactor로 변환 시켜야 할 경우가 있는데    
이 경우 일일히 변환시키는 것 보다 InputStreamReader를 통해 값을 가져옴과 동시에 변환시키는 것이 편리한다.   

InputStreamReader는 바이트 스트림에서 문자 스트림으로의 브리지역할을 하여 문자로 디코딩 역할을 한다.    
이 클래스를 사용하면 바이트 스트림에서 문자 스트림으로 효과적으로 변환할 수 있습니다. 이때 문자 인코딩을 지정할 수 있어,    
다양한 문자 인코딩을 가진 데이터를 처리하는 데 유용하다.

### BufferedReader

BufferedReader는 내부적으로 버퍼를 사용하여 데이터를 읽어온다. 이로 인해 `InputStream`을 직접 사용하는 것보다 효율적으로 데이터를 읽어올 수 있다.   
또한 `readLine()` 메소드를 제공하여 한 줄씩 텍스트를 읽어올 수 있어, 텍스트 기반의 프로토콜을 다룰 때 편리하다.   

`BufferedReader`를 사용하여 이진 데이터를 읽거나, 특정 바이트 수만큼 데이터를 읽는 것은 권장되지 않는다.    
이는 `BufferedReader`가 내부적으로 버퍼를 사용하여 데이터를 읽어오기 때문에, 예상치 못한 결과를 초래할 수 있습니다.    
예를 들어, 요청한 바이트 수보다 더 많은 데이터를 읽어오거나, 데이터를 미리 읽어와서 다음에 읽어야 할 데이터를 미리 소비해버릴 수 있다.   

그럼에도 불구하고 `BufferedReader`를 사용하여 HTTP 본문을 읽는 것이 정상적으로 동작하는 경우,    
아마도 HTTP 본문이 텍스트 형태이고 본문 전체를 읽는 경우일 것입니다. `BufferedReader`의 `read()` 메소드를 사용하여 특정 바이트 수만큼 데이터를 읽는 것이 아니라,    
`readLine()` 메소드를 사용하여 본문 전체를 읽어올 수 있기 때문입니다.

그러나 이 방법은 HTTP 본문이 텍스트 형태일 때만 사용할 수 있고, `Content-Length` 헤더에 지정된 바이트 수만큼 데이터를 정확히 읽어오지는 않습니다.    
따라서 이 방법이 항상 안전하게 동작하지는 않으므로, 일반적으로는 `InputStream`을 사용하여 HTTP 본문을 읽는 것이 권장됩니다.   

### InputStreamReader

InputStreamReader를 사용할 경우 **`InputStreamReader`는 내부적으로 버퍼를 사용하지 않으므로, `BufferedReader`와 달리 미리 데이터를 읽어오는 문제는 없습니다.**

**그러나 `InputStreamReader`는 텍스트 데이터를 처리하는 데 최적화되어 있으므로, HTTP 본문이 이진 데이터일 경우에는 적절하지 않습니다.    
이 경우에는 `InputStream`을 바로 사용해야 합니다.**


**참고**

https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html

---
## IO, NIO


### IO

데이터는 사용자로부터 키보드를 통해 입력될 수도 있고, 파일 또는 네트워크로부터 입력될 수도 있다. 데이터는 반대로 모니터로 출력될 수 있다.    
자바에서 데이터는 Stream을 통해 흘러나간다. 스트림은 단일 방향으로 연속적으로 흘러나가는 것을 말한다.   

**Stream**

- 파일을 읽기 위한 InputStream과 쓰는 OutputStream 객체가 존재
- 단방향으로 데이터가 흐름

**Blocking mode**

- read(), write()를 수행할 대 쓸 데이터가 있을 때 까지 blocking된다. IO Thread가 블로킹되면 다른 일을 할 수가 없고, 
빠져나오기 위해 interrupt 할 수 없으며 스트림을 닫는 것이 유일한 방법이다.

프로그램이 출발지냐 또는 도착지냐에 따라서 스트림의 종류가 결정되는데, 프로그램이 데이터를 입력받을 때에는 입력 스트림(InputStream)이라고 부르고,    
프로그램이 데이터를 보낼 때에는 출력 스트림(OutputStream)이라고 부른다. 프로그램이 네트워크상 다른 프로그램과 데이터 교환을 하기 위해서는    
양쪽 모두 입력스트림과 출력스트림이 따로 필요하다.   


Java의 기본적인 데이터 입출력 API는 `java.io` 패키지에서 제공하고 있습니다. `java.io` 패키지에는 파일 시스템의 정보를 얻기 위한 File 클래스와    
데이터를 입출력하기 위한 다양한 입출력 스트림 클래스를 제공하고 있다.


### NIO

Java NIO는 New Input/Output의 약자로 채녈이 양방향 버퍼를 통해 외부 데이터와 통신한다. 즉, NIO는 IO와 다르게 읽기/쓰기를 하나의 통로로 해결한다.

가장 큰 특징은 비동기 방식을 지원한다는 것이다. 즉, IO작업이 진행중에도 유저 프로세스의 작업을 중단시키지 않는다.

자바의 NIO는 기존의 IO API를 대체하기 위해 도입되었다.

**Buffer**

- 데이터를 전달하는 임시 저장장치이며, 기본적으로 입출력 전송 속도 차이에 대한 성능을 보완하기 위해 사용된다.

![image](https://github.com/Win-9/be-was/assets/80390524/3c3379e2-9f6d-426b-aa1f-e79eddd270b8)   


**Channel**

- io와 다르게 Non-Blocking방식도 가능하지만, Nonblock방식으로 동작하는 것이 아님
- 양방향으로 데이터가 흐르고, ByteChannel, FileChannel을 만들어 읽고 쓴다

**Non-Blocking-IO**

- 스레드가 버퍼로 데이터를 읽어달라고 채널에 요청할 때, 채널이 버퍼에 데이터를 채워놓는 동안 스레드는 다른 작업이 수행 가능하다.    
이후 데이터를 모두 채워 넣으면 스레드는 해당 버퍼를 이용하여 계속 처리를 진행할 수 있다. 반대로의 경우도 가능하다.   

- Interrupt가 가능하므로 이를 이용하여 빠져나올 수 있다.

**Selector**

- NIO에는 여러 개의 채널에서 이벤트를 모니터링할 수 있는 셀렉터가 포함되어있다.   

**NIO의 데이터 처리 순서**

<img width="435" alt="image" src="https://github.com/Win-9/be-was/assets/80390524/80a57ffc-0225-4ec7-8118-708d53bc57b0">   


Selector를 생성하고 Selector에 Channel들을 등록한다. 


**[Send]**

1. Selector(Acceptor Single Thread Queue)를 생성하고 Selector에 Channel(ServerSocket)들을 등록(Write)한다.
이과정에서 Selector는 단일 스레드로 멀티스레드처럼 처리가 가능하는데 이 동작이 multiplexing이라 할 수 있다.

2. Channel 들은 처리할 이벤트를 양방향 Buffer에 등록(Write)한다.

3. Buffer는 해당 이벤트(notify)를 연관된 비즈니스 로직 or 연관된 시스템에게 보낸다.

[**Receive]**

1. 비즈니스 로직 or 연관된 시스템이 처리한 데이터를 양방향 Buffer로 받는다.
    
`이때 버퍼(가상 주소)를 사용하여 물리 메모리에 커널 영역의 가상 주소와 매핑시켜 커널 영역에서 유저 영역으로 데이터를 복사하지 않고 바로 참조한다.` 
    

java.io.Files패키지는 File I/O를 담당하는데 Files.newBufferedReader(), Files.newInputStream() 및 Writer는 blocking 방식이다.    
성능면에서 FILE IO에 사용되는 Channel은 blocking모드로 동작하지만 데이터를 buffer를 통해 이동하므로 기존 io패키지에서 사용하는 Stream IO에서    
병목을 유발하는 몇가지 레이어를 건너뛸 수 있어서 성능상의 이점을 누릴 수 있다.   


**성능**

NIO는 다수의 Channel들을 하나의 thread를 사용해서 관리할 수 있으므로 scalability가 좋고, 비동기 방식이므로 데이터 처리는 좀 더 복잡하다.    
매번 소량의 데이터를 몇 천 개의 connection을 관리할 필요가 있다면 NIO로 구현하는 것이 더 이점이 있다.    
유사하게 다른 컴퓨터와 많은 연결을 해야 한다면 외부 연결을 하나의 스레드로 관리하는 것이 더욱 이득이다.

반대로 클라이언트 수는 적고 데이터가 대용량이면서 순차처리가 되야 하는 경우는 IO로 구현하는 것이 좋다. NIO는 버퍼 할당 크기도 문제고,    
모든 입출력 작업에 버퍼를 무조건 사용해야 하므로 즉시 처리하는 IO보다 복잡하다.   

---


## JVM

java는 OS에 종속적이지 않다는 특징을 가진다. 종속받지 않고 실행되기 위해서는 Java를 실행시킬 수 있는 무언가가 필요한데, OS에 종속받지 않고 CPU가 자바를 인식 및 실행 할 수 있게 하는 가상 컴퓨터인 JVM이 필요하다.

Java원시코드(.java)는 CPU가 인식하지 못하므로 이를 기계어로 컴파일 해주어야한다. 자바가 바로 OS가 인식하는 기계어로 컴파일되는 것이 아니라 JVM이 인식할 수 있는 java bytecode(.class)로 변환된다. 즉, 자바 컴파일러가 원시코드를 바이트콛로 변환시킨다. 해당 바이트코드 역시 기계어가 아니므로 JVM이 이를 OS가 이해할 수 있도록 해석해주어 이를 실행시킬 수 있다.



**Byte Code**

VM에서 돌아가는 실행 프로그램을 위한 이진 표현법. javac에 의해 변환된 코드의 명령어 크기가 1바이트라 자바 byte code라고 부른다. 이는 다시 바이너리코드로 변환된다.





### JIT 컴파일

JIT컴파일은 동적 번역이라고 한다. JIT 컴파일러는 프로그램이 실행하는 시점에 기계어로 번역하는 컴파일러이다. 이는 인터프리터가 느리다는 단점을 보완하기 위해 도입되었다.

- 인터프리터 방식으로 실행하다가 적절한 시점에 바이트코드를 컴파일하여 기계어로 변경하고, 인터프리팅대신 기계어로 직접 실행하는 방식이다.
    
    

기계어는 캐시에 보관하기 때문에 한번 컴파일된 코드는 빠르게 수행이 가능하다. JIT컴파일러가 컴파일하는하는 과정은 바이트코드를 인터프리팅하는 것보다 훨씬 오래 걸리므로 한번만 실행되는 코드라면 컴파일이 아닌 인터프리팅이 훨씬 유리하다.

- 따라서 JIT을 사용하는 JVM들은 내부적으로 메소드들이 얼마나 자주 수행 되는지 체크하고 일정 정도를 넘을때에만 컴파일을 수행한다.
    
    
    자바에서는 실제 바이트코드를 실행하는 시점에서 JVM이 바이트코드를 JIT 컴파일을 통해 기계어로 변환한다.



    

### JVM 구성요소

JVM은 Class Loader, Execution Engine, Runtime Data Area로 이루어진다.




**클래스로더**

JVM 내로 클래스파일을 런타임에 클래스를 로드하고 링크하는 특징이 있다.   

이 동적 로드를 담당하는 부분이 클래스로더이다. 

1. Bootstrap Class Loader

JVM 시작 시 가장 최초로 실행되는 클래스로더이다. 자바 클래스를 로드하는 것이 아닌 자바 클래스를 로드할 수 있는 자바 자체의 클래스 로더와 최소한의 자바 클래스(Object, class loader)만을 로드한다.

- java 9이후 Jre라이브러리와 JDK 내부 클래스가 아닌 ClassLoader내 최상위 클래스들만 로드한다.
    
    
2. Extension Class Loader

부트스트랩 클래스 로더를 부모를 갖는 클래스 로더로서, 확장 자바 클래스들을 로드한다. 

`java.ext.dirs`환경 변수에 설정된 디렉토리의 클래스 파일을 로드한다.

3. System class Loader

프로그램 실행 시 지정한 classPath에 있는 클래스 파일 혹은 jar에 속한 클래스들을 로드한다.




**클래스로더의 동작방식**

- JVM 메소드 영역에 클래스가 로드되어 있는지 확인한다.
    - 로드되어 있지 않은 경우, System Class Loader에 클래스 로드를 요청한다.
- System Class Loader는 Extension Loader에 요청 위임한다.
- Extension Loader는 Bootstrap Class Loader에 요청을 위임한다.
- Bootstrap Class Loader는 BootStrap classPath에 해당 클래스가 있는지 확인한다.
- Extension Loader는 확장 classPath에 해당 클래스가 있는지 확인한다.
- System class Loader는 시스템 classPath에 해당 클래스가 있는지 확인한다.
    - 이 단계까지 클래스를 찾지 못하면 ClassNotFoundException을 발생시킨다.



### 동적 클래스 로딩

자바의 클래스 로딩은 클래스 참조 시점에 JVM에 코드가 링크되고, 실제 런타임 시점에 로딩되는 동적 로딩을 거친다. 런타임에 동적으로 클래스를 로딩한다는 것은 JVM이 미리 모든 클래스를 메소드 영역에 로딩하지 않는다는 것이다.




**로드타임 동적로딩**

하나의 클래스를 로드할 때 동적으로 다른 클래스를 로딩하는 것

```java
public class HelloWorld { 
        public static void main(String[] args) { 
                System.out.println("안녕하세요!"); 
        } 
}
```

1. JVM이 시작되고 Bootstrap Class Loader가 생성된 후에 모든 클래스가 상속받고 있는 Object클래스를 읽어온다.
2. Class Loader는 명령 행에서 지정한 HelloWorld클래스를 로드하기 위해 .class를 읽는다.
3. 로딩하는데 필요한 `java.lang.String`과 `java.lang.System` 을 로드한다.




**런타임 동적로딩**

클래스 로딩이 아닌, 코드를 실행하는 순간에 클래스를 로딩하는 것

```java
public class RuntimeLoading { 
        public static void main(String[] args) { 
                try { 
                        Class cls = Class.forName(args[0]); 
                        Object obj = cls.newInstance(); 
                        Runnable r = (Runnable) obj; 
                        r.run(); 
                } catch (Exception e) {
                        e.printStackTrace();
                }
        }
}
```

1. .forName()이 실행되기 전 해당 클래스에서 어떤 클래스를 참조하는지 알 수 없다.
2. main이 실행되고, forName()을 호출하는 순간에 해당 클래스를 로딩한다.


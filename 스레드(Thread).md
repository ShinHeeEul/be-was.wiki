# 스레드 모델

## 스레드
![](https://velog.velcdn.com/images%2Fckstn0777%2Fpost%2F90ff14b1-01b1-48b4-832a-038732263dfa%2Fimage.png)
### User Thread(사용자 스레드)
#### 특징
- 커널 영역의 상위에서 지원
- 사용자 레벨의 라이브러리를 통해 구현
- 라이브러리는 스레드의 생성 및 스케쥴링 등에 관한 관리 기능을 제공
#### 장점
- 동일한 메모리 영역에서 스레드가 생성&관리되므로 속도가 빠름
#### 단점
- 하나의 스레드가 시스템 호출 등으로 중단되면 나머지 모든 스레드 역시 중단됨
  - 원인 : 커널이 프로세스 내부의 스레드를 인식하지 못하며, 해당 프로세스를 대기 상태로 전환하기 떄문

### Kernel Thread(커널 스레드)
#### 특징
- 운영체제가 지원하는 스레드 기능으로 구현
- 커널이 스레드의 생성 및 스케쥴링 관리
#### 장점
- 스레드가 시스템 호출 등으로 중단되더라도, 커널은 프로세스 내의 다른 스레드를 중단시키지 않고 계속 실행해줌
- 다중처리기 환경에서 여러 개의 스레드를 각각 다른 처리기에 할당할 수 있음
#### 단점
- 사용자 스레드에 비해 생성 및 관리하는 것이 느림
---
### 멀티 스레드 모델
#### 다대일 모델(Many-to-One)
![](https://velog.velcdn.com/images%2Fckstn0777%2Fpost%2Fb31eb92b-09ee-4bdc-ac4a-d7c2a071e1c3%2Fimage.png)
##### 특징
- **여러 개의 사용자 수준 스레드들이 하나의 커널 스레드(프로세스)로 매핑되는 방식**
- 사용자 수준에서 스레드 관리가 이루어짐
- 주로 커널 스레드를 지원하지 않는 시스템에서 사용
- 현재 거의 안씀
##### 단점
- 한번에 하나의 스레드만 커널에 접근할 수 있음
- 동시성 지원 불가(= 여러 개의 스레드가 동시에 시스템 호출x)
- 커널 입장에서 사용자 수준 스레드들 인식 불가
 - 다중처리기 환경이라도 여러 개의 프로세서에 분산하여 수행할 수 없음.

#### 일대일 모델(One-to-One Model)
![](https://velog.velcdn.com/images%2Fckstn0777%2Fpost%2F6f432432-b3cd-4932-aa32-38b233e621b2%2Fimage.png)
##### 특징
- **사용자 스레드들을 각각 하나의 커널 스레드로 매핑시키는 방식**
- 사용자 스레드가 생성되면 그에 따른 커널 스레드가 생성
- 윈도우와 리눅스가 이 모델을 구현 중
##### 장점
- 다-대-일 방식의 시스템 호출 시 다른 스레드들이 중단되는 문제 해결 가능
- 여러 개의 스레드를 다중처리기에 분산하여 동시에 수행할 수 있음
##### 단점
- 커널 스레드가 한정된 자원을 사용
 - 무한정 생성할 수 없음
- 스레드를 생성할 때 갯수를 염두해 두어야 함


#### 다대다 모델(Many-to-Many Model)
![](https://velog.velcdn.com/images%2Fckstn0777%2Fpost%2Fc4d8b255-0a73-4beb-8013-de0968ea42d0%2Fimage.png)
##### 특징
- **여러 개의 사용자 스레드를 여러 개의 커널 스레드로 매핑시키는 모델**
- 다-대-일 방식과 일-대-일 방식의 문제점을 해결하기 위해 고안
- 커널 스레드는 생성된 사용자 스레드와 같은 수 또는 그 이하로 생성되어 스케쥴링
##### 장점
- 다음 단점들 보완
  - 다-대-일 방식 : 스레드가 시스템 호출시, 다른 스레드가 중단되는 현상
  - 일-대-일 방식 : 사용할 스레드의 수에 대해 고민하지 않아도 됨
- 커널이 자동으로 사용자 스레드와 커널 스레드의 매핑을 적절하게 조절
---
### Thread Library
#### 특징
- 프로그래머에게 thread를 생성하고 관리하도록 API 제공
#### 구현 방법
- kernel의 지원없이 완전히 user space에서만 library를 제공하는 것.
 <br>**주의❗** <br>
  이 경우, 라이브러리 함수를 호출하는 것 : 사용자 공간의 지역함수를 호출하는 것!
- 운영체제에 의해 kernel space에서 구현.
 <br>**주의❗** <br>
  이 경우, 라이브러리 함수를 호출하는 것 : kernel system call을 호출하는 것!
#### thread library 예시
- POSIX Pthreads
  - POSIX 표준 thread의 확장판
  - kernel 수준의 library
  - UNIX와 Linux System에서 Pthreads로 구현
- Win32 Threads
  - Windows System에서 제공하는 kernel 수준의 library
- Java threads
  - JVM이 실행되고 있는 OS와 hardware에 기반되어 구현.

# 자바 스레드 모델
## 버전별 차이
### JDK 1.0 (1996년 1월)
- Thread, Runnable 클래스 등장 -> Green Thread, 이후 버전에선 Native Thread
- Green Thread vs Native Thread
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FBanD4%2FbtrSKvug5fT%2F8XUA03bCnXGXmG3LRqMzV0%2Fimg.png)

### J2SE 5 (2004년 9월)
- Concurrency API(Concurrent package)
  - API를 사용하여 병렬 프로그래밍 혹은 멀티 스레드를 손쉽게 구현

### Java SE 7 (2011년 7월)
- 새로운 Concurrency API 추가
- [Work Stealing Thread Pool](https://blog.naver.com/jjoommnn/220240780407) 추가
  - Thread Pool마다 각자의 Work Queue를 갖는데 자신의 Queue를 다 수행하면, 다른 Thread Pool의 Work를 나눠 갖어 처리

### Java SE 8 (2014 3월)
- [Work Stealing Thread Pool](https://blog.naver.com/jjoommnn/220240780407) 개선

### Java SE 10 (2018년 3월)
-  병렬 처리 가비지 컬렉션
-  개별 쓰레드로 분리된 Stop-The-World
  - 가비지 컬렉터를 실행하기 위해 JVM이 애플리케이션을 멈추는 것.
  - 가비지 컬렉션 스레드이외의 모든 스레드 정지
  - 가비지 컬렉션 완료 후 애플리케이션 실행

### Java SE 19 (2022년 9월)
- [가상 스레드](https://findstar.pe.kr/2023/04/17/java-virtual-threads-1/) (프리뷰)
  - 기존의 전통적인 Java 스레드(OS 기반의 플랫폼 스레드)에 더해 새롭게 추가되는 경량 스레드
  - OS 스레드를 이용하지 않고, JVM 자체적으로 내부 스케쥴링을 통해 사용할 수 있는 경량 스레드 제공
  - 하나의 Java 프로세스가 수십만~수백만 개의 스레드를 동시 실행
  - Non-blocking 방식의 Reactive Programming과 기존 스레드 방식의 이점을 동시에 취할 수 있음.
  - 가상 스레드가 JVM 내부에서 알아서 스케쥴링 해주기 때문에 가상 스레드 풀을 사용하지 않음.
  - 디버깅 용이
  - 2023년 9월 릴리즈 예정인, Java 21에서 추가될 예정

![](https://findstar.pe.kr/images/posts/java/virtual-thread/virtual-thread-mount-and-unmount.png)
<img width="718" alt="스크린샷 2023-07-10 오후 5 19 57" src="https://github.com/ShinHeeEul/be-was/assets/83682424/c61b3b9d-a1e7-43c0-95d1-756f6cd25594">

- 멀티 스레드 프로그래밍을 단순화하는 Structured Concurrency API(인큐베이터 단계)
  - 다중 스레드 코드의 유지 보수성, 신뢰성 및 관찰성을 향상시키기 위해 등장
  - ```StructuredTaskScope```클래스를 사용하여 스레드 범위를 만들고 포크
  - ```join()```메서드를 사용하여 작업의 결과가 전달될 때까지 모든 작업 블록 가능

### Java SE 20 (2023년 3월)
- 가상 스레드 (두번째 프리뷰)
- structured Concurrency(두번째 인큐베이터 단계)
## 스레드
  - 스레드(Thread) : 프로세스 안에서 실질적으로 작업을 실행하는 단위
  - 자바에서는 JVM(Java Virtual Machine)에 의해 관리 
  - 프로세스에는 적어도 한 개 이상의 스레드가 존재
  - Main 스레드 하나로 시작하여 스레드를 추가 생성하게 되면 멀티 스레드 환경이 됨.
  - 이라한 스레드들은 프로세스의 리소스를 공유하기 때문에 효율적, but 잠재적인 문제점에 노출될 수도 있음.

### 스레드의 생성자와 메소드
#### 생성자
  - ```Thread()``` : 새로운 스레드 객체 할당
  - ```Thread(String name)``` : 새로운 스레드 객체가 할당되며, 스레드 이름은 name으로 설정됨
  - ```Thread(Runnable target)``` :  Runnable target이 구현된 스레드 객체 할당
  - ```Thread(Runnable target, String name)``` : Runnable target이 구현된 스레드 객체가 할당되면 스레드 이름은 name으로 설정

#### 메소드
  - ```void run()``` : 스레드의 실행코드가 작성되는 메소드로 사용자는 run() 메소드를 오버라이드하여 사용
  - ```void start()``` : 스레드가 시작되도록 요청하는 메소드로 JVM은 해당 스레드의 run() 메소드를 호출
  - ```void interrupt()``` : 스레드를 중지
  - ```void join()``` : 이 스레드가 끝날 때까지 기다림
  - ```void join(long millis)``` : 최대 millis 시간동안 이 스레드가 끝날 때까지 기다림.
  - ```static void sleep(long millis)``` : millis 시간동안 현재 스레드를 일시중지 시킴.
  - ```static Thread currentThread()``` : 현재 실행중인 스레드 객체의 참조값을 반환.
  - ```long getId()``` : 스레드의 Id를 반환
  - ```String getName()``` : 스레드의 이름을 반환
  - ```int getPriority()``` : 스레드의 우선순위 값을 반환.(우선순위 범위 : 1~10)
  - ```Thread.State getState()``` : 스레드의 state 값을 반환
  - ```ThreadGroup getThreadGroup()``` : 스레드가 속한 스레드 그룹을 반환
  - ```static boolean interrupted()``` : 현재 스레드의 interrupted 여부를 반환
  - ```boolean isInterrupted()``` : 이 스레드의 interrupted 여부를 반환
  - ```boolean isAlive()``` : 이 스레드가 살아있는지 여부를 반환
  - ```boolean isDaemon()``` : 이 스레드가 데몬 스레드인지 여부를 반환
  - ```void setDaemon(boolean on)``` : 이 스레드를 데몬 스레드로 변경
  - ```void setName(String name)``` : 이 스레드의 이름을 name으로 변경
  - ```void setPriority(int newPriority)``` : 이 스레드의 우선순위를 newPriority로 변경
  - ```String toString()``` : 이 스레드의 이름, 우선순위, 스레드 그룹등의 정보를 담은 문자열을 반환.

### 스레드 생성방법
#### Thread 클래스 상속 방식
  - Thread 클래스를 상속한 클래스 정의
  - run() 메소드를 오버라이드하여 스레드 코드 작성
  - 스레드 객체 생성하기
  - start() 메소드로 스레드 시작
```java
public class HelloWorld {
	public static void main(String[] args) {
		MyThread mt1 = new MyThread();		// 3.스레드 객체 생성
		mt1.start();				// 4.스레드 실행
	}
}

class MyThread extends Thread {			// 1.Thread 클래스 상속한 클래스 정의
	public void run() {				// 2.run()메소드 오버라이드 및 스레드 코드 작성
		System.out.println(this.getName());
	}
}
```

#### Runnable 인터페이스 구현 방식
  - Runnable 인터페이스를 구현하는 클래스 정의
  - run() 메소드를 오버라이드하여 스레드 코드 작성
  - Runnable 객체 생성
  - Thread 객체 생성
  - start() 메소드로 스레드 시작


```java
public class HelloWorld {
	public static void main(String[] args) {
		Runnable r1 = new MyThread();		// 3.Runnable 객체 생성
		Thread t1 = new Thread(r1);		// 4.Thread 객체 생성
		t1.start();				// 5.스레드 실행
	}
}

class MyThread implements Runnable {		// 1.Runnable 인터페이스를 구현하는 클래스 정의
	public void run() {				// 2.run()메소드 오버라이드 및 스레드 코드 작성
		System.out.println(Thread.currentThread().getName());
	}
}
```

#### Thread와 Runnable 비교
<img width="935" alt="스크린샷 2023-07-10 오후 3 57 16" src="https://github.com/ShinHeeEul/be-was/assets/83682424/da067385-867f-4905-923b-1b2002764652"><br>
- Runnable은 익명 객체 및 람다로 사용할 수 있음.
- Thread는 별도의 클래스를 만들어야 함. 
- Thread 클래스를 상속받으면 다른 클래스를 상속받을 수 없음.
-주로 Runnable을 많이 사용

#### Thread와 Runnable의 단점 및 한계
- 지나치게 저 수준의 API(쓰레드 생성)에 의존함
- 값의 반환이 불가능
- 매번 쓰레드 생성과 종료하는 오버헤드가 발생
- 쓰레드들의 관리가 어려움

# Ref
- [스레드 모델, 사용](https://velog.io/@ckstn0777/OS-%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%AA%A8%EB%8D%B8-%EC%82%AC%EC%9A%A9)
- [JVM 알아보기 - (6) Thread, Java Thread Model](https://e-una.tistory.com/70)
- [[Java] 자바 - Thread란? 스레드 개념 및 사용방법](https://kadosholy.tistory.com/121)
- [[Java] Thread와 Runnable에 대한 이해 및 사용법](https://mangkyu.tistory.com/258)
- [Vitrual Thread란 무엇일까? (1)](https://findstar.pe.kr/2023/04/17/java-virtual-threads-1/)
- [Structured Concurrency in Java 19](https://www.baeldung.com/java-structured-concurrency)
- [ForkJoinPool에 사용된 Work Stealing Queue(1)](https://blog.naver.com/jjoommnn/220240780407)
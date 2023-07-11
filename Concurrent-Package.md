# ConCurrent 패키지
- 병행 프로그래밍에서 유용하게 사용하는 패키지
  
## java.util.concurrent
- Java 5에서 추가된 패키지
- 동기화가 필요한 상황에서 사용할 수 있는 다양한 유틸리티 클래스 제공
  - **Locks** : 상호 배제를 사용할 수 있는 클래스 제공
  - **Atomic** : 동기화가 되어 있는 변수 제공
  - **Executors** : 쓰레드 풀 생성, 쓰레드 생명 주기 관리, Task 등록과 실행 등을 간편하게 처리
  - **Queue** : thread-safe한 FIFO queue 제공
  - **Synchronizers** : 특수한 목적의 동기화를 처리하는 5개의 클래스(**Semaphore, CountDownLatch, CyclicBarrier, Phaser, Exchanger**)제공

## java.util.concurrent.locks
- locks 패키지엔 상호 배제를 위한 Lock API가 정의되어 있음.
- java의 synchronized 블록을 사용했을 때와 동일한 메커니즘으로 동작
- 내부적으로 synchronized를 사용해 구현
- 이를 더욱 유연하고 정교하게 처리하기 위해 사용하는 것이지 대체하는 목적을 가지진 않음.

### Interface
- ```Lock``` : 공유 자원에 한번에 한 쓰레드만 read, write를 수행
- ```ReadWriteLock``` : Lock에서 한단계 발전된 매커니즘을 제공하는 인터페이스, 공유 자원에 여러 개의 쓰레드가 read 가능, write는 한 쓰레드만 가능
- ```Condition```: Object 클래스의 monitor method인 wait, notify, notifyAll메서드를 대체
  - wait -> await
  - notify -> signal
  - notifyAll -> signalAll

### Interface의 구현체
- ReentrantLock : Lock의 구현체. 임계영역의 시작 지점과 종료 지점을 직접 명시
- ReentrantReadWriteLock: ReadWriteLock의 구현체

### 주요 메서드
- ```lock()```: Lock 인스턴스에 잠금을 걸어둠. unlock()을 호출할 때까지 실행이 비활성화
- ```lockInterruptibly()``` : 현재 쓰레드가 interrupted 상태가 아닐 때 Lock 인스턴스에 잠금. interrupted 상태라면 InterruptedException 발생
- ```tryLock()``` : 즉시 Lock 인스턴스에 잠금을 시도하고 성공 여부를 boolean 타입으로 반환
- ```unlock()``` : Lock 인스턴스의 잠금을 해제
- ```newCondition()```: 현재 Lock 인스턴스와 연결된 Condition 객체를 반환

### synchronized vs Lock
- **fairness(공정성)**
  - 모든 쓰레드가 자신의 작업을 수행할 기회를 공평하게 갖는 것
  - synchronized : 공정성 미지원, Lock : 공정성 지원
- synchronized :  블록 구조 -> 하나의 메서드 안에서 임계 영역의 시작과 끝이 있어야 함(코드가 간결)
- Lock : lock(), unlock()으로 시작과 끝을 명시 -> 여러 메서드에 나눠서 작성 가능(다양한 기능 지원)

## Atomic Type
- 멀티 쓰레드 환경에서 최신 데이터임이 보장되는 변수(CAS 알고리즘 : 현재 값과 실제 메모리 값이 일치할 때만 업데이트)
- ```Atomic``` : 예약어인 ```volatile```, ```synchronization```와 달리 java.util.concurrent.atomic 패키지의 클래스
- 단일 변수에 대해서 Atomic Operations 지원
- 주요 Class
  - ```AtomicBoolean```
  - ```AtomicInteger```
  - ```AtomicLong```
  - ```AtomicIntegerArray```
  - ```AtomicDoubleArray```
- 주요 Method
  - ```get()``` : 현재 값 반환
  - ```set(newValue)``` : newValue로 값을 업데이트
  - ```getAndSet(newValue)``` : 원자적으로 값을 업데이트하고 원래의 값을 반환
  - ```compareAndSet(expect, update)``` : 현재 값이 예상하는 값(=expect)과 동일 시 update 후, true 반환
  - ```addAndGet(delta)```, ```getAndAdd(delta)```, ```getAndDecrement()``` 등의 메서드 추가 제공

## Executor
- 쓰레드 풀, 큐 등 다양한 대용량 처리 기능을 제공
- Executor 구현체를 통해 제공
<img width="667" alt="스크린샷 2023-07-11 오전 10 14 07" src="https://github.com/ShinHeeEul/be-was/assets/83682424/a15f63b2-e36d-46e1-867d-7f44620839a3">

### Executor 인터페이스
- 제공된 작업(Runnable 구현체)을 실행하는 객체가 구현해야 할 인터페이스. 
- 작업을 제공하는 코드와 작업을 실행하는 메커니즘의 사이의 커플링을 제거해줌.
```java
public interface Executor {
    void execute(Runnable command);
}
```
- ExecutorService newFixedThreadPool(int nThreads)
  - 최대 지정한 개수 만큼 쓰레드를 가질 수 있는 쓰레드 풀을 생성
  - 실제 생성되는 객체 : ThreadPoolExecutor

- ScheduledExecutorService newScheduledThreadPool(int corePoolSize)
  - 지정한 개수만큼 쓰레드가 유지되는 스케쥴 가능한 쓰레드 풀을 생성
  - 실제 생성되는 객체 : ScheduledThreadPoolExecutor

- ExecutorService newSingleThreadExecutor()
  - 하나의 쓰레드만 사용하는 ExecutorService 생성

- ScheduledExecturoService newSingleThreadScheduledExecutor()
  - 하나의 쓰레드만 사용하는 ScheduledExecutorService 생성

- ExecutorService newCachedThreadPool()
  - 필요할 때마다 쓰레드를 생성하는 쓰레드 풀을 생성
  - 이미 생성된 쓰레드의 경우 재사용
  - 실제 생성되는 객체 : ThreadPoolExecutor

### ExecutorService 인터페이스
- Executor의 라이프 사이클을 관리할 수 있는 기능을 정의
- Runnable, Callable을 작업으로 사용할 수 있는 메소드 제공

### ScheduledExecutorService
- 지정한 스케쥴에 따라 작업을 수행할 수 있음

### Callable 사용가능
- return이 불가능한 Runnable의 단점을 보완하기 위해 나온 인터페이스
- Execution에서 사용 가능

# Ref
- [Java의 concurrent 패키지 알아보기 (1) Lock을 사용한 동기화](https://zion830.tistory.com/57)
- [Java의 concurrent 패키지 알아보기 (2) Atomic Type 사용하기](https://zion830.tistory.com/58)
- [[Java] Concurrent 패키지 정리](https://ddd4117.github.io/2021/05/java-concurrent-%ED%8C%A8%ED%82%A4%EC%A7%80-%EC%A0%95%EB%A6%AC/)
- [Java Concurrency: Executor와 Callable/Future](https://javacan.tistory.com/entry/134)
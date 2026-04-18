# Chapter 3 Summary Note

## 1. 중심 그림 = 프로세스를 실행 단위로 보고, 생성부터 통신까지 연결

### 1.1 장 흐름 = 이 장 전체를 꿰는 축

- `프로세스 정체성` = program과 process의 차이 / 메모리 배치 / 상태 / PCB
- `실행 배치` = ready-wait 흐름 / scheduler / context switch
- `생명주기 제어` = parent-child 관계 / `fork()` / `exec()` / `wait()` / `exit()`
- `협력과 통신` = shared memory / message passing / client-server communication

### 1.2 이 장을 읽는 기준 = 무엇을 구분해야 하는가

- `program vs process` = 저장된 코드 vs 실행 중인 실체
- `state vs transition` = 현재 상태 이름 vs 상태를 바꾸는 사건
- `queue vs scheduler` = 대기 집합 vs 그 집합에서 다음 실행 대상을 고르는 주체
- `shared memory vs message passing` = 주소 공간 공유 기반 통신 vs 메시지 교환 기반 통신
- `blocking vs non-blocking` = 상대나 데이터가 준비될 때까지 멈춤 vs 즉시 복귀

## 2. 프로세스 정체성 = 실행 중인 프로그램은 무엇으로 보이는가

### 2.1 기본 정의 = process는 active entity

- `Process` = program in execution; 현재 실행 상태는 `program counter`와 processor registers 값으로 표현
- `Program` = 디스크에 저장된 passive entity
- program이 process가 되는 계기 = executable file이 메모리에 적재되어 실행 시작
- 같은 프로그램을 여러 번 실행해도 각 실행은 서로 다른 process

### 2.2 메모리 구조 = process는 어떤 메모리 영역으로 나뉘는가

#### 2.2.1 일반 구조 = 실행 이미지의 기본 구획

- `Text section` = executable code
- `Data section` = global variables
- `Heap section` = run time 동안 동적 할당되는 메모리
- `Stack section` = 함수 호출 시 임시 데이터; parameters / return addresses / local variables

#### 2.2.2 C 프로그램 관점 = 더 세분된 메모리 배치

- global data는 `initialized data`와 `uninitialized data`로 나뉠 수 있음
- `main()`으로 전달되는 `argc` / `argv`를 위한 별도 영역이 보일 수 있음
- `size` 명령은 text / data / bss 등의 크기를 보여 줌
- 핵심 = 일반 process 메모리 개념이 실제 실행 파일에서는 더 세분화되어 나타남

### 2.3 상태 전이 = process는 실행 중 어떤 상태를 거치는가

- `New` = 생성 중
- `Ready` = CPU 할당만 기다림
- `Running` = 명령 실행 중
- `Waiting` = I/O나 특정 이벤트를 기다림
- `Terminated` = 실행 종료
- 대표 전이 사건
  - `admitted` = new -> ready
  - `scheduler dispatch` = ready -> running
  - `interrupt` = running -> ready
  - `I/O or event wait` = running -> waiting
  - `I/O or event completion` = waiting -> ready
  - `exit` = running -> terminated

### 2.4 커널 표현 = OS는 process를 무엇으로 기록하는가

#### 2.4.1 `PCB` = process 관리용 핵심 기록

- 다른 이름 = `task control block`
- `Process state` = 현재 상태
- `Program counter` = 다음에 실행할 명령 주소
- `CPU registers` = accumulator / index register / stack pointer / general-purpose registers 등
- `CPU scheduling information` = priority / queue pointers / scheduling parameters
- `Memory-management information` = base-limit / page table / segment table
- `Accounting information` = CPU 사용량 / 시간 / 계정 정보
- `I/O status information` = 할당 장치 / open files 목록

#### 2.4.2 Linux 표현 = `task_struct`

- Linux는 PCB를 `<include/linux/sched.h>`의 `task_struct`로 표현
- 예시 필드
  - `state` = process state
  - `se` = scheduling information
  - `parent` / `children` = 부모-자식 관계
  - `files` = open files
  - `mm` = address space

## 3. 실행 배치 = process는 어떻게 CPU를 받는가

### 3.1 스케줄링 목표 = 왜 process를 번갈아 배치하는가

- `Multiprogramming` 목표 = 어떤 순간에도 CPU가 놀지 않도록 유지해 utilization 극대화
- `Time sharing` 목표 = CPU를 매우 자주 전환해 사용자가 각 프로그램과 상호작용 가능하게 만들기
- 핵심 = process scheduling은 `CPU를 비우지 않는 것`과 `응답성을 유지하는 것`을 함께 노림

### 3.2 큐 구조 = process는 어떤 대기열 사이를 이동하는가

- `Job queue` = 시스템의 모든 process 집합
- `Ready queue` = main memory에 있으면서 CPU를 기다리는 process 집합
- `Device queue` = 특정 I/O device를 기다리는 process 집합
- 핵심 = process는 실행 중 queue들 사이를 계속 이동
- 구현 관점 = ready queue와 wait queue는 흔히 PCB를 연결한 구조로 표현됨

### 3.3 스케줄러 구조 = 누가 언제 process를 고르는가

#### 3.2.1 장기-단기-중기 구분 = 선택 시점이 다름

- `Long-term scheduler` = process를 메모리로 들여보내 실행 후보로 만듦
- `Short-term scheduler` = ready queue에서 CPU를 줄 process를 고름
- `Medium-term scheduling` = process를 swap out 했다가 다시 swap in; memory overcommit 상황에서 유용
- 차이의 핵심
  - short-term = milliseconds 단위로 매우 자주 실행되므로 빨라야 함
  - long-term = seconds/minutes 단위로 덜 자주 실행됨
- long-term scheduler의 추가 역할 = `degree of multiprogramming` 조절

#### 3.2.2 workload 균형 = I/O-bound와 CPU-bound를 섞어야 함

- `I/O-bound process` = 짧은 CPU burst가 많고 I/O 비중이 큼
- `CPU-bound process` = 긴 CPU burst가 많음
- long-term scheduler의 역할 = 두 유형을 적절히 섞어 시스템 균형 유지
- 한쪽만 많으면 ready queue 또는 I/O queue가 비어 비효율 발생

### 3.4 문맥 교환 = CPU를 넘길 때 무슨 비용이 드는가

- context switch = 현재 process 상태 저장 + 다음 process 상태 복원
- 커널은 old process 문맥을 PCB에 저장하고 new process 문맥을 적재
- context-switch time은 pure overhead
- 비용은 memory speed / register 수 / 하드웨어 지원 명령 존재 여부에 크게 좌우

## 4. 생명주기 제어 = process는 어떻게 만들어지고 끝나는가

### 4.1 생성 관계 = parent와 child는 어떤 관계를 맺는가

- process는 실행 중 새 process를 만들 수 있음
- 생성한 쪽 = `parent process`, 새로 만들어진 쪽 = `child process`
- 각 process는 고유한 `pid`로 식별
- child의 자원은 OS에서 직접 받거나 parent 자원의 부분집합일 수 있음

### 4.2 실행 흐름 = parent는 child와 어떻게 함께 움직이는가

- parent와 child는 동시에 실행될 수 있음
- 또는 parent가 일부/전체 child 종료를 기다릴 수 있음
- Linux에서는 `systemd`(pid 1)가 사용자 process들의 루트 parent 역할
- process tree로 관계를 이해할 수 있음

### 4.3 주소 공간 처리 = child는 무엇을 물려받는가

- 가능성 1 = child가 parent의 address space를 복제
- 가능성 2 = child가 새 프로그램을 적재
- UNIX 기본 흐름 = `fork()`로 child 생성 후, 보통 child 쪽에서 `exec()`로 새 프로그램 적재
- `exec()`는 기존 메모리 이미지를 새 프로그램으로 교체하고 실행 시작
- `fork()` 반환값
  - child에서는 `0`
  - parent에서는 `child pid`
- 흔한 제어 흐름 = parent는 `wait()`로 child 종료를 기다리고, child는 필요 시 `exec()` 후 `exit()`

### 4.4 종료와 후처리 = 끝난 process는 어떻게 정리되는가

#### 4.4.1 정상 종료와 강제 종료 = 종료 원인 구분

- `exit()` = 마지막 문장 실행 후 OS에 자신을 삭제 요청
- 종료 시 parent에게 status value를 돌려줄 수 있음; 보통 `wait()`를 통해 회수
- OS는 종료 process의 자원을 해제
- parent는 필요하면 `abort()` 등으로 child를 종료시킬 수 있음
- 강제 종료가 필요한 경우
  - child가 할당 자원을 초과 사용
  - child 작업이 더 이상 필요 없음
  - parent 종료 후 child 지속을 허용하지 않는 정책

#### 4.4.2 종료 이후 상태 = zombie와 orphan

- `Zombie process` = 종료됐지만 parent가 아직 `wait()`하지 않아 상태 정보가 남아 있는 process
- `Orphan process` = parent가 먼저 종료되어 남겨진 child
- parent 종료 시 자식도 함께 종료시키는 정책은 `cascading termination`
- 핵심 = 종료 자체와 종료 정보 회수는 별개 단계

## 5. 협력과 통신 = process가 서로 영향을 주고받는 방식

### 5.1 협력 필요성 = 왜 IPC가 필요한가

- process는 `independent`일 수도 있고 `cooperating`일 수도 있음
- cooperating process는 다른 process에 영향을 주거나 영향을 받음
- 이유
  - information sharing
  - computation speedup
  - modularity
- cooperating process에는 `IPC`가 필요

### 5.2 shared memory = 같은 주소 공간 일부를 함께 쓰는 모델

#### 5.2.1 기본 성격 = 빠르지만 공유 비용이 있음

- cooperating processes가 공유 메모리 구역을 설정해 함께 접근
- kernel 개입이 적어 message passing보다 빠를 수 있음
- 대신 shared data가 여러 cache 사이를 이동하며 `cache coherency` 문제가 생길 수 있음
- 핵심 = 빠른 대신 동기화와 일관성 책임이 더 커짐

#### 5.2.2 producer-consumer = 대표 예시

- `Producer` = 데이터를 생산
- `Consumer` = 데이터를 소비
- shared memory 위에 buffer를 두고 협력
- buffer 형태
  - `unbounded-buffer` = 실질적 크기 제한이 없음
  - `bounded-buffer` = 고정 크기 buffer 사용

#### 5.2.3 bounded buffer 핵심 변수 = `in` / `out`

- `in` = 다음 빈 칸 위치
- `out` = 다음 읽을 찬 칸 위치
- 원형 buffer에서는 보통 `BUFFER_SIZE - 1`개까지만 안전하게 저장
- producer는 가득 찼으면 대기, consumer는 비었으면 대기

### 5.3 message passing = 주소 공간을 공유하지 않고 메시지를 주고받는 모델

#### 5.3.1 기본 연산 = `send()` / `receive()`

- 목적 = 같은 address space를 공유하지 않고도 통신과 동기화 수행
- process는 communication link를 맺고 메시지를 교환
- link 구현 축
  - physical implementation = shared memory / hardware bus 등
  - logical implementation = direct-indirect / synchronous-asynchronous / buffering policy
- link 설계에서 따질 것
  - direct vs indirect
  - synchronous vs asynchronous
  - automatic vs explicit buffering
  - processes per link / links per pair / capacity / message size / unidirectional-bidirectional

#### 5.3.2 direct communication = 상대 process를 직접 이름으로 지정

- `send(P, message)` = process P로 전송
- `receive(Q, message)` = process Q로부터 수신
- 성질
  - link는 자동으로 성립
  - 정확히 두 process에 연결
  - process 쌍마다 정확히 하나의 link
- 주소 지정
  - `symmetric` = sender와 receiver가 서로를 모두 지정
  - `asymmetric` = sender만 receiver를 지정, receiver는 발신자를 특정하지 않아도 됨

#### 5.3.3 indirect communication = mailbox/port를 통해 연결

- 메시지는 `mailbox` 또는 `port`로 보내고 받음
- 두 process는 shared mailbox가 있을 때만 통신 가능
- link는 둘 이상 process와 연결될 수 있음
- mailbox 공유 문제
  - 누가 메시지를 받을지 충돌 가능
  - 해결 = 2-process 제한 / 한 번에 하나만 receive / OS가 임의 선택
- mailbox 소유
  - process-owned mailbox
  - OS-owned mailbox
- mailbox 연산 = create / send / receive / delete

### 5.4 동기화와 버퍼링 = 메시지가 언제 오가고 어디 머무는가

#### 5.4.1 blocking vs non-blocking = 통신 타이밍 정책

- `Blocking send` = 수신될 때까지 sender가 멈춤
- `Blocking receive` = 메시지가 올 때까지 receiver가 멈춤
- `Non-blocking send` = 보내고 즉시 계속 실행
- `Non-blocking receive` = 유효 메시지 또는 null을 즉시 반환
- `Rendezvous` = send와 receive가 모두 blocking인 경우
- producer-consumer 관점 = blocking `send()`와 `receive()`를 쓰면 동기화 문제가 크게 단순화됨

#### 5.4.2 buffering capacity = 임시 큐 크기 정책

- `Zero capacity` = 버퍼 없음; sender는 receiver가 받을 때까지 block
- `Bounded capacity` = 유한 길이 `n`; 꽉 차면 sender가 block
- `Unbounded capacity` = 무한 길이 가정; sender는 block되지 않음
- 핵심 = buffering 정책이 통신 지연과 동기화 성격을 결정

## 6. 실제 통신 예시 = IPC와 client-server는 시스템에서 어떻게 나타나는가

### 6.1 Windows ALPC = Windows의 메시지 전달 예시

- Windows의 message passing facility = `ALPC`
- process 간 연결은 `port object`로 구성
- 포트 종류 = connection port / communication port
- 메시지 전달 방식
  - 작은 메시지 = port queue에 복사
  - 더 큰 메시지 = shared-memory 성격의 section object 사용
  - 매우 큰 데이터 = server가 client address space에 직접 read/write 가능
- 연결 흐름 = client가 server connection port에 요청하면, server가 channel을 만들고 private communication port 쌍을 돌려줌

### 6.2 socket = client-server 통신의 endpoint

- `Socket` = communication endpoint
- 구성 = `IP address + port number`
- 구조 = client-server architecture
  - server는 특정 port를 listen
  - client 요청이 오면 connection을 accept
- 하나의 연결은 양쪽 socket 쌍으로 표현 가능
  - 예: `(client_ip:client_port)` <-> `(server_ip:server_port)`

## 7. 장 압축 = 시험 직전용 정리

### 7.1 한 줄 요약 = 이 장의 본질

- Chapter 3는 `프로그램이 실행 실체인 process가 되고`, `그 process가 queue와 scheduler를 거쳐 CPU를 받으며`, `생성-종료-통신까지 OS 안에서 어떻게 관리되는가`를 설명하는 장

### 7.2 가장 중요한 대비 = 헷갈리기 쉬운 경계

- `Program` = 저장된 코드 / `Process` = 실행 중인 실체
- `Ready` = CPU만 기다림 / `Waiting` = 이벤트나 I/O를 기다림
- `PCB` = process 상태 기록 / `Context switch` = 그 기록을 저장·복원하는 동작
- `fork()` = process 생성 / `exec()` = 새 프로그램으로 메모리 이미지 교체
- `Zombie` = 종료 후 회수 대기 / `Orphan` = 부모 없이 남은 자식
- `Shared memory` = 빠르지만 동기화 부담 큼 / `Message passing` = 구현은 쉽지만 kernel 개입 비용이 큼

### 7.3 머릿속 최종 흐름 = 위에서 아래로 한 번에 연결

- executable file이 memory에 올라오면 `process`
- process는 `text/data/heap/stack`과 `PCB`로 관리됨
- process는 `ready/wait` queue를 오가며 scheduler 선택을 받음
- CPU 전환 때는 `context switch` 비용이 듦
- process는 `fork()`로 늘어나고 `exec()`로 역할이 바뀌며 `exit()/wait()`로 정리됨
- cooperating process는 `shared memory` 또는 `message passing`으로 통신함
- 실제 시스템에서는 `ALPC`, `socket` 같은 형태로 이 모델이 구현됨

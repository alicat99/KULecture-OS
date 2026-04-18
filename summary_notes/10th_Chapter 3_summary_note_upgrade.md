# Chapter 3 Summary Note Upgrade

## 1. Process가 무엇인가 = 실행 중인 program은 어떤 상태, 메모리, 제어 정보로 OS에 표현되는가

### 1.1 Program과 Process의 경계 = 디스크의 수동적 파일이 메모리에 적재되면 실행 중인 능동적 단위가 된다

- `Program` = 디스크에 저장된 executable file인 수동적 객체
- `Process` = 실행 중인 program인 능동적 객체
- executable file이 메모리에 load되면 process가 됨
- 현재 실행 상태는 `program counter` 값과 CPU register 내용으로 표현됨
- 같은 program이라도 실행 인스턴스가 다르면 서로 다른 process
- text는 같을 수 있어도 data / heap / stack은 process마다 달라짐
- 실행 중인 process가 또 다른 process들을 만들 수도 있음

### 1.2 Process의 메모리 구조 = 실행 중 process는 code, data, dynamic memory, temporary call data를 나누어 가진다

#### 1.2.1 실행 파일이 메모리에 올라오며 갖는 기본 구획 = text, data, heap, stack

- `text section` = executable code
- `data section` = global variables
- `heap section` = run time 동안 동적으로 할당되는 memory
- `stack section` = 함수 호출 시의 임시 저장 공간
- stack에는 function parameter, return address, local variable 등이 놓임

#### 1.2.2 C 프로그램에서는 데이터 구획이 더 세분된다 = initialized / uninitialized data와 `argc` / `argv`가 따로 드러난다

- 일반적 process memory layout과 유사하지만 몇 가지 차이가 추가됨
- 전역 데이터 구획은 둘로 나뉨
  - 초기화된 데이터
  - 초기화되지 않은 데이터 = `bss`
- `main()`에 전달되는 `argc`, `argv`를 위한 별도 영역이 보임
- 짧은 확인 메모: GNU `size` 명령으로 `text`, `data`, `bss` 크기와 그 합을 볼 수 있음

### 1.3 Process의 실행 상태 = process는 생성부터 종료까지 상태를 바꾸며 이동한다

- `New` = 생성 중
- `Ready` = CPU 할당 대기
- `Running` = 명령 실행 중
- `Waiting` = event 또는 I/O 완료 대기
- `Terminated` = 실행 종료
- 대표 전이:
  - `admitted` = new -> ready
  - `scheduler dispatch` = ready -> running
  - `interrupt` = running -> ready
  - `I/O or event wait` = running -> waiting
  - `I/O or event completion` = waiting -> ready
  - `exit` = running -> terminated

### 1.4 Process의 운영체제 표현 = OS는 PCB로 process의 실행 문맥과 관리 정보를 붙잡는다

- `PCB`(`process control block`) = process마다 유지되는 핵심 제어 정보
- `task control block`이라고도 부름
- OS는 이 구조를 통해 process의 상태, 실행 위치, 자원 관련 정보를 표현하고 관리함

#### 1.4.1 PCB가 저장하는 실행 문맥 = 지금 어디를 어떤 CPU 상태로 실행 중인가

- `process state`
- `program counter` = 다음에 실행할 instruction 주소
- `CPU registers` = accumulator, index register, stack pointer, general-purpose register 등

#### 1.4.2 PCB가 저장하는 관리 정보 = scheduling, memory, accounting, I/O 상태까지 함께 관리한다

- `CPU scheduling information`
  - priority
  - scheduling queue pointer
  - 기타 scheduling parameter
- `memory-management information`
  - base / limit register 값
  - page table 또는 segment table
- `accounting information`
  - 사용한 CPU / real time
  - time limit
  - account number
  - job / process number
- `I/O status information`
  - 할당된 I/O device 목록
  - open file 목록

#### 1.4.3 Linux에서의 구현 예시 = PCB는 `task_struct` 구조체로 표현된다

- Linux에서 PCB는 `<include/linux/sched.h>`의 `task_struct`로 표현됨
- 예시 field:
  - `state` = process state
  - `se` = scheduling information
  - `parent` = parent process
  - `children` = child process list
  - `files` = open file list
  - `mm` = address space

## 2. Process를 OS가 어떻게 관리하는가 = 대기열 조직, CPU 전환, 생성, 종료를 통해 process의 생애와 실행을 통제한다

### 2.1 실행 대기와 자원 대기를 어떻게 조직하는가 = process는 queue 사이를 이동하며 CPU와 장치를 기다린다

#### 2.1.1 대기 상태를 담는 queue 구조 = job queue, ready queue, device queue 사이에서 process가 이동한다

- `job queue` = 시스템 안의 모든 process 집합
- `ready queue` = 주기억장치에 있으면서 CPU 할당을 기다리는 process 집합
- `device queue` = 특정 I/O device를 기다리는 process 집합
- process는 실행 중 상태 변화에 따라 여러 queue 사이를 이동함
- queueing diagram:
  - 사각형 = queue
  - 원 = resource

#### 2.1.2 queue 사이 이동을 조절하는 scheduler = 장기·단기·중기 scheduler가 메모리와 CPU 점유를 조절한다

- `long-term scheduler`
  - process pool에서 process를 골라 memory에 적재
  - 실행 빈도는 낮음
  - 다중 프로그래밍 정도를 조절
  - `I/O-bound`와 `CPU-bound` process 비율을 적절히 섞어 system 균형을 맞춤
- `short-term scheduler`
  - ready queue에서 다음 실행 process를 선택해 CPU를 할당
  - 매우 자주 실행되므로 빨라야 함
- `medium-term scheduler`
  - memory 압박 시 process를 memory 밖으로 내보냈다가 다시 들이는 중간 형태
  - `swapping`으로 다중 프로그래밍 정도를 줄였다가 복원

### 2.2 CPU를 다른 process로 어떻게 넘기는가 = `context switch`

- CPU를 다른 process로 넘기려면 현재 process 상태를 저장하고 다른 process 상태를 복원해야 함
- context switch 시 kernel은 이전 process의 문맥을 PCB에 저장하고, 다음 process의 문맥을 PCB에서 불러옴
- 이 시간 동안 system은 유용한 일을 하지 못하므로 순수 overhead
- 소요 시간은 hardware 지원에 크게 좌우됨
  - memory 속도
  - 복사할 register 수
  - register load/store를 돕는 특수 instruction 존재 여부

### 2.3 새 process를 어떻게 시작시키는가 = process creation에서는 부모-자식 관계, 자원 분배, 시작 방식이 정해진다

#### 2.3.1 부모-자식 실행 관계 = 부모는 자식과 함께 실행하거나 자식 종료를 기다릴 수 있다

- 실행 중 process는 여러 새 process를 만들 수 있음
- 만드는 process = `parent process`
- 새로 만들어진 process = `child process`
- OS는 각 process를 고유한 `pid`로 식별
- parent는 child와 동시에 계속 실행할 수 있음
- 또는 일부/전체 child가 끝날 때까지 기다릴 수 있음

#### 2.3.2 생성 시 자원 관계 = child는 자원을 OS에서 직접 받거나 parent 자원의 일부를 물려받는다

- child는 자원을 OS에서 직접 얻을 수 있음
- 또는 parent 자원의 일부만 사용하도록 제한될 수 있음
- Linux에서는 `systemd`(`pid` 1)가 모든 사용자 process의 루트 parent로 제시됨

#### 2.3.3 자식의 시작 방식 = parent 복제로 시작할 수도 있고, 새 program을 적재할 수도 있다

- 새 process의 주소 공간은 두 방식으로 시작할 수 있음
  - child가 parent의 복제본으로 시작
  - child에 새 program을 적재
- UNIX 예:
  - `fork()` = 새 process 생성
  - 생성 뒤 둘 중 하나는 `exec()`로 자신의 memory 공간을 새 program으로 교체할 수 있음
  - `exec()`는 binary file을 memory에 적재하고 실행을 시작함
  - parent는 `wait()`로 child 종료를 기다릴 수 있음

### 2.4 process를 어떻게 끝내고 정리하는가 = 종료 요청, 자원 회수, parent의 수거 여부로 마무리 상태가 갈린다

#### 2.4.1 종료를 누가 시작하는가 = 자기 종료와 parent에 의한 강제 종료가 있다

- process는 마지막 문장을 마친 뒤 `exit()`로 OS에 삭제를 요청하며 종료
- 종료 시 waiting parent에게 상태 값을 돌려줄 수 있음
- OS는 process의 모든 자원을 회수함
- parent는 `abort()`로 child 종료를 유발할 수 있음
- 강제 종료 이유:
  - child가 할당 자원 사용 한도를 넘김
  - child에게 맡긴 작업이 더 이상 필요 없음
  - parent가 종료되며 child 지속을 허용하지 않는 경우
- 이때 모든 child를 함께 끝내는 `cascading termination`이 일어날 수 있음

#### 2.4.2 종료 뒤 parent가 회수했는가 = `wait()` 호출 여부에 따라 zombie와 orphan가 갈린다

- parent는 `wait()`로 child 종료를 기다리고 `pid`와 상태를 회수함
- 종료했지만 parent가 아직 `wait()`를 호출하지 않은 child = `zombie process`
- parent가 `wait()`를 하지 않은 채 먼저 종료되어 child가 남은 경우 = `orphan process`

Review note:
- `2.3.2 생성 시 자원 관계`와 `2.3.3 자식의 시작 방식`은 모두 process creation의 하위 요소로 타당하지만, 실제 source에서는 `fork` / `exec` 설명 비중이 더 커서 최종 다듬기 때 `2.3.3` 쪽이 더 조밀해질 가능성이 있다.

## 3. Process들은 왜 협력하는가 = process는 서로 완전히 분리될 수도 있고, 데이터를 주고받으며 함께 일할 수도 있다

### 3.1 독립 process와 협력 process의 경계 = 다른 process에 영향을 주지 않으면 독립, 주고받거나 공유하면 협력이다

- system 안의 process는 `independent`이거나 `cooperating`일 수 있음
- `independent process`
  - 다른 process에 영향을 주지 않음
  - 다른 process의 영향도 받지 않음
- `cooperating process`
  - 다른 process에 영향을 줄 수 있음
  - 다른 process의 영향을 받을 수 있음
  - 데이터 공유를 포함할 수 있음

### 3.2 협력해야 하는 이유 = 정보 공유, 계산 가속, 모듈화가 협력 필요를 만든다

- `information sharing`
  - 여러 process가 같은 정보에 접근하거나 교환해야 함
- `computation speedup`
  - 작업을 나누어 더 빠르게 처리하려 함
- `modularity`
  - system 기능을 여러 process로 분리해 구성하려 함
- cooperating process는 이런 목적 때문에 상호작용이 필요함

Review note:
- Section 3는 source상 분량이 짧아 의도적으로 얕게 유지했다. 여기서 `공유 memory`나 `message 전달`을 넣기 시작하면 Section 4의 `이유`와 `모델` 경계가 무너진다.

## 4. Process들은 어떻게 통신하는가 = cooperating process는 공유 주소 공간 또는 메시지 교환으로 데이터를 주고받는다

### 4.1 주소 공간을 공유해 통신하는 모델 = `shared memory`

- cooperating process들이 공유할 memory 영역을 먼저 설정함
- 같은 주소 공간 일부를 함께 보며 데이터를 직접 읽고 씀
- 장점:
  - kernel 개입이 적어 `message passing`보다 빠를 수 있음
- 주의:
  - shared data가 여러 cache 사이를 이동하며 cache coherency 문제가 생길 수 있음

#### 4.1.1 공유 메모리로 협력 관계를 어떻게 세우는가 = producer-consumer 관계를 공유 buffer 위에 올린다

- `producer-consumer problem` = 협력 process의 대표 예
- producer는 정보를 만들고 consumer는 이를 사용함
- 한 해법은 shared memory 위에 buffer를 두는 것
- buffer 크기 관점:
  - `unbounded buffer` = 크기에 실질적 제한이 없음
  - `bounded buffer` = 고정 크기 buffer를 가정

#### 4.1.2 bounded buffer를 어떻게 굴리는가 = `in`과 `out`으로 빈 자리와 찬 자리를 추적한다

- 공유 데이터:
  - `buffer[BUFFER_SIZE]`
  - `in` = 다음 빈 위치
  - `out` = 첫 번째 찬 위치
- producer:
  - buffer가 가득 차면 대기
  - `buffer[in]`에 item 저장 후 `in` 갱신
- consumer:
  - buffer가 비면 대기
  - `buffer[out]`에서 item을 꺼낸 뒤 `out` 갱신
- 이 방식에서는 동시에 담을 수 있는 항목 수가 최대 `BUFFER_SIZE - 1`

### 4.2 메시지를 주고받아 통신하는 모델 = `message passing`

- 같은 주소 공간을 공유하지 않고도 통신과 동기화를 가능하게 함
- 기본 연산:
  - `send(message)`
  - `receive(message)`
- 통신하려면
  - link를 맺고
  - `send/receive`로 message를 교환해야 함
- 구현 관점:
  - `shared memory`보다 구현은 쉬움
  - system call과 kernel 개입이 필요해 더 느릴 수 있음

#### 4.2.1 통신 link를 어떻게 맺는가 = 직접 연결할지, mailbox/port를 거칠지 정한다

- `direct communication`
  - sender/receiver가 서로를 직접 이름으로 지정
  - link는 자동으로 만들어짐
  - 정확히 두 process와 연결됨
  - process 쌍마다 link는 하나
  - addressing:
    - 대칭 주소 지정 = 양쪽이 서로를 이름으로 지정
    - 비대칭 주소 지정 = sender만 recipient를 지정하고 receiver는 임의 sender에게서 받을 수 있음
- `indirect communication`
  - message를 mailbox 또는 port로 보냄
  - 두 process는 shared mailbox가 있을 때만 통신 가능
  - 하나의 link에 둘보다 많은 process가 연관될 수 있음
  - mailbox는 process 소유일 수도 있고 OS 소유일 수도 있음
  - 기본 연산:
    - mailbox 생성
    - mailbox를 통한 send / receive
    - mailbox 삭제
- 예시 메모:
  - Windows의 `ALPC`는 port object로 process 사이 연결을 만들고 유지하는 message-passing 예
  - client-server에서는 socket이 통신 endpoint로 쓰이며, server는 port를 listen하고 client 요청을 받아 연결을 완성함

#### 4.2.2 송수신을 언제 멈출 것인가 = blocking과 non-blocking 조합이 동기화 강도를 정한다

- `blocking` = `synchronous`
  - blocking send = receiver가 받을 때까지 sender 대기
  - blocking receive = message가 올 때까지 receiver 대기
- `non-blocking` = `asynchronous`
  - non-blocking send = 보내고 바로 계속 실행
  - non-blocking receive = 유효 message 또는 null을 즉시 반환
- 둘 다 blocking이면 `rendezvous`
- producer-consumer도 blocking send/receive를 쓰면 표현이 단순해짐

#### 4.2.3 메시지를 얼마나 쌓아 둘 것인가 = queue 용량이 sender의 대기 여부를 바꾼다

- 통신 중인 process가 주고받는 message는 임시 queue에 놓임
- 구현 방식:
  - `zero capacity`
    - buffering 없음
    - sender는 receiver가 받을 때까지 반드시 대기
  - `bounded capacity`
    - 길이 `n`의 유한 queue
    - queue가 가득 차면 sender 대기
  - `unbounded capacity`
    - 길이에 제한이 없음
    - sender는 대기하지 않음

Review note:
- `ALPC`와 `socket`은 source에 있으나, 이 TOC에서는 `message passing`의 현실 예시로 짧게 두는 편이 구조적으로 낫다. 동급 heading으로 올리면 `모델`과 `사례`가 같은 깊이에서 섞인다.

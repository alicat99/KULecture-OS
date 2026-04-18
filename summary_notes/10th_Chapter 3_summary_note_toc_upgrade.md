# Chapter 3 Summary Note TOC Upgrade

## 1. Process가 무엇인가 = 실행 중인 프로그램을 메모리 구조, 상태, PCB로 표현하는 단위

### 1.1 Program과 Process의 경계 = 디스크의 수동적 코드가 메모리에 올라와 실행 단위가 된다

### 1.2 Process의 메모리 구조 = text, data, heap, stack으로 실행 중 프로그램을 담는다

#### 1.2.1 실행 파일이 메모리에 올라오며 갖는 기본 구획 = text, data, heap, stack

#### 1.2.2 C 프로그램에서는 데이터 구획이 더 세분된다 = initialized data, uninitialized data(`bss`), `argc` / `argv`

### 1.3 Process의 실행 상태 = new, ready, running, waiting, terminated로 현재 위치를 나타낸다

### 1.4 Process의 운영체제 표현 = PCB가 실행 문맥과 관리 정보를 기록한다

#### 1.4.1 PCB가 저장하는 실행 문맥 = process state, program counter, registers

#### 1.4.2 PCB가 저장하는 관리 정보 = scheduling, memory management, accounting, I/O status

#### 1.4.3 Linux에서의 구현 예시 = `task_struct`

## 2. Process를 OS가 어떻게 관리하는가 = scheduling, queue, context switch, 생성과 종료로 생애주기를 조직한다

### 2.1 실행 대기와 자원 대기를 어떻게 조직하는가 = scheduling queue, queueing diagram, long/short/medium-term scheduler

#### 2.1.1 대기 상태를 담는 queue 구조 = job queue, ready queue, device queue 사이에서 process가 이동한다

#### 2.1.2 queue 사이 이동을 조절하는 scheduler = long-term, short-term, medium-term scheduler

### 2.2 CPU를 다른 process로 어떻게 넘기는가 = `context switch`

### 2.3 새 process를 어떻게 시작시키는가 = parent-child 관계, `fork` / `exec` / `wait`

#### 2.3.1 부모-자식 실행 관계 = 부모는 자식과 함께 계속 실행하거나, 자식 종료를 기다릴 수 있다

#### 2.3.2 생성 시 자원 관계 = 자식은 부모 자원의 일부를 공유하거나 제한된 자원만 물려받을 수 있다

#### 2.3.3 자식의 시작 방식 = 부모의 복제본으로 시작하거나, 새 프로그램으로 대체해 시작할 수 있다

### 2.4 process를 어떻게 끝내고 정리하는가 = `exit`, `abort`, zombie, orphan

#### 2.4.1 종료를 누가 시작하는가 = process 자신의 `exit()`와 parent의 `abort()`

#### 2.4.2 종료 뒤 parent가 회수했는가 = `wait()` 호출 여부에 따라 zombie와 orphan가 갈린다

## 3. Process들은 왜 협력하는가 = 독립 process와 협력 process의 차이, 그리고 IPC가 필요한 이유

### 3.1 독립 process와 협력 process의 경계 = 다른 process에 영향을 주지 않는가, 주고받는가

### 3.2 협력해야 하는 이유 = information sharing, computation speedup, modularity

## 4. Process들은 어떻게 통신하는가 = shared memory와 message passing의 모델, 설계 선택, 현실 예시

### 4.1 주소 공간을 공유해 통신하는 모델 = `shared memory`

#### 4.1.1 공유 메모리로 협력 관계를 어떻게 세우는가 = producer-consumer와 shared region

#### 4.1.2 bounded buffer를 어떻게 굴리는가 = buffer, in/out, producer, consumer

### 4.2 메시지를 주고받아 통신하는 모델 = `message passing`

#### 4.2.1 통신 link를 어떻게 맺는가 = direct communication vs indirect communication(mailbox / port)

#### 4.2.2 송수신을 언제 멈출 것인가 = blocking vs non-blocking, rendezvous

#### 4.2.3 메시지를 얼마나 쌓아 둘 것인가 = zero / bounded / unbounded buffering

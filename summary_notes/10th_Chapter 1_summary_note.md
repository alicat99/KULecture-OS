# 10판 챕터 1 요약 노트

## 1. 운영체제의 정체와 시스템 경계 = OS가 무엇이며, 사용자·응용·하드웨어 사이 어디에 놓이는가

### 1.1 시스템 속 위치 = OS는 사용자·응용 프로그램·하드웨어 사이의 중개자이며, 네 구성요소 중 어디에 놓이는가
- 운영체제 = 컴퓨터 사용자와 컴퓨터 하드웨어 사이에서 중개하는 프로그램
- 운영체제 목표 = 사용자 프로그램 실행을 돕고, 문제 해결을 쉽게 만들며, 컴퓨터를 편리하고 효율적으로 쓰게 하는 것
- 컴퓨터 시스템의 네 구성요소
- `Hardware` = CPU, memory, I/O devices 같은 기본 계산 자원 제공
- `Operating system` = 여러 응용과 사용자 사이에서 하드웨어 사용을 통제·조정
- `Application programs` = 시스템 자원을 실제 문제 해결 방식으로 사용하게 만드는 프로그램
- 예: word processor, compiler, web browser, database system, video game
- `Users` = 사람, 기계, 다른 컴퓨터

### 1.2 핵심 역할 = OS는 자원 할당자이자 제어 프로그램으로서 무엇을 담당하는가

#### 1.2.1 자원 할당자 = 충돌하는 자원 요청 사이에서 효율성과 공정성을 조정하는 역할
- OS는 모든 자원을 관리한다.
- 여러 요청이 충돌할 때 어떤 요청을 먼저 받아들일지 결정한다.
- 판단 기준의 핵심 = 효율적 사용과 공정한 사용

#### 1.2.2 제어 프로그램 = 프로그램 실행을 통제해 오류와 부적절한 사용을 막는 역할
- OS는 프로그램 실행을 통제한다.
- 목적 = 오류 방지, 컴퓨터의 부적절한 사용 방지

### 1.3 포함 범위와 경계 = kernel / system programs / application programs는 어떻게 구분되며, OS 정의가 왜 고정되지 않는가
- 운영체제에는 universally accepted definition이 없다.
- 넓게 보면 벤더가 운영체제라고 함께 제공하는 모든 것을 포함할 수 있지만, 실제 범위는 크게 달라진다.
- 컴퓨터에서 항상 실행 중인 핵심 프로그램은 보통 `kernel`이라 부른다.
- `system programs` = 운영체제와 관련되지만 kernel 자체는 아닌 프로그램
- `application programs` = 시스템 운영 자체와 직접 관련되지 않는 일반 프로그램
- 핵심 경계 = OS를 어디까지 보느냐는 고정되지 않지만, 최소한 `kernel`은 중심에 놓인다.

## 2. 컴퓨터 시스템의 하드웨어 기반과 동작 흐름 = 부팅, 인터럽트, I/O, 저장계층을 따라 시스템이 실제로 어떻게 움직이는가

### 2.1 하드웨어 연결과 확장 구조 = CPU·메모리·장치 제어기가 어떻게 연결되고, single/multiprocessor·NUMA·cluster로 어떻게 확장되는가

#### 2.1.1 기본 연결 구조 = CPU·장치 제어기·공유 메모리가 공통 버스로 연결되는 형태
- computer-system operation의 기본 형태 = 하나 이상의 CPU와 여러 device controller가 공통 버스를 통해 shared memory에 접근
- CPU와 장치는 메모리 cycle을 두고 경쟁하면서 concurrent하게 실행될 수 있다.

#### 2.1.2 단일 시스템 내부 확장 = single-processor에서 multiprocessor와 `NUMA`로 넓어지는 형태
- `Single-Processor System` = 하나의 주 CPU가 일반 목적 명령 집합을 실행
- `Multiprocessor System` = tightly coupled parallel system
- 장점 = increased throughput, economy of scale, increased reliability
- `Asymmetric multiprocessing` = master processor가 slave processor를 통제
- `Symmetric multiprocessing (SMP)` = 모든 processor가 peer 관계
- CPU 수가 많아지면 system bus contention이 bottleneck이 될 수 있다.
- `NUMA` = 각 CPU가 local memory를 가지되 전체는 하나의 physical address space를 공유
- `NUMA` 장점 = local memory 접근은 빠르고 interconnect contention이 적다.
- `NUMA` 한계 = remote memory 접근 latency가 증가한다.

#### 2.1.3 다중 시스템 결합 확장 = 여러 시스템이 저장장치를 공유하며 cluster를 이루는 형태
- `Clustered Systems` = 여러 시스템이 함께 동작하는 구조
- 보통 `SAN`을 통해 storage를 공유한다.
- 주된 목적 중 하나 = high availability
- `Asymmetric clustering` = 한 machine이 hot-standby
- `Symmetric clustering` = 여러 node가 application을 실행하며 서로를 감시
- 일부 cluster는 `HPC`용이며, application도 parallelization을 전제로 작성되어야 한다.
- `DLM`은 충돌하는 연산을 피하기 위한 distributed lock manager이다.

### 2.2 시스템 시작과 제어 전환 = bootstrap으로 커널이 올라오고, interrupt/trap으로 제어가 어떻게 이동하는가

#### 2.2.1 시작 시동 = bootstrap program이 firmware에서 커널을 적재하고 실행을 시작하는 과정
- power-up 또는 reboot 시 `bootstrap program`이 먼저 적재된다.
- bootstrap은 보통 `ROM` 또는 `EEPROM`, 즉 firmware에 저장된다.
- 역할 = 시스템 초기화, 운영체제 kernel 적재, 실행 시작

#### 2.2.2 인터럽트 기반 제어 전환 = interrupt / trap / exception이 CPU 제어를 서비스 루틴으로 넘기고 복귀시키는 원리
- CPU는 interrupt를 받으면 현재 작업을 멈추고 fixed location의 service routine으로 제어를 넘긴다.
- interrupt architecture는 중단된 instruction의 주소를 저장해야 한다.
- service가 끝나면 saved return address를 program counter에 복원하고 원래 계산으로 돌아간다.
- `trap` 또는 `exception` = 오류나 사용자 요청에 의해 발생하는 software-generated interrupt
- 현대 운영체제는 interrupt driven이다.

### 2.3 I/O 진행 메커니즘 = device controller/driver, interrupt-driven I/O, synchronous/asynchronous I/O가 어떻게 맞물리는가

#### 2.3.1 I/O 수행 주체와 상태 기록 = device controller / device driver / device-status table이 요청과 장치 상태를 어떻게 붙드는가
- 일반 목적 컴퓨터 시스템은 여러 device controller를 가진다.
- 각 controller는 local buffer storage와 special-purpose register 집합을 유지한다.
- 운영체제는 각 controller에 대응하는 `device driver`를 가진다.
- driver의 역할 = 구체 장치를 이해하고, 운영체제 나머지 부분에는 uniform interface를 제공
- `interrupt-driven I/O`에서는 driver가 I/O를 시작하고, 완료는 interrupt를 통해 통보된다.
- `System call`은 사용자 프로그램이 I/O completion을 기다리도록 OS에 요청하는 창구가 된다.
- `Device-status table` = 각 I/O device별 record
- 포함 필드 = type, address, state
- 용도 = OS가 장치 상태를 조회하고, interrupt 발생 시 해당 entry를 갱신하는 것

#### 2.3.2 I/O 완료 대기 방식 = synchronous I/O와 asynchronous I/O가 제어 복귀 시점을 어떻게 다르게 잡는가
- `Synchronous I/O` = I/O가 끝날 때까지 사용자 프로그램으로 제어가 돌아가지 않는다.
- `wait instruction`은 다음 interrupt까지 CPU를 idle 상태로 둘 수 있다.
- wait loop는 memory access contention을 만들 수 있다.
- 단순한 형태에서는 한 번에 하나의 I/O request만 outstanding할 수 있다.
- `Asynchronous I/O` = I/O 시작 후 완료를 기다리지 않고 사용자 프로그램으로 제어가 복귀한다.
- 차이의 핵심 = 제어 복귀 시점과 CPU를 놀리지 않는 방식

### 2.4 저장 계층과 데이터 이동 기반 = main memory·secondary storage·cache를 따라 데이터가 어떤 계층에서 이동하는가
- 저장 용량과 데이터 크기를 읽는 기본 표기 = `bit`, `byte`, `word`
- `byte`는 보통 8 bit, `word`는 해당 architecture의 native data unit
- 저장 용량은 보통 byte 단위와 그 배수로 다룬다.

#### 2.4.1 저장 장치의 계층 = main memory / secondary storage / tertiary storage가 속도·비용·휘발성 기준으로 어떻게 배열되는가
- `Main memory` = CPU가 직접 접근할 수 있는 큰 저장 매체
- `Secondary storage` = main memory를 확장하는 large nonvolatile storage
- hard disk = magnetic recording material이 덮인 platter 기반, track/sector로 논리 분할
- disk controller는 device와 computer 사이의 논리적 상호작용을 결정한다.
- `SSD` = nonvolatile이며 hard disk보다 빠른 경향
- storage hierarchy의 조직 기준 = speed, cost, volatility
- 느리지만 큰 저장장치도 필요하다.
- `Tertiary storage` 예 = optical storage, magnetic tape
- 일부는 `WORM`, 일부는 `RW`

#### 2.4.2 캐싱과 계층 간 이동 = cache가 느린 저장소의 데이터를 더 빠른 계층으로 복사하고, storage hierarchy 사이 이동이 어떻게 일어나는가
- `Caching` = 정보를 더 빠른 저장 계층으로 복사해 두는 원리
- main memory도 secondary storage에 대한 마지막 cache처럼 볼 수 있다.
- 빠른 storage를 먼저 확인하고, 없으면 느린 계층에서 복사해 사용한다.
- cache는 원본 저장소보다 작기 때문에 cache management가 중요하다.
- 핵심 설계 문제 = cache size, replacement policy
- storage hierarchy 사이의 데이터 이동은 explicit할 수도 있고 implicit할 수도 있다.
- multitasking environment에서는 데이터가 hierarchy 어디에 있든 항상 most recent value를 써야 한다.
- multiprocessor environment에서는 모든 CPU가 최신 값을 보도록 hardware cache coherency가 필요하다.
- distributed environment에서는 datum의 replica가 여러 개 존재할 수 있어 더 복잡하다.

## 3. 운영체제의 실행 원리와 관리 책임 = multiprogramming/dual-mode 위에서 OS가 process·memory·storage·protection을 어떻게 관리하는가

### 3.1 여러 작업을 굴리는 실행 기반 = multiprogramming / timesharing / process를 통해 OS가 CPU와 메모리를 번갈아 쓰게 하는 방식
- `Multiprogramming`의 목적 = CPU와 I/O device를 가능한 한 계속 바쁘게 유지하는 것
- 전체 job 중 일부만 memory에 올려 둔다.
- job scheduling으로 하나를 선택해 실행한다.
- 현재 job이 I/O 등으로 기다리게 되면 OS는 다른 job으로 전환한다.
- `Timesharing`은 multiprogramming의 논리적 확장이다.
- CPU가 매우 자주 job을 바꾸므로 사용자는 각 job과 interactive하게 상호작용할 수 있다.
- 목표 response time은 대체로 1초 미만
- 각 사용자는 memory 안에 최소 하나의 program을 가지며, 이것이 `process`
- 동시에 ready 상태인 job이 여럿이면 `CPU scheduling`이 필요하다.
- process가 memory에 다 들어가지 않으면 `swapping`으로 들락날락시킨다.
- `Virtual memory`는 process 전체가 memory에 없더라도 실행을 가능하게 한다.

### 3.2 커널을 보호하는 실행 규칙 = dual-mode / privileged instruction / timer로 사용자 코드와 운영체제를 분리하는 방식
- 현대 운영체제는 interrupt driven이다.
- software error나 OS service request는 exception 또는 trap을 만든다.
- 문제 상황 예 = division by zero, infinite loop, process 간 침범, OS 자체 수정 시도
- OS가 자신과 다른 system component를 보호하려면 `dual-mode operation`이 필요하다.
- 두 모드 = `user mode`, `kernel mode`
- hardware의 mode bit가 현재 실행 중인 코드가 어느 모드인지 구분한다.
- 일부 instruction은 `privileged`이므로 kernel mode에서만 실행 가능하다.
- `System call`은 user mode에서 kernel mode로 전환시키고, 반환 시 다시 user mode로 복귀한다.
- `Timer`는 무한 루프나 자원 독점을 막기 위한 장치
- timer는 일정 시간이 지나면 interrupt를 발생시킨다.
- counter가 0이 되면 제어는 자동으로 OS로 넘어간다.

### 3.3 프로세스와 메모리 관리 = process management와 memory management를 통해 실행 주체와 주기억장치를 운영하는 책임
- `Process` = 실행 중인 프로그램
- program은 passive entity, process는 active entity
- process는 CPU, memory, I/O, file, initialization data 같은 자원이 필요하다.
- process 종료 시 reusable resource를 회수해야 한다.
- single-threaded process는 하나의 program counter를 가진다.
- multi-threaded process는 thread마다 program counter를 가진다.
- 시스템에는 user process와 OS process가 함께 존재하며, 하나 이상의 CPU 위에서 concurrent하게 실행된다.
- concurrency의 기본 방식 = CPU를 process/thread 사이에 multiplexing하는 것
- process management 활동
- creating and deleting user/system processes
- suspending and resuming processes
- process synchronization mechanism 제공
- process communication mechanism 제공
- deadlock handling mechanism 제공
- memory management의 기본 조건 = 실행할 instruction과 필요한 data의 전부 또는 일부가 memory 안에 있어야 한다.
- memory management가 결정하는 것 = 무엇이 memory 안에 있고, 언제 들어가고 나가는가
- 세부 활동 = used region 추적, in/out 이동 결정, memory allocation/deallocation

### 3.4 저장과 입출력 관리 = file-system / mass-storage / caching / I-O subsystem을 통해 데이터 저장과 장치 접근을 운영하는 책임
- OS는 information storage에 대해 uniform하고 logical한 view를 제공한다.
- 물리 저장장치의 성질을 추상화해 논리 저장 단위 `file`로 다룬다.
- 각 저장 매체는 장치가 제어하며, access speed / capacity / transfer rate / access method가 다르다.
- file-system management의 기본 구조 = file과 directory
- access control을 통해 누가 무엇에 접근 가능한지 결정한다.
- file-system management 활동
- file과 directory 생성·삭제
- file과 directory를 조작하는 primitive 제공
- file을 secondary storage에 mapping
- stable storage로 backup
- mass-storage management는 컴퓨터 전체 성능에 큰 영향을 준다.
- 핵심 활동 = free-space management, storage allocation, disk scheduling
- caching은 hardware / OS / software 여러 층에서 수행되는 공통 원리다.
- I/O subsystem의 목적 중 하나 = 장치별 hardware peculiarities를 사용자에게 숨기는 것
- I/O subsystem 구성 요소
- buffering = 전송 중 임시 저장
- caching = 빠른 저장소에 일부 복사해 성능 향상
- spooling = 한 작업의 출력과 다른 작업의 입력을 겹쳐 처리
- general device-driver interface
- device-specific driver

### 3.5 보호와 보안 책임 = protection / security로 사용자·프로세스·자원 사이 접근 경계를 세우는 책임
- `Protection` = OS가 정의한 자원에 대해 process나 user의 접근을 통제하는 mechanism
- `Security` = 내부·외부 공격으로부터 시스템을 방어하는 것
- 공격 범위 예 = denial-of-service, worm, virus, identity theft, theft of service
- 시스템은 보통 먼저 user를 구별해 누가 무엇을 할 수 있는지 결정한다.
- `user ID` 또는 security ID는 사용자 이름과 연관 번호를 가진다.
- user ID는 해당 사용자의 file과 process에 연결되어 access control의 기준이 된다.
- `group ID`는 사용자 집합을 정의하고 공동 제어를 가능하게 한다.
- `privilege escalation` = 더 많은 권한이 필요한 작업을 위해 effective ID를 바꾸는 것

### 3.6 커널 내부 표현 기반 = kernel data structures로 운영체제 상태를 어떤 자료구조로 담는가
- kernel은 표준 프로그래밍에서 익숙한 자료구조와 유사한 구조를 널리 사용한다.
- linked list 계열
- singly linked list
- doubly linked list
- circular linked list
- tree 계열
- tree = hierarchical data 표현
- binary tree = parent당 child 최대 2개
- binary search tree = 탐색 기준을 가진 tree
- balanced binary search tree는 더 좋은 탐색 성능을 제공한다.
- hash function은 hash map을 만들 수 있다.
- `Bitmap` = n개 항목의 상태를 n개의 binary digit로 표현한 문자열
- Linux 예시 include file = `<linux/list.h>`, `<linux/kfifo.h>`, `<linux/rbtree.h>`

## 4. 운영체제가 놓이는 계산 환경 = 전통적 시스템에서 분산·가상화·클라우드·실시간 환경까지 OS가 어디서 어떻게 배치되는가

### 4.1 개인 기기 중심 환경 = traditional computing과 mobile computing에서 OS가 단말·포털·무선 연결을 어떻게 감당하는가
- `Traditional computing` = stand-alone general-purpose machine 중심
- 다만 실제로는 인터넷 등으로 상호 연결되며 경계가 흐려진다.
- portal은 내부 시스템으로의 web access를 제공한다.
- network computer, thin client는 web terminal에 가까운 성격을 가진다.
- mobile computer는 wireless network를 통해 연결된다.
- networking은 이제 ubiquitous하며, 가정 환경도 firewall로 외부 공격을 막는다.
- `Mobile computing` = smartphone, tablet 같은 handheld 중심
- laptop과의 차이는 단순 소형화보다 추가 OS 기능에 있다.
- 예: GPS, gyroscope
- 이런 기능은 augmented reality 같은 새로운 app 유형을 가능하게 한다.
- 연결성 = IEEE 802.11 wireless 또는 cellular data network
- 대표 mobile OS = Apple iOS, Google Android

### 4.2 네트워크로 결합된 협력 환경 = distributed system / client-server / peer-to-peer에서 여러 시스템이 자원을 어떻게 나누는가
- `Distributed system` = 물리적으로 분리되고 이질적일 수 있는 여러 computer system이 network로 연결되어 자원 접근을 제공하는 구조
- distributed system은 networking에 의존한다.
- 네트워크 유형 예 = `LAN`, `WAN`, `MAN`, `PAN`
- `Network operating system` = network file sharing과 process 간 message exchange 같은 기능 제공
- `Client-Server computing` = server가 client request에 응답하는 구조
- `Compute-server` = database 같은 계산·서비스 인터페이스 제공
- `File-server` = file 저장·검색 인터페이스 제공
- `Peer-to-Peer computing` = client와 server를 엄격히 구분하지 않는 모델
- 모든 node는 peer로 간주되며 client/server/both 역할 가능
- P2P node는 중앙 lookup service에 등록하거나 discovery protocol로 서비스를 찾는다.
- 예: Napster, Gnutella, VoIP such as Skype

### 4.3 가상화된 실행 환경 = host / guest / `VMM` 위에서 여러 운영체제가 한 하드웨어를 어떻게 공유하는가
- 서로 다른 CPU type 사이 실행이 필요할 때는 `emulation`을 사용하며, 일반적으로 가장 느리다.
- native code로 compile되지 않은 언어는 `interpretation` 방식으로 실행될 수 있다.
- `Virtualization` = host와 guest OS가 해당 CPU용으로 native compile된 상태에서 여러 OS를 한 hardware 위에 올리는 방식
- `VMM`은 virtualization service를 제공한다.
- 사용 예
- exploration 또는 compatibility를 위한 다중 OS 실행
- 여러 시스템 없이 다중 OS용 app 개발
- 여러 시스템 없이 QA testing 수행
- data center 안에서 compute environment 실행·관리
- 일부 VMM은 스스로 host처럼 native하게 실행되어 별도 general-purpose host OS가 없다.
- 예: VMware ESX, Citrix XenServer

### 4.4 서비스형 자원 제공 환경 = cloud computing에서 계산·저장·플랫폼이 네트워크 서비스로 어떻게 제공되는가
- `Cloud computing` = computing, storage, application까지 network를 통해 service로 제공하는 환경
- virtualization의 논리적 확장으로 볼 수 있다.
- 예시 맥락 = Amazon EC2 같은 대규모 server/VM/storage 기반 사용량 과금
- cloud 유형
- `Public cloud` = 인터넷을 통해 누구나 비용을 지불하고 사용
- `Private cloud` = 조직 내부 용도 중심
- `Hybrid cloud` = public + private 결합
- 서비스 계층
- `SaaS` = application 자체를 인터넷으로 제공
- `PaaS` = application용 software stack 제공
- `IaaS` = server나 storage 같은 infra 제공
- cloud environment는 전통적 OS, VMM, cloud management tool이 함께 구성한다.
- 인터넷 연결 환경이므로 firewall 같은 security가 중요하다.
- `Load balancer`는 여러 application에 traffic을 분산한다.

### 4.5 시간 제약 특화 환경 = real-time embedded systems에서 OS가 고정된 시간 제약 아래 어떻게 동작하는가
- `Real-time embedded systems`는 매우 흔한 컴퓨터 형태다.
- 특성 = special purpose, limited purpose OS, real-time OS 등으로 다양함
- 일부 special computing environment는 OS를 가지지만, 일부는 OS 없이도 특정 작업을 수행한다.
- real-time OS의 핵심 = well-defined fixed time constraint
- 제약 시간 안에 처리가 끝나야 하며, 그 제약을 만족할 때만 correct operation이라 본다.

### 4.6 장 마무리 메모 = `open-source operating systems`와 탐색 도구
- source-code 형태로 공개되는 운영체제는 binary-only closed-source와 대비된다.
- 이는 copy protection / DRM 흐름에 대한 반대 축과도 연결된다.
- 관련 배경 = `FSF`, `GPL`
- 예: GNU/Linux, BSD UNIX, 그리고 Mac OS X 핵심부에 연결되는 BSD 계열
- guest operating system 탐색에는 `VMware Player`, `VirtualBox` 같은 VMM 도구를 사용할 수 있다.

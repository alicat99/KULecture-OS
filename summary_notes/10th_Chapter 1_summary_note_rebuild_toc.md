# Chapter 1 Summary Note Rebuild TOC

## 1. 운영체제의 정체와 시스템 경계 = OS가 무엇이며, 사용자·응용·하드웨어 사이 어디에 놓이는가

### 1.1 시스템 속 위치 = OS는 사용자·응용 프로그램·하드웨어 사이의 중개자이며, 네 구성요소 중 어디에 놓이는가

### 1.2 핵심 역할 = OS는 자원 할당자이자 제어 프로그램으로서 무엇을 담당하는가

#### 1.2.1 자원 할당자 = 충돌하는 자원 요청 사이에서 효율성과 공정성을 조정하는 역할

#### 1.2.2 제어 프로그램 = 프로그램 실행을 통제해 오류와 부적절한 사용을 막는 역할

### 1.3 포함 범위와 경계 = kernel / system programs / application programs는 어떻게 구분되며, OS 정의가 왜 고정되지 않는가

## 2. 컴퓨터 시스템의 하드웨어 기반과 동작 흐름 = 부팅, 인터럽트, I/O, 저장계층을 따라 시스템이 실제로 어떻게 움직이는가

### 2.1 하드웨어 연결과 확장 구조 = CPU·메모리·장치 제어기가 어떻게 연결되고, single/multiprocessor·NUMA·cluster로 어떻게 확장되는가

#### 2.1.1 기본 연결 구조 = CPU·장치 제어기·공유 메모리가 공통 버스로 연결되는 형태

#### 2.1.2 단일 시스템 내부 확장 = single-processor에서 multiprocessor와 `NUMA`로 넓어지는 형태

#### 2.1.3 다중 시스템 결합 확장 = 여러 시스템이 저장장치를 공유하며 cluster를 이루는 형태

### 2.2 시스템 시작과 제어 전환 = bootstrap으로 커널이 올라오고, interrupt/trap으로 제어가 어떻게 이동하는가

#### 2.2.1 시작 시동 = bootstrap program이 firmware에서 커널을 적재하고 실행을 시작하는 과정

#### 2.2.2 인터럽트 기반 제어 전환 = interrupt / trap / exception이 CPU 제어를 서비스 루틴으로 넘기고 복귀시키는 원리

### 2.3 I/O 진행 메커니즘 = device controller/driver, interrupt-driven I/O, synchronous/asynchronous I/O가 어떻게 맞물리는가

#### 2.3.1 I/O 수행 주체와 상태 기록 = device controller / device driver / device-status table이 요청과 장치 상태를 어떻게 붙드는가

#### 2.3.2 I/O 완료 대기 방식 = synchronous I/O와 asynchronous I/O가 제어 복귀 시점을 어떻게 다르게 잡는가

### 2.4 저장 계층과 데이터 이동 기반 = main memory·secondary storage·cache를 따라 데이터가 어떤 계층에서 이동하는가

#### 2.4.1 저장 장치의 계층 = main memory / secondary storage / tertiary storage가 속도·비용·휘발성 기준으로 어떻게 배열되는가

#### 2.4.2 캐싱과 계층 간 이동 = cache가 느린 저장소의 데이터를 더 빠른 계층으로 복사하고, storage hierarchy 사이 이동이 어떻게 일어나는가

## 3. 운영체제의 실행 원리와 관리 책임 = multiprogramming/dual-mode 위에서 OS가 process·memory·storage·protection을 어떻게 관리하는가

### 3.1 여러 작업을 굴리는 실행 기반 = multiprogramming / timesharing / process를 통해 OS가 CPU와 메모리를 번갈아 쓰게 하는 방식

### 3.2 커널을 보호하는 실행 규칙 = dual-mode / privileged instruction / timer로 사용자 코드와 운영체제를 분리하는 방식

### 3.3 프로세스와 메모리 관리 = process management와 memory management를 통해 실행 주체와 주기억장치를 운영하는 책임

### 3.4 저장과 입출력 관리 = file-system / mass-storage / caching / I-O subsystem을 통해 데이터 저장과 장치 접근을 운영하는 책임

### 3.5 보호와 보안 책임 = protection / security로 사용자·프로세스·자원 사이 접근 경계를 세우는 책임

### 3.6 커널 내부 표현 기반 = kernel data structures로 운영체제 상태를 어떤 자료구조로 담는가

## 4. 운영체제가 놓이는 계산 환경 = 전통적 시스템에서 분산·가상화·클라우드·실시간 환경까지 OS가 어디서 어떻게 배치되는가

### 4.1 개인 기기 중심 환경 = traditional computing과 mobile computing에서 OS가 단말·포털·무선 연결을 어떻게 감당하는가

### 4.2 네트워크로 결합된 협력 환경 = distributed system / client-server / peer-to-peer에서 여러 시스템이 자원을 어떻게 나누는가

### 4.3 가상화된 실행 환경 = host / guest / `VMM` 위에서 여러 운영체제가 한 하드웨어를 어떻게 공유하는가

### 4.4 서비스형 자원 제공 환경 = cloud computing에서 계산·저장·플랫폼이 네트워크 서비스로 어떻게 제공되는가

### 4.5 시간 제약 특화 환경 = real-time embedded systems에서 OS가 고정된 시간 제약 아래 어떻게 동작하는가

# Chapter 5 Summary Note TOC Upgrade

## 1. CPU scheduling이 풀어야 하는 문제는 무엇인가 = CPU burst 구조, scheduler/dispatcher, preemption, 평가 기준으로 문제를 세운다

### 1.1 작업 부하의 구조 = CPU-I/O burst cycle과 CPU-burst distribution이 왜 scheduling 문제를 만드는가

#### 1.1.1 실행은 CPU와 I-O 대기의 교대로 이루어진다 = `CPU-I-O burst cycle`

#### 1.1.2 작업 부하는 burst 길이 분포로 갈린다 = 짧은 burst 위주와 긴 burst 위주, `I-O-bound`와 `CPU-bound`

### 1.2 CPU 할당 결정의 발생 지점 = 어떤 상태 전이에서 scheduler가 개입하고 preemption 여부가 갈리는가

#### 1.2.1 CPU를 스스로 넘기는 결정 지점 = `running -> waiting`, `running -> terminate`에서의 nonpreemptive scheduling

#### 1.2.2 CPU를 빼앗길 수 있는 결정 지점 = `running -> ready`, `waiting -> ready`에서의 preemptive scheduling

### 1.3 CPU 재할당의 실행 비용 = dispatcher가 문맥 전환과 재시작을 수행할 때 무엇이 오버헤드가 되는가

### 1.4 좋은 scheduling의 판단 기준 = CPU utilization, throughput, turnaround, waiting, response를 어떻게 볼 것인가

#### 1.4.1 CPU를 바쁘게 쓰는 기준 = `CPU utilization`, `throughput`

#### 1.4.2 개별 작업의 체감 시간을 줄이는 기준 = `turnaround time`, `waiting time`, `response time`

## 2. 단일 CPU에서 어떤 선택 규칙을 쓸 것인가 = ready queue에서 다음 실행 대상을 고르는 대표 알고리즘을 비교한다

### 2.1 FIFO 순서로 고르는 규칙 = `First-Come, First-Served (FCFS)`

### 2.2 예상 burst 길이로 고르는 규칙 = `Shortest-Job-First (SJF)` / `Shortest-Remaining-Time-First (SRTF)`

### 2.3 time quantum을 순환시키며 고르는 규칙 = `Round Robin (RR)`

### 2.4 우선순위 값으로 고르는 규칙 = `Priority scheduling`

### 2.5 우선순위를 고정된 여러 queue로 조직하는 규칙 = `Multilevel queue scheduling`

### 2.6 우선순위를 queue 이동으로 조정하는 규칙 = `Multilevel feedback queue scheduling`

## 3. 실행 환경이 바뀌면 scheduling은 어떻게 달라지는가 = multiprocessor/multicore와 real-time 제약이 일반 scheduling에 추가 조건을 붙인다

### 3.1 프로세서가 여러 개인 환경 = multiple-processor scheduling, multicore, hardware multithreading, load balancing, affinity, NUMA

#### 3.1.1 스케줄러와 ready queue를 어디에 둘 것인가 = asymmetric/symmetric multiprocessing, common queue/private queue

#### 3.1.2 한 코어의 실행 자원을 어떻게 활용할 것인가 = multicore, memory stall, hardware multithreading, coarse/fine-grained multithreading

#### 3.1.3 여러 프로세서 사이 작업과 locality를 어떻게 조정할 것인가 = load balancing, push/pull migration, processor affinity, NUMA

### 3.2 deadline 제약이 있는 환경 = real-time scheduling, latency, periodic task, rate-monotonic, EDF

#### 3.2.1 real-time scheduling이 추가하는 요구 = soft/hard real-time, event latency, interrupt/dispatch latency

#### 3.2.2 deadline 기반 작업을 어떻게 모델링할 것인가 = periodic task의 `t`, `d`, `p`

#### 3.2.3 deadline 보장을 위해 어떤 우선순위 규칙을 쓰는가 = `rate-monotonic scheduling`, `EDF`

## 4. 현실 시스템은 이를 어떻게 구현하고 평가하는가 = 실제 OS 사례와 성능 평가 방법으로 장을 닫는다

### 4.1 실제 OS는 scheduling을 어떻게 구현하는가 = Linux, Windows, Solaris 사례

### 4.2 scheduling 알고리즘을 어떻게 평가하는가 = deterministic modeling, queueing models, simulation, implementation

# Chapter 4 Summary Note TOC Upgrade

## 1. Thread가 무엇인가 = process를 나누면 무엇이 공유되고 무엇이 분리되는가

### 1.1 thread별로 분리되는 실행 문맥 = thread ID / PC / register set / stack

### 1.2 process 안에서 공유되는 실행 기반 = code / data / OS resources

## 2. Thread를 왜 쓰는가 = multithreading의 이점과 multicore 제약을 어떻게 이해할 것인가

### 2.1 thread를 도입하는 직접 이유 = responsiveness / resource sharing / economy / scalability

### 2.2 multicore에서 달라지는 실행 의미 = concurrency와 parallelism을 어떻게 구분할 것인가

#### 2.2.1 단일 코어에서의 병행성 = 하나의 코어에서 여러 thread가 시간을 나눠 progress하는 경우

#### 2.2.2 다중 코어에서의 병렬성 = 여러 코어에 thread를 나눠 동시에 실행하는 경우

##### 2.2.2.1 같은 연산을 데이터를 나눠 수행 = `data parallelism`

##### 2.2.2.2 다른 작업을 나눠 수행 = `task parallelism`

### 2.3 multicore에서 마주치는 설계 난점과 성능 한계 = 분해 난점과 `Amdahl's Law`

#### 2.3.1 병렬 작업으로 나누는 설계 난점 = identifying tasks / balance / data splitting / data dependency / testing and debugging

#### 2.3.2 직렬 구간이 남기는 성능 상한 = `Amdahl's Law`

## 3. Thread를 어떻게 지원하는가 = user/kernel thread와 매핑 모델을 어떻게 설계하는가

### 3.1 thread 지원 주체 = thread를 user space와 kernel 중 누가 직접 관리하는가

#### 3.1.1 user thread = kernel 지원 없이 user space의 thread library가 관리

#### 3.1.2 kernel thread = 운영체제가 직접 지원하고 관리

### 3.2 user-kernel 대응 구조 = user thread와 kernel thread를 몇 대 몇으로 연결하는가

#### 3.2.1 many-to-one = 여러 user thread를 하나의 kernel thread에 매핑

#### 3.2.2 one-to-one = 각 user thread를 각각의 kernel thread에 매핑

#### 3.2.3 many-to-many = 여러 user thread를 더 적거나 같은 수의 kernel thread에 다중 매핑

#### 3.2.4 two-level = many-to-many에 binding 가능성을 추가한 변형

# Chapter 2 Summary Note

## 1. 사용자 -> API = 사용자가 접하는 인터페이스와 요청 수행 주체가 프로그래머의 호출 규약으로 이어지는 구간

### 1.1 사용자 조작 시작점 = CLI / GUI / Touch처럼 사용자가 요청을 발생시키는 인터페이스

#### 1.1.1 명령 입력 중심 = `CLI`; 입력 해석은 command interpreter / shell이 담당

- `CLI` = 텍스트 명령을 직접 입력하는 인터페이스.
- command interpreter의 핵심 역할 = 다음 사용자 명령을 받아 해석하고 실행한다.
- 구현 방식
  - command interpreter 자체가 명령 실행 코드를 포함할 수 있다.
  - 많은 명령을 별도 `system program`으로 두고 shell이 이를 호출할 수도 있다.
- 이 구조는 새 명령을 파일 형태로 추가하기 쉬워 확장성이 높다.

#### 1.1.2 시각 조작 중심 = `GUI`

- `GUI` = 창, 메뉴, 아이콘, 포인터 중심 인터페이스.
- 사용자는 클릭으로 프로그램 실행, 파일/디렉터리 선택, 메뉴 명령 호출을 수행한다.
- 의미 = 명령 문자열 대신 시각 객체 조작으로 요청을 표현한다.
- 역사적 맥락 = Xerox PARC에서 시작되어 Apple Macintosh, Windows 계열로 널리 퍼졌다.

#### 1.1.3 직접 접촉 중심 = `Touch interface`

- `Touch interface` = 손가락 누르기, 밀기 같은 gesture로 요청을 입력하는 인터페이스.
- 모바일 환경에서는 마우스/키보드보다 실용적이다.
- 많은 스마트폰은 화면 위 가상 키보드도 함께 제공한다.

### 1.2 요청 수행 주체 = 사용자 요청을 실제로 실행하는 프로그램 층

- 사용자가 체감하는 OS의 상당 부분은 `system call` 자체보다 이 사용자 프로그램 층에서 드러난다.
- 교재의 표현으로는 `system services` 또는 `system utilities`가 프로그램 개발과 실행을 위한 편리한 환경을 제공한다.

#### 1.2.1 사용자 직접 실행 프로그램 = 사용자가 호출해 파일, 상태, 수정, 개발, 통신 같은 작업을 수행하는 `system program` / `system utility`

- 대표 범주
  - `file manipulation` = 생성, 삭제, 복사, 이름 변경, 목록 보기, 출력 등
  - `status information` = 날짜/시간, 메모리, 디스크 공간, 사용자 수, 성능, 로그, 디버깅 정보 확인
  - `file modification` = 편집, 검색, 변환
  - `programming-language support` = compiler / assembler / debugger / interpreter
  - `program loading and execution` = loader, linkage editor, debugging support
  - `communications` = 메시지 전송, 웹 탐색, 전자우편, 원격 로그인, 파일 전송
- 핵심 = 많은 유틸리티는 `system call`의 사용자 친화적 포장층이며, 일부는 그보다 훨씬 복잡한 기능을 제공한다.
- 실행 파일 준비 흐름
  - source code -> compile -> `relocatable object file`
  - `linker` = 여러 object file을 하나의 executable binary로 결합
  - `loader` = executable binary를 메모리에 적재
  - `relocation` = 실제 메모리 위치에 맞게 주소를 조정하는 linking/loading 관련 작업

#### 1.2.2 상주 서비스 프로그램 = 화면 밖에서 계속 동작하며 기능을 제공하는 background service / daemon

- 일부 background service는 작업 후 종료되고, 일부는 시스템 종료까지 계속 실행된다.
- 이름 = services / subsystems / daemons
- 의미 = 사용자는 전면 프로그램을 직접 다루더라도, 실제 기능 제공은 뒤의 상주 서비스와 연동되어 이루어질 수 있다.

- 실행 환경 대비
  - `FreeBSD` 같은 multitasking system에서는 로그인 후 shell이 실행되고, shell은 `fork()`로 새 프로세스를 만들고 `exec()`로 프로그램을 적재·실행한다. shell은 foreground 작업을 기다리거나 background 작업과 병행해 계속 실행될 수 있다.
  - `Arduino` 같은 single-tasking 예시는 표준 플랫폼에 full OS가 없고, 작은 `boot loader`가 업로드된 sketch를 메모리 특정 위치에 적재한다. 즉 모든 플랫폼이 동일한 OS 표면과 유틸리티 층을 갖는 것은 아니다.

### 1.3 프로그래머의 호출 표면 = 요청 수행 주체가 OS 기능을 API 형태로 요구하는 지점

#### 1.3.1 대표 API 규약 = `Win32 API` / `POSIX API` / `Java API`

- `API` = application programmer가 직접 상대하는 함수 집합, 매개변수 형식, 반환값 규약.
- 프로그래머는 보통 직접 `system call`을 다루기보다 `API`에 맞춰 프로그램을 작성한다.
- `API`를 쓰는 이유
  - `portability` = 같은 API를 지원하는 시스템이라면 프로그램 이식이 쉬움
  - `abstraction` = 실제 system call의 세부 구현 복잡성을 숨김

#### 1.3.2 API가 표현하는 요구 범주 = 프로그래머가 어떤 종류의 OS 기능을 호출하는가

##### 1.3.2.1 사용자 작업을 성립시키는 요구 = 프로그램이 실제 작업을 수행하게 하는 호출 범주

###### 1.3.2.1.1 프로그램 실행 = `program execution`

- 프로그램을 메모리에 적재하고 실행하며, 정상/비정상 종료까지 다룬다.

###### 1.3.2.1.2 데이터 입출력과 파일 조작 = `I-O` / `file-system manipulation`

- 실행 중인 프로그램이 파일이나 I/O 장치와 데이터를 주고받게 한다.
- 파일/디렉터리 생성, 삭제, 탐색, 읽기/쓰기, 권한 관리까지 포함한다.

###### 1.3.2.1.3 프로세스 간 협력 = `communications`

- 같은 컴퓨터 안 또는 다른 시스템 사이에서 프로세스가 데이터를 교환하게 한다.
- 구현 방식
  - `shared memory` = 여러 프로세스가 공유 메모리 구역을 읽고 쓴다.
  - `message passing` = OS가 정해진 형식의 메시지를 전달한다.

##### 1.3.2.2 시스템 운영을 유지하는 요구 = 시스템 상태를 안정적으로 관리하게 하는 호출 범주

###### 1.3.2.2.1 오류 감지와 일관성 유지 = `error detection`

- CPU, memory hardware, I/O device, user program에서 오류를 계속 감지해야 한다.
- OS는 오류 유형에 따라 적절한 조치를 취해 계산 결과의 일관성을 유지해야 한다.

###### 1.3.2.2.2 자원 배분 = `resource allocation`

- 여러 사용자나 여러 작업이 동시에 실행될 때 CPU, main memory, file storage, I/O device를 배분한다.
- 어떤 자원은 전용 allocation code가 필요하고, 어떤 자원은 일반적 request/release 코드로 다룰 수 있다.

###### 1.3.2.2.3 사용 추적 = `logging`

- 어떤 프로그램이 어떤 종류의 자원을 얼마나 쓰는지 추적한다.

##### 1.3.2.3 접근 경계를 세우는 요구 = 누가 어떤 자원에 접근할 수 있는지 정하는 호출 범주

###### 1.3.2.3.1 내부 접근 통제 = `protection`

- 동시 실행 프로세스들이 서로 부적절하게 간섭하지 못하도록 시스템 자원 접근을 통제한다.

###### 1.3.2.3.2 외부 방어 = `security`

- 사용자 인증과 외부 접근 방어를 통해 시스템을 outsiders의 잘못된 접근 시도로부터 보호한다.
- 핵심 = weakest link 하나가 전체 보호 체계를 무너뜨릴 수 있다.

## 2. API -> 커널 = 프로그램의 요청이 system call을 통해 커널 서비스로 번역되는 구간

### 2.1 API 호출을 커널 진입으로 연결하는 층 = `system-call interface`

이 연결은 더 넓게 보면 라이브러리, 로더, 언어 런타임 등을 포함한 `RTE` 맥락 안에서 이루어진다.

- `RTE` = 특정 언어로 작성된 응용프로그램을 실행하기 위해 필요한 전체 소프트웨어 집합.
- `system-call interface`의 역할
  - API 함수 호출을 가로채 적절한 system call로 연결
  - system call 번호를 기준으로 테이블에서 커널 진입점을 선택
  - OS kernel 안의 intended system call을 호출
  - system call의 결과 상태를 호출자에게 반환
- 프로그래머는 API 규약만 알면 되고, 실제 OS 인터페이스 세부는 대부분 `RTE`가 숨긴다.

### 2.2 커널 공식 진입 요청 = `system call`

사용자 프로그램이 OS 기능을 요구하는 공식 `kernel entry`이며, 겉으로는 C/C++ 함수처럼 보일 수 있어도 본질은 커널 진입 요청이다.

### 2.3 system call의 구체 전개 = 작업 예시, 매개변수 전달, 요청 범주로 풀어 보기

#### 2.3.1 작업 분해 관점 = 사용자에게는 한 작업이어도 내부에서는 여러 system call로 나뉜다

##### 2.3.1.1 파일 복사 예시 = `cp in.txt out.txt` 같은 단순 작업도 여러 OS 호출의 조합으로 이루어진다

- 파일 이름은 명령행 인자로 줄 수도 있고, 프로그램이 사용자에게 물어볼 수도 있다.
- 대화형 환경에서는 화면에 prompt를 쓰고, 키보드에서 입력을 읽고, 파일 이름을 선택하는 과정 자체가 여러 I/O system call을 요구한다.
- 결론 = 사용자에게는 하나의 "복사" 작업이지만, OS 입장에서는 다수의 읽기/쓰기/열기/닫기 관련 호출 묶음이다.

##### 2.3.1.2 라이브러리 경유 예시 = `printf()` 같은 고수준 함수도 결국 `write()` 같은 system call로 이어진다

- 표준 C library가 `printf()` 호출을 가로채고 필요한 `write()` system call을 invoke한다.
- library는 `write()`의 반환값을 다시 사용자 프로그램에 전달한다.
- 의미 = 많은 표준 library 호출은 곧바로 커널이 아니라 library -> system call -> kernel 경로를 따른다.

#### 2.3.2 매개변수 전달 관점 = system call은 필요한 정보를 레지스터, 메모리, 스택 방식으로 받는다

##### 2.3.2.1 레지스터 방식 = 가장 단순하지만 전달 가능한 매개변수 수가 제한된다

- desired system call의 identity와 함께 필요한 값을 register에 직접 넣는다.

##### 2.3.2.2 메모리 블록 방식 = 매개변수들을 메모리에 두고 그 주소를 전달한다

- parameter block/table을 메모리에 만들고, 그 주소를 register를 통해 OS에 넘긴다.
- Linux, Solaris가 이 접근을 사용한다.
- 장점 = 매개변수 개수와 길이 제약이 작다.

##### 2.3.2.3 스택 방식 = 프로그램이 push한 값을 OS가 읽어 전달받는다

- 프로그램이 stack에 매개변수를 push하고, OS가 이를 pop해 사용한다.
- 장점 = block 방식과 마찬가지로 매개변수 수/길이 제한이 적다.

#### 2.3.3 요청 분류 관점 = system call은 기능별 범주로 묶여 커널 서비스 집합을 이룬다

##### 2.3.3.1 실행 주체 제어 = 프로세스의 생성, 종료, 실행, 대기를 다루는 `process control`

- create / terminate process
- load / execute
- get-set process attributes
- wait / signal event
- allocate / free memory

##### 2.3.3.2 데이터와 장치 조작 = 파일과 I/O 장치에 대한 접근을 다루는 범주

###### 2.3.3.2.1 파일 관리 = `file management`

- create / delete file
- open / close
- read / write / reposition
- get-set file attributes

###### 2.3.3.2.2 장치 관리 = `device management`

- request / release device
- read / write / reposition
- get-set device attributes
- logically attach / detach devices

##### 2.3.3.3 상태와 연결 관리 = 시스템 상태 유지와 프로세스 간 연결을 다루는 범주

###### 2.3.3.3.1 정보 유지 = `information maintenance`

- get-set time/date
- get-set system data
- get-set process/file/device attributes

###### 2.3.3.3.2 통신 = `communications`

- create-delete communication connection
- send-receive messages
- transfer status information
- attach-detach remote devices

##### 2.3.3.4 접근 권한 관리 = 자원 접근 허용 범위를 다루는 `protection`

- get-set file permissions

## 3. 커널 내부 처리 = 커널을 어떤 목표, 원칙, 구조로 조직해 요청을 처리하는가

### 3.1 설계 목표 관점 = 좋은 OS를 누구 기준으로 어떻게 정의하는가

#### 3.1.1 사용자 관점의 목표 = convenient / easy to learn / reliable / safe / fast

사용자 목표는 `사용 편의`, `신뢰성과 안전`, `성능`의 세 묶음으로 읽을 수 있다. `convenient`와 `easy to learn`은 사용 부담을 낮추는 목표이고, `reliable`과 `safe`는 믿고 쓸 수 있는 시스템을 뜻하며, `fast`는 같은 기능을 더 짧은 시간 안에 제공하는 성능 목표이다.

#### 3.1.2 시스템 제작자 관점의 목표 = easy to design / implement / maintain / flexible / reliable / efficient

시스템 목표는 `만들기 쉬움`, `유지·변화 대응`, `품질과 자원 효율`의 묶음으로 읽을 수 있다. `easy to design`와 `implement`는 초기 제작 부담을 낮추고, `maintain`와 `flexible`은 이후 수정과 확장에 대응하며, `reliable`과 `efficient`는 품질과 효율을 동시에 확보하려는 목표이다.

### 3.2 설계 원칙 관점 = 정책과 메커니즘을 어떻게 구분하는가

#### 3.2.1 `Policy` = 무엇을 할 것인가

환경과 요구에 따라 바뀔 수 있는 결정 내용이다. 예를 들어 CPU를 누구에게 얼마나 줄지, 어떤 기준으로 자원을 배분할지가 여기에 속한다.

#### 3.2.2 `Mechanism` = 그것을 어떻게 실현할 것인가

정책을 실제로 실행하게 만드는 비교적 안정적인 수단이다. 예를 들어 `timer`는 CPU 보호와 제어 전환을 가능하게 하는 mechanism이고, 그 값을 얼마로 둘지는 policy에 속한다. 핵심 = 정책은 바뀌기 쉽고, 메커니즘은 그 변화를 받쳐 주는 기반이므로 둘을 분리해야 flexibility가 커진다.

##### 3.2.2.1 구현 수단 = `assembly` / `C` / `C++` 같은 언어 선택으로 메커니즘을 구현

###### 3.2.2.1.1 구현 경향 = 초기 OS는 `assembly` 중심이었고, 현대 OS는 주로 `C` / `C++`를 쓰며 필요한 저수준 부분만 `assembly`를 사용한다

- 초기 운영체제는 거의 전부 assembly language로 작성되었다.
- 현대 운영체제는 lowest kernel level만 assembly + C로 두고, 상위 루틴과 시스템 라이브러리는 C / C++ 또는 더 높은 언어를 사용한다.

###### 3.2.2.1.2 구현 언어의 교환 = 고수준 언어는 생산성과 이식성을 높이지만 성능·공간 비용이 늘 수 있다

- 장점 = 더 빠르게 작성 가능, 코드가 더 compact, 이해와 debugging이 쉬움, 다른 hardware로 porting이 쉬움
- 단점 = reduced speed, increased storage requirements

##### 3.2.2.2 구조 조직 = 같은 기능을 어떤 내부 구조로 묶을 것인가

여기서는 같은 OS 기능을 커널 안에 어떤 결합 방식으로 배치할지 본다. 핵심 대비는 `모놀리식`의 밀결합과 `계층형`의 분리 구조이다.

###### 3.2.2.2.1 모놀리식 구조 = 큰 단일 커널로 기능을 묶어 빠른 내부 통신을 얻는 방식

`UNIX` 전통 구조는 `system programs`와 `kernel`의 두 부분으로 나눌 수 있다. kernel은 `system-call interface` 아래, physical hardware 위에 위치하며 여러 interface와 device driver를 함께 묶어 file system, CPU scheduling, memory management 같은 기능을 제공한다. `Linux`에서는 application이 `glibc`를 통해 system call interface와 연결된다. 장점 = system-call interface overhead가 작고 kernel 내부 통신이 빠르다. 단점 = 구현과 확장이 어렵다. 그럼에도 속도와 효율 때문에 여전히 널리 쓰인다.

###### 3.2.2.2.2 계층형 구조 = 기능을 계층으로 분리해 이해와 디버깅을 쉽게 하는 방식

계층형 구조는 loosely coupled system에 가깝다. layer 0은 hardware, 최상층은 user interface이며 각 층은 자기보다 아래층의 연산과 서비스만 사용한다. 장점 = construction과 debugging이 단순하다. 한계 = 각 층의 기능 경계를 적절히 정의하기 어렵기 때문에 pure layered OS는 상대적으로 드물다.

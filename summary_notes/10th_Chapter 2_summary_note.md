# Chapter 2 Summary Note

## 1. 장 전체 지도 = 사용자 인터페이스부터 커널·하드웨어까지 한 경로로 묶기

사용자 관점의 표면과 OS 내부 처리 경로를 한 그림으로 연결하는 도입부.

### 1.1 핵심 경로 = 사용자 요청이 커널 서비스와 하드웨어 제어로 내려가는 흐름

- `User` -> `UI` -> `application/system program` -> `API` -> `system-call interface` -> `kernel` -> `hardware`
- 이 장의 핵심 = 운영체제는 단순히 기능 목록이 아니라, 위 경로 전체를 통해 `서비스를 제공하고`, `호출을 받아들이고`, `내부 구조로 처리하는 시스템`

### 1.2 읽기 틀 = 제공 기능 / 접근 경로 / 내부 구조의 세 축

- `무엇을 제공하나` = OS services
- `어떻게 닿나` = UI, API, system call, RTE
- `안에서는 어떻게 짜나` = 설계 원칙, monolithic, layered

## 2. OS가 바깥에 제공하는 것 = 사용자 작업 지원과 시스템 운영 지원

운영체제를 외부에서 볼 때 드러나는 서비스들을 사용자용 기능과 시스템 유지 기능으로 나눈다.

### 2.1 사용자 작업 지원 = 실행·입출력·통신·오류 대응으로 프로그램 사용을 성립시키는 서비스

#### 2.1.1 사용자 접점 = 명령 입력과 조작 방식을 정하는 인터페이스

- `CLI` = 텍스트 명령 기반 인터페이스
  - 명령 해석 주체 = command interpreter / shell
  - 구현 방식
    - shell 자체가 명령 실행 코드를 포함
    - 명령을 개별 system program으로 분리
- `GUI` = 창, 메뉴, 아이콘 기반 인터페이스
- `Touch-screen interface` = 터치와 제스처 기반 인터페이스
  - 특징 = 모바일 환경에 적합하며 보통 가상 키보드를 함께 사용

#### 2.1.2 실행 지원 = 프로그램 적재·실행·입출력·파일 작업을 가능하게 하는 기능

- `Program execution` = 프로그램 적재, 실행, 정상 종료, 비정상 종료를 관리
- `I/O operations` = 프로그램이 파일이나 장치와 데이터를 주고받게 함
- `File-system manipulation` = 파일/디렉터리 생성, 삭제, 탐색, 읽기/쓰기, 권한 관리 지원

#### 2.1.3 협업 지원 = 프로세스들이 데이터를 교환하고 협력하게 하는 통신 기능

- `Communications` = 같은 시스템 내부 또는 다른 시스템 사이에서 프로세스가 데이터를 교환
- 구현 방식
  - `Shared memory` = 같은 메모리 구역을 함께 읽고 씀
  - `Message passing` = OS가 정해진 형식의 메시지를 전달

#### 2.1.4 신뢰성 유지 = 오류를 감지하고 계산 일관성을 지키는 기능

- `Error detection` = CPU, memory, I/O device, user program의 오류를 감지
- `Error handling` = 오류 종류에 맞는 조치를 취해 계산 결과의 일관성을 유지

### 2.2 시스템 유지 지원 = 경쟁 자원 배분과 사용 통제를 맡는 서비스

#### 2.2.1 자원 배분 = 동시 실행 작업 사이에서 CPU·메모리·장치를 조정

- `Resource allocation` = 여러 사용자/작업이 경쟁할 때 CPU, 메모리, 저장공간, I/O 장치를 나눠 줌
- 자원 처리 성격
  - 전용 정책이 필요한 자원 = CPU cycles / main memory / file storage
  - 일반 요청-반납 방식으로 다루기 쉬운 자원 = I/O devices

#### 2.2.2 사용 추적 = 자원 사용량과 사용 주체를 기록

- `Logging` = 자원 사용량과 사용 주체를 기록

#### 2.2.3 접근 통제 = 내부 보호와 외부 보안을 함께 다룸

- `Protection` = 내부 사용자/프로세스 사이의 자원 접근을 통제
- `Security` = 외부의 부적절한 접근 시도로부터 시스템을 방어
- 핵심 관점 = weakest link 하나가 전체 체계를 무너뜨릴 수 있음

## 3. 사용자 호출이 커널 작업이 되기까지 = API에서 system call로 내려가는 접근 경로

프로그래머가 보는 인터페이스와 커널이 실제로 받는 호출 사이의 연결 방식을 설명한다.

### 3.1 인터페이스 계층 = API·system call·RTE가 서로 다른 역할을 맡음

#### 3.1.1 `API` = 프로그래머가 직접 호출하는 규약 계층

- 의미 = 함수 집합, 매개변수 형식, 반환값 규약을 정한 인터페이스
- 대표 예시 = `Win32 API` / `POSIX API` / `Java API`
- API를 쓰는 이유
  - `Portability` = 같은 API를 지원하면 프로그램 이식이 쉬움
  - `Abstraction` = 실제 system call의 세부 복잡성을 숨김

#### 3.1.2 `System call` = 사용자 모드에서 커널 모드로 들어가는 공식 진입점

- 역할 = 사용자 프로그램이 OS 기능을 요청하는 직접 창구
- 성격 = 보통 C/C++ 함수 형태로 드러나지만, 실제 의미는 `kernel entry`

#### 3.1.3 `RTE`와 system-call interface = API 호출을 커널 진입으로 번역하는 연결 층

- `Run-Time Environment (RTE)` = 컴파일러/인터프리터, 라이브러리, 로더 등을 포함한 실행 지원 집합
- `System-call interface`
  - API 호출을 적절한 system call로 변환
  - system call 번호와 테이블로 커널 진입점을 선택
  - 커널 결과를 다시 호출자에게 반환
- 핵심 = 프로그래머는 API 규약만 따르면 되고, 내부 연결은 RTE가 처리

### 3.2 호출 분해 = 겉으로는 한 작업이어도 내부에서는 여러 호출로 나뉨

#### 3.2.1 파일 복사 예시 = 단순한 사용자 작업이 복수의 system call로 분해됨

- 명령행 방식 = 예) `cp in.txt out.txt`
- 대화형 방식 = 화면 출력, 키보드 입력, 파일 선택 등 추가 I/O 호출이 필요
- 핵심 = 사용자 입장에선 한 작업이지만, OS 입장에선 여러 system call의 조합

#### 3.2.2 라이브러리 경유 = 고수준 함수가 라이브러리를 거쳐 커널 호출로 연결됨

- `printf()` -> C library -> `write()` -> kernel -> return value 복귀
- 의미 = 라이브러리 함수는 종종 system call의 친화적 포장지 역할을 함

### 3.3 매개변수 전달 = 호출 정보가 레지스터·메모리·스택으로 전달됨

- `Registers` = 가장 단순하지만 개수 제한이 있음
- `Block/Table in memory` = 메모리 블록 주소를 레지스터로 전달
  - 예시 = Linux, Solaris
- `Stack` = 프로그램이 push, OS가 pop
- 공통 장점 = block/table, stack 방식은 매개변수 개수와 길이 제약이 작음

### 3.4 system call 분류 = 커널 요청을 기능별 범주로 나누기

#### 3.4.1 실행 주체 제어 = 프로세스 생성·실행·종료를 다루는 호출

- `Process control` = create / terminate / load / execute / wait / signal / allocate memory / free memory

#### 3.4.2 데이터와 장치 조작 = 파일과 I/O 장치를 읽고 쓰고 설정하는 호출

- `File management` = create / delete / open / close / read / write / reposition / attribute get-set
- `Device management` = request / release / read / write / reposition / attach-detach / attribute get-set

#### 3.4.3 상태와 연결 관리 = 시스템 정보 조회와 통신 연결을 다루는 호출

- `Information maintenance` = time/date, system data, process/file/device attributes의 get-set
- `Communications` = connection create-delete, send-receive, status transfer, remote device attach-detach

#### 3.4.4 권한 관리 = 접근 권한을 설정하고 확인하는 호출

- `Protection` = file permission get-set

## 4. 실행 예시로 보는 운영 환경 차이 = 멀티태스킹 시스템과 단일 작업 플랫폼 비교

운영체제가 있는 환경과 거의 없는 환경을 대비해 호출 구조의 실제 의미를 보여 준다.

### 4.1 멀티태스킹 시스템 = shell과 실행 프로그램이 병존하며 제어를 주고받음

- `FreeBSD`
  - 로그인 후 shell 실행
  - 새 프로그램 실행 = `fork()` -> `exec()`
  - 이후 선택
    - foreground = shell이 완료를 기다림
    - background = shell이 계속 명령을 받음
- 핵심 = 멀티태스킹에서는 command interpreter도 하나의 살아 있는 프로세스

### 4.2 단일 작업 시스템 = full OS 없이 부트로더 중심으로 동작하는 경우

- `Arduino`
  - 표준 플랫폼에 운영체제가 없음
  - PC에서 작성/컴파일한 sketch를 USB로 flash memory에 업로드
  - `Boot loader`가 sketch를 특정 메모리 위치에 적재
- 핵심 = 모든 컴퓨팅 플랫폼이 full OS를 필요로 하지는 않음

## 5. 사용자가 실제로 접하는 OS 표면 = system utilities와 실행 지원 도구

커널 진입점 자체보다, 그 위에서 사용자 경험을 구성하는 유틸리티 계층에 초점을 둔다.

### 5.1 위치와 경계 = system call 위에서 동작하는 사용자 수준 도구 계층

- `System services / system utilities` = 프로그램 개발과 실행에 편리한 환경 제공
- 경계 = 여기서의 `system service`는 커널 진입점인 `system call`이 아니라, 그 위에서 동작하는 사용자 수준 유틸리티 묶음
- 사용자 관점 = 많은 사용자는 실제 OS를 `system call`보다 `application/system program`을 통해 체감

### 5.2 기능 분류 = 유틸리티를 파일·개발·실행·백그라운드 작업으로 나누기

#### 5.2.1 파일과 상태 다루기 = 파일 조작과 시스템 상태 확인을 위한 기본 도구

- `File management` = create / delete / copy / rename / print / dump / list / manipulate
- `Status information` = 날짜, 시간, 메모리, 디스크 공간, 사용자 수, 성능, 로그, 디버깅 정보 제공
- 일부 시스템의 `registry` = 구성 정보를 저장하고 조회

#### 5.2.2 내용과 코드 다루기 = 편집·변환·번역 도구로 개발을 지원

- `File modification` = 텍스트 편집, 검색, 변환
- `Programming-language support` = compiler / assembler / debugger / interpreter

#### 5.2.3 실행과 통신 지원 = 프로그램 적재·실행과 사용자 간 연결을 지원

- `Program loading and execution` = absolute loader / relocatable loader / linkage editor / overlay loader / debugging support
- `Communications` = 화면 메시지, 웹 탐색, 전자우편, 원격 로그인, 파일 전송 지원

#### 5.2.4 보이지 않는 지속 작업 = 화면 밖에서 계속 도는 서비스성 프로그램

- `Background services` = 작업 완료 후 종료되거나 시스템 종료 시까지 계속 실행
- 이름 = services / subsystems / daemons

### 5.3 링크와 적재 = 소스 코드가 실행 파일과 메모리 적재 상태로 바뀌는 흐름

- source code -> compile -> `relocatable object file`
- `Linker` = 여러 object file을 하나의 executable binary로 결합
- `Loader` = executable binary를 메모리에 적재
- `Relocation` = 링크/적재 과정에서 실제 메모리 위치에 맞게 주소를 조정

## 6. OS 설계 기준 = 목표 설정, policy/mechanism 분리, 구현 언어 선택

좋은 운영체제를 정의하는 기준을 사용자 목표, 시스템 목표, 구현 전략으로 정리한다.

### 6.1 목표 분리 = 사용자 만족 기준과 시스템 제작 기준을 구분

- 설계 출발점 = 먼저 목표와 명세를 정함
- 영향 요인 = 하드웨어 선택, 시스템 종류
- `User goals` = convenient / easy to learn / reliable / safe / fast
- `System goals` = easy to design / implement / maintain / flexible / reliable / error-free / efficient

### 6.2 `Policy` vs `Mechanism` = 결정 내용과 실행 수단을 분리해 유연성 확보

- `Policy` = 무엇을 할 것인가
- `Mechanism` = 그것을 어떻게 할 것인가
- 분리 이유 = 정책은 환경과 시간에 따라 자주 바뀌므로, 메커니즘과 분리해야 유연성이 커짐
- 예시 = timer는 CPU 보호를 위한 mechanism, 얼마로 설정할지는 policy

### 6.3 구현 언어 선택 = 성능·이식성·개발 편의 사이의 교환

- 초기 OS = assembly language 중심
- 현대 OS = 주로 C / C++
- 계층별 경향
  - 커널 최하위 = assembly + C 가능
  - 상위 루틴/시스템 라이브러리 = C / C++ 또는 더 고수준 언어
- 고수준 언어 장점
  - 개발 속도가 빠름
  - 코드가 더 짧고 읽기 쉬움
  - 디버깅과 이식이 쉬움
- 고수준 언어 단점
  - 속도가 느려질 수 있음
  - 저장공간 요구가 커질 수 있음

## 7. OS 내부 조직 = 같은 기능도 커널 구조에 따라 장단점이 달라짐

운영체제 구조를 monolithic과 layered로 대비해 성능과 이해 용이성의 교환을 본다.

### 7.1 모놀리식 구조 = 커널 기능을 한 덩어리로 묶어 성능을 얻는 구조

#### 7.1.1 기본 성격 = 큰 단일 커널에 기능이 밀집된 구조

- `Monolithic structure` = 사실상 no-structure에 가까운 단순한 조직 방식
- 별칭 = `tightly coupled system`

#### 7.1.2 내부 배치 = system-call interface 아래에 거대한 커널이 위치

- `UNIX OS`의 두 부분
  - `System programs`
  - `Kernel`
- kernel의 위치 = system-call interface 아래, physical hardware 위
- kernel 내부 구성 = 여러 interface와 device driver가 함께 묶여 OS 기능 제공

#### 7.1.3 Linux 경로 예시 = 사용자 프로그램이 `glibc`를 거쳐 커널로 연결됨

- applications -> `glibc` -> system-call interface -> kernel
- 특징 = device driver와 핵심 OS 기능이 같은 커널 내부에서 밀접하게 연결

#### 7.1.4 평가 = 내부 호출은 빠르지만 구현·확장은 어려움

- 장점
  - system-call interface 오버헤드가 작음
  - kernel 내부 통신이 빠름
- 단점
  - 구현과 확장이 어려움
- 결론 = 구조적 단점이 있어도 속도와 효율 때문에 여전히 널리 사용

### 7.2 계층형 구조 = 기능을 층으로 나눠 이해와 디버깅을 쉽게 하는 구조

#### 7.2.1 기본 성격 = 각 층이 제한된 역할을 맡는 느슨한 결합 구조

- `Layered approach` = 기능을 작고 제한된 계층으로 나누는 방식
- 별칭 = `loosely coupled system`

#### 7.2.2 계층 규칙 = 각 층은 자신보다 낮은 층의 서비스만 사용

- layer 0 = hardware
- layer N = user interface
- 각 층은 자기보다 낮은 층의 연산과 서비스만 사용

#### 7.2.3 평가 = 구조적 명확성은 크지만 층 경계 설계가 어렵다

- 장점 = 구성과 디버깅이 단순
- 단점 = 각 층의 기능 경계를 깔끔하게 나누기 어렵기 때문에 순수 계층형 OS는 드묾

## 8. 최종 압축 = 서비스·호출 경로·설계 구조를 한 번에 묶는 시험 직전 정리

이 장의 핵심 대비와 전체 흐름을 마지막으로 한 번 더 고정하는 마무리 구간.

### 8.1 한 줄 요약 = Chapter 2가 설명하는 운영체제의 핵심 질문

- Chapter 2는 `OS가 무엇을 제공하나`보다 한 단계 더 나아가, `그 기능이 어떤 경로로 호출되고 어떤 구조 안에서 처리되는가`를 설명하는 장

### 8.2 핵심 대비 = 시험에서 가장 자주 헷갈리는 경계 정리

- `API` = 프로그래머가 직접 쓰는 규약
- `System call` = 커널 서비스의 진입점
- `System utility` = 그 위에서 동작하는 사용자 수준 도구
- `Policy` = 무엇을 할지
- `Mechanism` = 어떻게 할지
- `Monolithic` = 성능과 밀결합
- `Layered` = 단순성과 분리

### 8.3 최종 그림 = 사용자 표면에서 커널 구조까지를 한 번에 연결

- 사용자는 `UI`를 본다
- 프로그래머는 `API`를 호출한다
- 시스템은 `system-call interface`를 통해 커널에 진입한다
- 커널은 `hardware`를 제어하며 서비스를 제공한다
- 그 커널을 어떤 철학과 구조로 짤지 결정하는 것이 `OS design and structure`

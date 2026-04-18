# 10th_Chapter 4

# Pages 1-10

## Page 1
KOREA UNIVERSITY

Operating Systems (10th Ed., by A. Silberschatz)

Chapter 4 Threads & Concurrency

Heonchang Yu

Distributed and Cloud Computing Lab.

## Page 2
Contents

- Overview
- Multicore Programming
- Multithreading Models
- Thread Libraries
- Implicit Threading
- Threading Issues
- Operating-System Examples

## Page 3
Objectives

- Identify the basic components of a thread, and contrast threads and processes.
- Describe the major benefits and significant challenges of designing multithreaded processes.
- Illustrate different approaches to implicit threading, including thread pools, fork-join, and Grand Central Dispatch.
- Describe how the Windows and Linux operating systems represent threads.
- Design multithreaded applications using the Pthreads, Java, and Windows threading APIs.

## Page 4
Overview

- Thread - a light-weight process
  - A basic unit of CPU utilization - It comprises a thread ID, a program counter (PC), a register set, and a stack.
  - It shares with other threads belonging to the same process its code section, data section, and other operating-system resources
  - An application is implemented as a separate process with several threads of control.
    - An application that creates photo thumbnails from a collection of images may use a separate thread to generate a thumbnail from each separate image.
    - A web browser might have one thread display images or text while another thread retrieves data from the network.
    - A word processor may have a thread for displaying graphics, another thread for responding to keystrokes from the user, and a third thread for performing spelling and grammar checking in the background.

## Page 5
Single and Multithreaded Processes

[이미지]
단일 스레드 프로세스와 다중 스레드 프로세스의 구조를 비교한 도식. 코드, 데이터, 파일은 공유하고, 각 스레드는 별도의 레지스터/PC/스택을 가진다.

Figure 4.1 Single-threaded and multithreaded processes.

## Page 6
Overview

- A single application may be required to perform several similar tasks.
  - A web server accepts client requests for Web pages, images, sound, and so forth.
- One solution is to have the server run as a single process that accepts requests. When the server receives a request, it creates a separate process to service that request. - Process creation is time consuming and resource intensive.
- If the web-server process is multithreaded, the server will create a separate thread that listens for client requests.
- When a request is made, rather than creating another process, the server will create a new thread to service the request and resume listening for additional requests

## Page 7
Multithreaded Server Architecture

- Most operating system kernels are typically multithreaded.
  - As an example, during system boot time on Linux systems, several kernel threads are created. Each thread performs a specific task, such as managing devices, memory management, or interrupt handling.

[이미지]
클라이언트 요청을 서버가 받고, 요청 처리용 새 스레드를 생성한 뒤 다시 대기 상태로 돌아가는 서버 구조 도식.

Figure 4.2 Multithreaded server architecture.

## Page 8
Overview

- Benefits
  - Responsiveness
    - To continue running even if part of it is blocked or is performing a lengthy operation
  - Resource Sharing
    - Processes can share resources only through techniques such as shared memory and message passing.
  - Economy
    - Because threads share the resources of the process to which they belong, it is more economical to create and context-switch threads
  - Scalability
    - Can be even greater in a multiprocessor architecture, where threads may be running in parallel on different processing cores

## Page 9
Multicore Programming

- Multithreaded programming provides a mechanism for more efficient use of multiple computing cores and improved concurrency.
- On a system with a single computing core
  - Concurrency means that the execution of the threads will be interleaved over time, because the processing core is capable of executing only one thread at a time.
- On a system with multiple cores
  - Concurrency means that some threads can run in parallel, because the system can assign a separate thread to each core
- Parallelism implies a system can perform more than one task simultaneously
- Concurrency supports more than one task by allowing all the tasks to make progress

## Page 10
Multicore Programming

[이미지]
단일 코어에서는 여러 태스크가 시간 순서로 번갈아 실행되고, 멀티코어에서는 각 코어에서 태스크가 병렬로 실행되는 비교 도식.

Figure 4.3 Concurrent execution on a single-core system.

Figure 4.4 Parallel execution on a multicore system.

# Pages 11-20

## Page 11
Multicore Programming

- Five areas present challenges in programming for multicore system
- Identifying tasks
  - To find areas that can be divided into separate, concurrent tasks
- Balance
  - Ensure that the tasks perform equal work of equal value
- Data splitting
  - The data accessed and manipulated by the tasks must be divided to run on separate cores
- Data dependency
  - The data accessed by the tasks must be examined for dependencies between two or more tasks
- Testing and debugging
  - Testing and debugging such concurrent programs is inherently more difficult than testing and debugging single-threaded applications

## Page 12
Multicore Programming - Types of Parallelism

- Data parallelism - distributing subsets of the same data across multiple computing cores and performing the same operation on each core
- Task parallelism - distributing not data but tasks (threads) across multiple computing cores

[이미지]
데이터 병렬성과 태스크 병렬성을 비교하는 도식. 위쪽은 데이터를 여러 코어에 나누어 같은 연산을 수행하고, 아래쪽은 하나의 데이터를 기준으로 여러 태스크를 각 코어에 분배한다.

## Page 13
Amdahl's Law

- Identifies performance gains from adding additional computing cores to an application that has both serial and parallel components
- S is the portion of the application that must be performed serially on a system with N processing cores

[이미지]
Amdahl's Law 속도 향상 공식을 보여주는 박스. `speedup <= 1 / (S + (1-S)/N)` 형태의 식이 제시된다.

- If application is 75% parallel / 25% serial, moving from 1 to 2 cores results in speedup of 1.6 times
- As N approaches infinity, the speedup converges to 1 / S.
- Serial portion of an application can have a disproportionate effect on the performance gained by adding additional computing cores.
- Some argue that Amdahl's law does not take into account the hardware performance enhancements used in the design of contemporary multicore systems.

## Page 14
Amdahl's Law

[이미지]
처리 코어 수에 따른 속도 향상 그래프. 이상적인 속도 향상과 함께 S 값이 다른 여러 곡선이 비교된다.

## Page 15
Multithreading Models

- User threads
  - Supported above the kernel and are managed without kernel support

[이미지]
사용자 공간과 커널 공간을 나눈 다이어그램. 두 프로세스의 thread library가 사용자 공간에 있고, 아래에 여러 CPU가 배치되어 있다.

## Page 16
Multithreading Models

- User threads
  - Thread library contains code for creating and destroying threads, for passing message and data between threads, for scheduling thread execution and for saving and restoring thread contexts.
- Advantages
  - Thread switching does not require kernel mode privileges.
  - User threads can run on any operating system.
  - User threads are fast to create and manage.
- Disadvantages
  - The entire process is blocked if one user thread performs blocking operation.
  - Multithreaded application cannot take advantage of multiprocessing.

## Page 17
Multithreading Models

- Kernel threads
  - Supported and managed directly by the operating system
- Advantages
  - Multiple threads of the same process can be scheduled on different processors in kernel threads.
  - If one thread in a process is blocked, the kernel can schedule another thread of the same process.
- Disadvantages
  - A mode switch to kernel mode is required to transfer control from one thread to another in a process.
  - Thread operations are hundreds of times slower compared to user threads.

## Page 18
Multithreading Models

- Many-to-One Model
  - Maps many user-level threads to one kernel thread
  - Because only one thread can access the kernel at a time, multiple threads are unable to run in parallel on multicore systems
  - Examples:
    - Solaris Green Threads
  - Very few systems continue to use the model because of its inability to take advantage of multiple processing cores.

[이미지]
여러 사용자 스레드가 하나의 커널 스레드로 연결되는 many-to-one 모델 도식. 사용자 공간과 커널 공간이 구분되어 있다.

## Page 19
Multithreading Models

- One-to-One Model
  - Maps each user thread to a kernel thread
  - It provides more concurrency than the many-to-one model
  - To run in parallel on multiprocessors
  - The only drawback to this model is that creating a user thread requires creating the corresponding kernel thread, and a large number of kernel threads may burden the performance of a system.
  - Examples
    - Family of Windows OS
    - Linux

[이미지]
각 사용자 스레드가 대응하는 커널 스레드로 연결되는 one-to-one 모델 도식. 사용자 공간과 커널 공간이 나뉘어 있다.

## Page 20
Multithreading Models

- Many-to-Many Model
  - Multiplexes many user-level threads to a smaller or equal number of kernel threads
  - The number of kernel threads may be specific to either a particular application or a particular machine.

[이미지]
다수의 사용자 스레드가 제한된 수의 커널 스레드로 매핑되는 many-to-many 모델 도식. 사용자 공간과 커널 공간 사이에 다중 연결이 표현되어 있다.

# Pages 21-22

## Page 21
Multithreading Models

- Many-to-Many Model
  - Shortcomings of other models
    - Whereas the many-to-one model allows the developer to create as many user threads as she wishes, it does not result in parallelism, because the kernel can schedule only one thread at a time.
    - The one-to-one model allows greater concurrency, but the developer has to be careful not to create too many threads within an application
  - The many-to-many model suffers from neither of these shortcomings:
    - Developers can create as many user threads as necessary, and the corresponding kernel threads can run in parallel on a multiprocessor.
    - Also, when a thread performs a blocking system call, the kernel can schedule another thread for execution.

## Page 22
Multithreading Models

- Two-level Model
  - Multiplexes many user-level threads to a smaller or equal number of kernel threads but also allows a user-level thread to be bound to a kernel thread
  - Example
    - Solaris 8 and earlier

[이미지]
사용자 스레드와 커널 스레드가 연결된 two-level model 도식

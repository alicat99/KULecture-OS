# 10th_Chapter 1

# Pages 1-10

## Page 1
KOREA UNIVERSITY

Operating Systems (10th Ed., by A. Silberschatz)

Chapter 1 Introduction

Heonchang Yu
Distributed and Cloud Computing Lab.

## Page 2
Contents

- What Operating Systems Do
- Computer-System Organization
- Computer-System Architecture
- Operating-System Structure
- Operating-System Operations
- Process Management
- Memory Management
- Storage Management
- Protection and Security
- Kernel Data Structures
- Computing Environments
- Open-Source Operating Systems

## Page 3
Objectives

- To describe the basic organization of computer systems
- To provide a grand tour of the major components of operating systems
- To give an overview of the many types of computing environments
- To explore several open-source operating systems

## Page 4
What Operating Systems Do?

- A program that acts as an intermediary between the computer user and the computer hardware.
- Operating system goals:
  - Execute user programs and make solving user problems easier.
  - Make the computer system convenient to use.
  - Use the computer hardware in an efficient manner.

## Page 5
What Operating Systems Do?

- Computer system can be divided into four components
  - Hardware - provides basic computing resources
    - CPU, memory, I/O devices
  - Operating system
    - Controls and coordinates use of hardware among various applications and users
  - Application programs - define the ways in which the system resources are used to solve the computing problems of the users
    - Word processors, compilers, web browsers, database systems, video games
  - Users
    - People, machines, other computers

## Page 6
What Operating Systems Do?

[이미지]
사용자, 시스템 및 응용 프로그램, 운영체제, 컴퓨터 하드웨어의 계층 구조를 보여주는 도식. 여러 사용자와 컴파일러, 어셈블러, 텍스트 에디터, 데이터베이스 시스템이 운영체제와 하드웨어 위에 배치되어 있다.

## Page 7
What Operating Systems Do?

- OS is a resource allocator
  - Manages all resources
  - Decides between conflicting requests for efficient and fair resource use
- OS is a control program
  - Controls execution of programs to prevent errors and improper use of the computer

## Page 8
Operating System Definition

- No universally accepted definition
- It includes everything a vendor ships when you order “the operating system”.
  - But varies wildly
- The one program running at all times on the computer - usually is called the kernel.
- Along with the kernel, there are two other types of programs: system programs, which are associated with the operating system but are not part of the kernel, and application programs, which include all programs not associated with the operation of the system.

## Page 9
Computer System Organization

- Computer-system operation
  - One or more CPUs, device controllers connect through common bus providing access to shared memory
  - Concurrent execution of CPUs and devices competing for memory cycles

[이미지]
CPU, 디스크 컨트롤러, USB 컨트롤러, 그래픽 어댑터와 메모리가 공통 버스로 연결된 컴퓨터 시스템 구성도. 디스크, 마우스, 키보드, 프린터, 모니터가 각 컨트롤러에 연결되어 있다.

## Page 10
Computer Startup

- bootstrap program is loaded at power-up or reboot
  - Typically stored in ROM or EEPROM, generally known as firmware
  - Initializes all aspects of system
  - Loads operating system kernel and starts execution

# Pages 11-20

## Page 11
Computer-System Operation

- I/O devices and the CPU can execute concurrently.
- Each device controller is in charge of a particular device type.
- Each device controller has a local buffer.
- CPU moves data from/to main memory to/from local buffers
- I/O is from the device to local buffer of controller.
- Device controller informs CPU that it has finished its operation by causing an interrupt.

## Page 12
Common Functions of Interrupts

• When the CPU is interrupted, it stops what it is doing and immediately transfers execution to a fixed location. (the starting address where the service routine for the interrupt is located)
• On completion, the CPU resumes the interrupted computation.
• Interrupt transfers control to the interrupt service routine.
• Interrupt architecture must save the address of the interrupted instruction.
• After the interrupt is serviced, the saved return address is loaded into the program counter, and the interrupted computation resumes as though the interrupt had not occurred.
• A trap or exception is a software-generated interrupt caused either by an error or a user request.
• An operating system is interrupt driven.

## Page 13
Interrupt Timeline

[이미지]
CPU와 I/O 장치의 상태가 시간에 따라 바뀌는 타임라인 다이어그램.
I/O 요청, 전송 완료, CPU의 I/O interrupt processing 구간이 표시되어 있다.

## Page 14
Interrupt Timeline

[이미지]
단일 프로그램의 출력 작업에 대한 인터럽트 타임라인 그림.
CPU의 user program과 I/O interrupt processing, I/O device의 idle/transferring 상태,
그리고 I/O request, transfer done, interrupt signaled, interrupt handled가 순서대로 나타난다.

Figure 1.3 Interrupt timeline for a single program doing output.

## Page 15
Interrupt-driven I/O cycle

[이미지]
CPU와 I/O controller 사이의 인터럽트 기반 I/O 동작 순서를 보여주는 흐름도.
device driver initiates I/O, initiates I/O, interrupt 발생, interrupt handler 처리,
그리고 interrupted task 재개 단계가 번호로 표시되어 있다.

Figure 1.4 Interrupt-driven I/O cycle.

## Page 16
Storage Structure

- Main memory – only large storage media that the CPU can access directly.
- Secondary storage – extension of main memory that provides large nonvolatile storage capacity.
- Hard disks – rigid metal or glass platters covered with magnetic recording material
• Disk surface is logically divided into tracks, which are subdivided into sectors.
• The disk controller determines the logical interaction between the device and the computer.
- Solid-state disks – faster than hard disks, nonvolatile
• Various technologies
• Becoming more popular

## Page 17
Storage Definitions and Notation Review

The basic unit of computer storage is the bit. A bit can contain one of two values, 0 and 1. All other storage in a computer is based on collections of bits. Given enough bits, it is amazing how many things a computer can represent: numbers, letters, images, movies, sounds, documents, and programs, to name a few. A byte is 8 bits, and on most computers it is the smallest convenient chunk of storage. For example, most computers don’t have an instruction to move a bit but do have one to move a byte. A less common term is word, which is a given computer architecture’s native unit of data. A word is made up of one or more bytes. For example, a computer that has 64-bit registers and 64-bit memory addressing typically has 64-bit (8-byte) words. A computer executes many operations in its native word size rather than a byte at a time.

Computer storage, along with most computer throughput, is generally measured and manipulated in bytes and collections of bytes.
A kilobyte, or KB, is 1,024 bytes
a megabyte, or MB, is 1,0242 bytes
a gigabyte, or GB, is 1,0243 bytes
a terabyte, or TB, is 1,0244 bytes
a petabyte, or PB, is 1,0245 bytes

Computer manufacturers often round off these numbers and say that a megabyte is 1 million bytes and a gigabyte is 1 billion bytes. Networking measurements are an exception to this general rule; they are given in bits (because networks move data a bit at a time).

## Page 18
Storage Hierarchy

- Storage systems organized in hierarchy.
• Speed
• Cost
• Volatility
- Caching – copying information into faster storage system; main memory can be viewed as a last cache for secondary storage.

## Page 19
Storage-Device Hierarchy

[이미지]
저장장치 계층 구조를 나타내는 다이어그램.
registers, cache, main memory, nonvolatile memory, hard-disk drives, optical disk, magnetic tapes가
위아래로 배치되고, 용량과 접근 속도는 반비례 관계로 표시된다.

Figure 1.6 Storage-device hierarchy.

## Page 20
I/O Structure

- A general-purpose computer system consists of CPUs and multiple device controllers that are connected through a common bus.
• Each device controller is in charge of a specific type of device.
• A device controller maintains some local buffer storage and a set of special-purpose registers.
- Operating systems have a device driver for each device controller.
• This device driver understands the device controller and presents a uniform interface to the device to the rest of the operating system.

# Pages 21-30

## Page 21
# I/O Structure

- After I/O starts, control returns to user program only upon I/O completion.
- Wait instruction idles the CPU until the next interrupt
- Wait loop (contention for memory access).
- At most one I/O request is outstanding at a time, no simultaneous I/O processing.
- After I/O starts, control returns to user program without waiting for I/O completion.
- `System call` - request to the operating system to allow user to wait for I/O completion.
- `Device-status table` contains entry for each I/O device indicating its type, address, and state.
- Operating system indexes into I/O device table to determine device status and to modify table entry to include interrupt.

## Page 22
# Two I/O Methods

[이미지]
동기식(synchronous)과 비동기식(asynchronous) I/O 흐름을 비교하는 다이어그램이다.

Synchronous

Asynchronous

## Page 23
# Device-Status Table

[이미지]
장치 상태 테이블과 I/O 요청이 연결되는 과정을 보여주는 다이어그램이다.

## Page 24
# Computer-System Architecture

- Single-Processor Systems
  - On a single-processor system, there is one main CPU capable of executing a general-purpose instruction set, including instructions from user processes.
- Multiprocessor Systems
  - Parallel systems or tightly coupled systems
  - Advantages
    - Increased throughput - more work done in less time
    - Economy of scale - cost less than equivalent multiple single-processor systems
    - Increased reliability - the failure of one processor will not halt the system cf.) fault tolerance
  - Asymmetric multiprocessing
    - A master processor controls the system
    - The master processor schedules and allocates work to the slave processors
  - Symmetric multiprocessing (SMP)
    - All processors are peers; no master-slave relationship

## Page 25
# Symmetric Multiprocessing Architecture

[이미지]
공유 메모리 구조의 SMP와 듀얼 코어 구조를 비교하는 그림이다.

## Page 26
# NUMA (non-uniform memory access)

- Once we add too many CPUs, contention for the system bus becomes a bottleneck and performance begins to degrade.
- An alternative approach is instead to provide each CPU with its own local memory that is accessed via a small, fast local bus.
- NUMA(non-uniform memory access) - The CPUs are connected by a shared system interconnect, so that all CPUs share one physical address space.

## Page 27
# NUMA (non-uniform memory access)

- The advantage is that, when a CPU accesses its local memory, not only is it fast, but there is also no contention over the system interconnect.
- A drawback is increased latency when a CPU must access remote memory across the system interconnect.
- CPU0 cannot access the local memory of CPU3 as quickly as it can access its own local memory, slowing down performance.

[이미지]
CPU와 메모리가 분산 연결된 NUMA 구조를 보여주는 다이어그램이다.

## Page 28
# Clustered Systems

- Like multiprocessor systems, but multiple systems working together
  - Usually sharing storage via a storage-area network (SAN)
  - Provides a high-availability service which survives failures
    - Asymmetric clustering has one machine in hot-standby mode
    - Symmetric clustering has multiple nodes running applications, monitoring each other
  - Some clusters are for high-performance computing (HPC)
    - Applications must be written to use parallelization
  - Some have distributed lock manager (DLM) to avoid conflicting operations

## Page 29
# Clustered Systems

[이미지]
여러 컴퓨터가 SAN에 연결된 클러스터 구조를 보여주는 그림이다.

## Page 30
# Operating-System Structure

- Multiprogramming needed for efficiency
  - Single user cannot keep CPU and I/O devices busy at all times
  - Multiprogramming organizes jobs (code and data) so CPU always has one to execute
  - A subset of total jobs in system is kept in memory
  - One job selected and run via job scheduling
  - When it has to wait (for I/O for example), OS switches to another job
- Timesharing (multitasking) is logical extension in which CPU switches jobs so frequently that users can interact with each job while it is running, creating interactive computing
  - Response time should be < 1 second
  - Each user has at least one program executing in memory => process
  - If several jobs ready to run at the same time => CPU scheduling
  - If processes don't fit in memory, swapping moves them in and out to run
  - Virtual memory allows execution of processes not completely in memory

# Pages 31-40

## Page 31
Memory Layout for Multiprogrammed System

[이미지]
다중 프로그래밍 시스템의 메모리 배치도. 상단에 운영체제가 있고, 아래로 job 1, job 2, job 3, job 4가 순서대로 배치되어 있으며 주소 0부터 512M까지 표시된다.

## Page 32
Operating-System Operations

- Modern operating systems are Interrupt driven.
- Software error or request creates exception or trap
  - Division by zero, request for operating system service
- Other process problems include infinite loop, processes modifying each other or the operating system
- Dual-mode operation allows OS to protect itself and other system components
  - User mode and kernel mode
  - Mode bit provided by hardware
    - Provides ability to distinguish when system is running user code or kernel code
    - Some instructions designated as privileged, only executable in kernel mode
    - System call changes mode to kernel, return from call resets it to user

## Page 33
Transition from User to Kernel Mode

- Timer to prevent infinite loop / process hogging resources
  - Set to interrupt the computer after a specified period
  - Operating system decrements counter
  - When the counter reaches 0, an interrupt occurs.
  - If the time interrupts, control transfers automatically to OS, which may treat the interrupt as a fatal error or may give the program more time.

[이미지]
사용자 모드와 커널 모드 사이의 전환을 보여주는 도식. 사용자가 시스템 호출을 하면 trap으로 커널 모드로 전환되고, 시스템 호출 실행 후 return으로 사용자 모드로 돌아간다.

## Page 34
Process Management

- A process is a program in execution. It is a unit of work within the system. Program is a passive entity, process is an active entity.
- Process needs resources to accomplish its task
  - CPU, memory, I/O, files
  - Initialization data
- Process termination requires reclaim of any reusable resources
- Single-threaded process has one program counter specifying location of next instruction to execute
  - Process executes instructions sequentially, one at a time, until completion
- Multi-threaded process has one program counter per thread
- Typically system has many processes, some user, some operating system running concurrently on one or more CPUs
  - Concurrency by multiplexing the CPUs among the processes / threads

## Page 35
Process Management Activities

- The operating system is responsible for the following activities in connection with process management:
  - Creating and deleting both user and system processes
  - Suspending and resuming processes
  - Providing mechanisms for process synchronization
  - Providing mechanisms for process communication
  - Providing mechanisms for deadlock handling

## Page 36
Memory Management

- To execute a program all (or part) of the instructions must be in memory
- All (or part) of the data that is needed by the program must be in memory
- Memory management determines what is in memory and when
  - Improving both the utilization of the CPU and the speed of the computer’s response to its users
- Memory management activities
  - Keeping track of which parts of memory are currently being used and by whom
  - Deciding which processes (or parts thereof) and data to move into and out of memory
  - Allocating and deallocating memory space as needed

## Page 37
Storage Management

- OS provides uniform, logical view of information storage
  - Abstracts physical properties to logical storage unit - file
  - Each medium is controlled by device (i.e., disk drive, tape drive)
    - Varying properties include access speed, capacity, data-transfer rate, access method (sequential or random)
- File-System management
  - Files usually organized into directories
  - Access control on most systems to determine who can access what
  - OS activities include
    - Creating and deleting files and directories
    - Primitives to manipulate files and directories
    - Mapping files onto secondary storage
    - Backup files onto stable (non-volatile) storage media

## Page 38
Mass-Storage Management

- Usually disks used to store data that does not fit in main memory or data that must be kept for a “long” period of time.
- Proper management is of central importance
- Entire speed of computer operation hinges on disk subsystem and its algorithms
- OS activities
  - Free-space management
  - Storage allocation
  - Disk scheduling
- Some storage need not be fast
  - Tertiary storage includes optical storage, magnetic tape
  - Still must be managed
  - Varies between WORM (write-once, read-many-times) and RW (read-write)

## Page 39
Caching

- Important principle, performed at many levels in a computer
  (in hardware, operating system, software)
- Information in use copied from slower to faster storage temporarily
- Faster storage (cache) checked first to determine if information is there
  - If it is, information used directly from the cache (fast)
  - If not, data copied to cache and used there
- Cache smaller than storage being cached
  - Cache management is an important design problem
  - Cache size and replacement policy

## Page 40
Performance of Various Levels of Storage

- Movement between levels of storage hierarchy can be explicit or implicit.

[이미지]
저장 장치 계층의 성능 비교 표. 레벨 1~5의 이름, 크기, 구현 기술, 접근 시간, 대역폭, 관리 주체, 하위 저장 장치를 비교한다.

# Pages 41-50

## Page 41
Migration of Integer A from Disk to Register

Multitasking environments must be careful to use most recent value, not matter where it is stored in the storage hierarchy

[이미지]
하드 디스크, 주기억장치, 캐시, 하드웨어 레지스터로 A 값이 이동하는 저장 계층도.

Multiprocessor environment must provide cache coherency in hardware such that all CPUs have the most recent value in their cache

Distributed environment situation even more complex

- Several copies of a datum can exist
- Various replicas may be accessed and updated concurrently.

## Page 42
I/O Systems

- One of the purposes of OS is to hide the peculiarities of specific hardware devices from the user.
- I/O subsystem consists of several components:
  - A memory-management component that includes buffering (storing data temporarily while it is being transferred), caching (storing parts of data in faster storage for performance), spooling (the overlapping of output of one job with input of other jobs)
  - A general device-driver interface
  - Drivers for specific hardware devices

## Page 43
Protection and Security

- Protection – any mechanism for controlling access of processes or users to resources defined by the OS
- Security – defense of the system against internal and external attacks
  - Huge range, including denial-of-service, worms, viruses, identity theft, theft of service
- Systems generally first distinguish among users, to determine who can do what
  - User identities (user IDs, security IDs) include name and associated number, one per user
  - User ID then associated with all files, processes of that user to determine access control
  - Group identifier (group ID) allows set of users to be defined and controls managed, then also associated with each process, file
  - Privilege escalation allows user to change to effective ID with more rights (to gain extra permissions for an activity)

## Page 44
Kernel Data Structures

- Many similar to standard programming data structures
- Singly linked list

[이미지]
단방향 연결 리스트의 노드들과 다음 노드로의 포인터 관계를 보여주는 도식.

- Doubly linked list

[이미지]
양방향 연결 리스트의 이전/다음 포인터 구조를 보여주는 도식.

- Circular linked list

[이미지]
마지막 노드가 처음 노드로 연결되는 원형 연결 리스트 도식.

## Page 45
Kernel Data Structures

- Tree
  - A data structure that can be used to represent data hierarchically
- Binary tree
  - A parent may have at most two children
- Binary search tree
  - left.child <= right.child
  - Search performance is O(n)
  - Balanced binary search tree is O(lg n)

[이미지]
이진 탐색 트리 예시로 17, 12, 35, 6, 14, 40, 38 노드가 계층적으로 배치된 그림.

## Page 46
Kernel Data Structures

- Hash function can create a hash map

[이미지]
key에 해시 함수를 적용해 해시 맵의 한 칸에 값을 저장하는 구조를 보여주는 그림.

- Bitmap – string of n binary digits representing the status of n items
- Linux data structures defined in include files <linux/list.h>, <linux/kfifo.h>, <linux/rbtree.h>

## Page 47
Computing Environments

- Traditional Computing
  - Stand-alone general purpose machines
  - But blurred as most systems interconnect with others (i.e., the Internet)
  - Portals provide web access to internal systems
  - Network computers (thin clients) are like Web terminals
  - Mobile computers interconnect via wireless networks
  - Networking becoming ubiquitous – even home systems use firewalls to protect home computers from Internet attacks

## Page 48
Computing Environments

- Mobile Computing
  - Handheld smartphones, tablets, etc
  - What is the functional difference between them and a “traditional” laptop?
  - Extra feature – more OS features (GPS, gyroscope)
  - Allows new types of apps like augmented reality
  - Use IEEE 802.11 wireless, or cellular data networks for connectivity
  - Leaders are Apple iOS and Google Android

## Page 49
Distributed Systems

- A distributed system is a collection of physically separate, possibly heterogeneous, computer systems that are networked to provide the users with access to the various resources that the system maintains.
- Distributed systems depend on networking for their functionality.
  - Local Area Network (LAN)
  - Wide Area Network (WAN)
  - Metropolitan Area Network (MAN)
  - Personal Area Network (PAN)
- Network operating system
  - An operating system that provides features such as file sharing across the network and that includes a communication scheme that allows different processes on different computers to exchange messages.

## Page 50
Client-Server Computing

Client-Server Computing

▪ Dumb terminals supplanted by smart PCs
▪ Many systems now servers, responding to requests generated by clients
  ▸ Compute-server provides an interface to client to request services (i.e. database)
  ▸ File-server provides interface for clients to store and retrieve files

[이미지]
서버가 네트워크를 통해 데스크톱, 노트북, 스마트폰 클라이언트와 연결되는 구조도.

# Pages 51-58

## Page 51
Peer-to-Peer Computing

- Another model of distributed system
- P2P does not distinguish clients and servers
- Instead all nodes are considered peers
- May each act as client, server or both
- Node must join P2P network
  - Registers its service with central lookup service on network, or
  - Broadcast request for service and respond to requests for service via discovery protocol
- Examples include Napster and Gnutella, Voice over IP (VoIP) such as Skype

[이미지]
여러 클라이언트 노드가 서로 직접 연결된 P2P 네트워크 구조도.

## Page 52
Computing Environments - Virtualization

- Allows operating systems to run applications within other Oses
  - Vast and growing industry
- Emulation used when source CPU type different from target type (i.e. PowerPC to Intel x86)
  - Generally slowest method
  - When computer language not compiled to native code - Interpretation
- Virtualization - OS natively compiled for CPU, running guest OSes also natively compiled
  - Consider VMware running WinXP guests, each running applications, all on native WinXP host OS
  - VMM provides virtualization services

## Page 53
Computing Environments - Virtualization

- Use cases involve laptops and desktops running multiple OSes for exploration or compatibility
  - Apple laptop running Mac OS X host, Windows as a guest
  - Developing apps for multiple OSes without having multiple systems
  - QA testing applications without having multiple systems
  - Executing and managing compute environments within data centers
- VMM can run natively, in which case they are also the host
  - There is no general purpose host then (VMware ESX and Citrix XenServer)

## Page 54
Computing Environments - Virtualization

[이미지]
단일 운영체제와 여러 가상 머신의 계층 구조를 비교한 도식. 왼쪽은 하나의 OS가 하드웨어 위에서 동작하고, 오른쪽은 VMM 위에 3개의 VM이 나뉘어 있는 구조.

Figure 1.16 A computer running (a) a single operating system and (b) three virtual machines.

## Page 55
Computing Environments - Cloud Computing

- Delivers computing, storage, even apps as a service across a network
- Logical extension of virtualization as based on virtualization
  - Amazon EC2 has thousands of servers, millions of VMs, petabytes of storage available across the Internet, pay based on usage
- Many types
  - Public cloud - available via Internet to anyone willing to pay
  - Private cloud - run by a company for the company’s own use
  - Hybrid cloud - includes both public and private cloud components
  - Software as a Service (SaaS) - one or more applications available via the Internet (i.e. word processor)
  - Platform as a Service (PaaS) - software stack ready for application use via the Internet (i.e a database server)
  - Infrastructure as a Service (IaaS) - servers or storage available over Internet (i.e. storage available for backup use)

## Page 56
Computing Environments - Cloud Computing

- Cloud compute environments composed of traditional OSes, plus VMMs, plus cloud management tools
  - Internet connectivity requires security like firewalls
  - Load balancers spread traffic across multiple applications

[이미지]
인터넷에서 방화벽과 로드 밸런서를 거쳐 클라우드의 가상 머신, 저장소, 관리 서비스로 연결되는 구조도.

## Page 57
Computing Environments - Real-Time Embedded Systems

- Real-time embedded systems most prevalent form of computers
  - Vary considerable, special purpose, limited purpose OS, real-time OS
  - Use expanding
- Many other special computing environments as well
  - Some have OSes, some perform tasks without an OS
- Real-time OS has well-defined fixed time constraints
  - Processing must be done within constraint
  - Correct operation only if constraints met

## Page 58
Open-Source Operating Systems

- Operating systems made available in source-code format rather than just binary closed-source
- Counter to the copy protection and Digital Rights Management (DRM) movement
- Started by Free Software Foundation (FSF), which has "copyleft" GNU Public License (GPL)
- Examples include GNU/Linux and BSD UNIX (including core of Mac OS X), and many more
- Can use VMM like VMware Player (Free on Windows), Virtualbox (open source and free on many platforms - http://www.virtualbox.com)
  - Use to run guest operating systems for exploration

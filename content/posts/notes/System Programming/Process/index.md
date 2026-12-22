---
title: SPFall2026 - Process
description: ""
summary: ""
date: 2026-10-16
isCJKLanguage: true
categories: []
tags:
  - 筆記
draft: false
---
## What is Process?

Process 進程，是作業系統中用來管理工作的單位之一，可以把他想成一個國家中的個人，而 Kernel 就是國家的管理機構，實際上 Kernel 也是進程。與 Process 相比，Program 則是指存在硬碟上的執行檔，把 Program 載入記憶體並執行機器碼就叫 Process，所以 Process 是 Program 的實例（instance）。

系統為了管理 Process ，會給每個 Process 指派一個唯一的 ID（簡稱 PID），除此之外 Process 還會有自己的 Program Counter、State、Memory Layout、File Descriptor Table 等等，這些都存在一個叫做 Process Control Block （簡稱 PCB）的結構之中。 Linux 中定義的 PCB 叫做 `task_struct` ，細節可以到 [/include/linux/sched.h](https://github.com/torvalds/linux/blob/master/include/linux/sched.h#L835) 看，是一個長達數百行的結構。

```c
struct task_struct {
    ...
    pid_t                 pid;           /* Task ID (Kernel 內部的任務標識符) */
    pid_t                 tgid;          /* Thread Group ID (User Space 看到的 POSIX PID) */
    struct task_struct __rcu *real_parent;/* 建立此進程的原始父進程 */
    struct task_struct __rcu *parent;     /* 目前接收終止狀態與訊號的父進程 (Orphan 時指向 PID 1) */
    struct list_head      children;      /* 子進程鏈表頭 (指向自己創立的所有子進程) */
    struct list_head      sibling;       /* 兄弟節點 (將自己掛載於父進程的 children 鏈表中) */

    unsigned int          __state;       /* 進程狀態 (TASK_RUNNING, TASK_INTERRUPTIBLE, EXIT_ZOMBIE 等) */
    int                   prio;          /* 動態優先權 (排程器計算 CPU 資源分配與 Context Switch 的依據) */
    int                   static_prio;   /* 靜態優先權 (基於 nice 值計算) */
    unsigned int          policy;        /* 排程策略 (如 SCHED_NORMAL, SCHED_FIFO, SCHED_RR) */

    struct mm_struct     *mm;            /* 虛擬記憶體描述符 (包含 text, data, heap, stack 與 page table) */
    struct mm_struct     *active_mm;     /* 實際使用的虛擬記憶體空間 (Kernel Thread 借用其他進程的 mm) */

    struct files_struct  *files;         /* 檔案描述符表 (File Descriptor Table，包含 stdin/stdout/stderr 陣列) */
    struct fs_struct     *fs;            /* 檔案系統環境 (包含當前工作目錄 pwd 與根目錄 root) */

    const struct cred __rcu *cred;       /* 安全憑證 (包含 Real/Effective/Saved UID 及 GID) */

    struct signal_struct *signal;        /* 共享信號描述符 (同一個進程內所有 thread 共享) */
    sigset_t              blocked;       /* 被遮罩/阻塞的信號集合 (Signal Mask) */
    sigset_t              pending;       /* 已發送但尚未處理的懸掛信號集合 */
    ...
};
```

Unix 提供了 `getpid` 來獲得當前 PID、`getppid` 來獲得父進程的 PID：
```c
#include <unistd.h>
// Return: process ID of calling process
pid_t getpid(void);
// Return: the parent process ID of calling process
pid_t getppid(void);
```

一些有關進程的身份組的 syscall：
```c
uid_t getuid(void); // return the real uid 
uid_t geteuid(void); // return the effective uid
gid_t getgid(void); // return the real gid
gid_t getegid(void); // return the effective gid
```

## Process Lifecycle

前面提到 Process 會有執行狀態，分別是 New、Ready、Running、Waiting、Terminated：
- New：The process is being created
- Running：The program is executed on a CPU
- Waiting：The process is waiting for some events to occur
- Ready：The process is waiting to be assigned to a CPU
- Terminated：The process has finished execution

從 Running -> Ready 或 Ready -> Running，在 CPU 上執行、等待發配給 CPU 的過程就叫做 Context Switching。舉例來說， Process A 執行一段時間後， Kernel 會把他的狀態存到 Process 1 的 PCB，接著從 Process B 的 PCB 中取出 Process B 的狀態，接著執行一段時間後再換人。

![](context-switching.png)
來源：SP2026Fall sp07-proc-control.pdf

---
### `exec` & `fork`

假設我們正在撰寫一個 C 程式，希望它能夠執行 Linux 中的 `ls` 命令，列出目前目錄的檔案。最直覺的想法，可能是直接在程式中像在 shell 中呼叫 `ls` 一樣。事實上，Linux 確實提供了這樣的機制，也就是 `exec` 函式家族：

```c
#include <unistd.h>
// All return -1 on error; no return on success
int execl(const char *pathname, const char *arg0, … /* (char *)0 */ );
int execv(const char *pathname, char *const argv[]);
int execle(const char *pathname, const char *arg0, … /* (char *)0, char *const envp[] */ );
int execve(const char *pathname, char *const argv[], char *const envp[]);
int execlp(const char *filename, const char *arg0, … /* (char *)0 */ );
int execvp(const char *filename, char *const argv[]);
int execvpe(const char *file, char *const argv[], char *const envp[]);
```

`exec` 函式家族的功能是以指定的 Program 取代目前進程，然後分配新的記憶體、暫存器等，但是進程本身的 PID 與父進程不會變，就像是把進程的外包裝留著，換掉內部的東西。
這些函式的功能大同小異，差別主要在於參數的傳遞方式，以及如何指定環境變數與搜尋執行檔。可以透過函式名稱中的字母來記憶：
- `l`：個別傳入參數
- `v`：以陣列傳入參數，注意最後一個參數後必須加上 `NULL`
- `p`：支援透過 PATH 搜尋執行檔（不用指定 `/bin/ls` 這類完整路徑），並將全域環境變數加入新程式的環境變數
- `e`：可以指定新程式的環境變數
比較常用的有 `execve` 與 `execvp`。

環境變數只是一堆字串，如 `{"A=1", "B=2", ...}` ，可以用 `getenv("VARIABLE_NAME")` 找出 `VARIABLE_NAME` 的值：
```c
#include <stdlib.h>
char* NAME = getenv("NAME");
if (NAME != NULL) printf("my name is %s\n", NAME);
```

舉例來說，讓程式執行 `ls`：
```c
int main() {
    printf("Before execvp\n");
    char *args[] = {"ls", "-l", NULL};
    execvp("ls", args);
    printf("After execvp\n");
    return 1;
}
```
輸出：
```
$ gcc myls.c && ./a.out
Before execvp
total 20
-rwxrwxr-x 1 admin admin 16048 Oct 24 22:27 a.out
-rw-rw-r-- 1 admin admin   154 Oct 24 22:27 myls.c
```

因為`execvp()` 成功時，會以新的 Program 取代目前進程，所以 `After execvp` 並不會被輸出。雖然說原進程大部分的屬性都會消失，但是有些屬性，如未設定 `FD_CLOEXEC` 標籤的 FD 還會繼續保留。如果沒使用帶有 `e` 的 `exec` ，那麼環境變數也會保留。注意如果執行的是帶有 `setuid/gid` 的 Program，那麼進程的 Effective UID/GID 也會改變。

`exec` 後會保留的東西：

| 屬性                        | 是否保留                                           |
| ------------------------- | ---------------------------------------------- |
| PID                       | Yes                                            |
| Effective ID              | Yes, unless suid/sgid is set on the executable |
| Real ID                   | Yes                                            |
| Address Space             | No                                             |
| Open FDs                  | Yes, unless `F_CLOEXEC` is set                 |
| Current Working Directory | Yes                                            |
| Environment Vars          | Yes, unless `e` is part of `exec`.             |
| POSIX File Locks          | Yes                                            |

`exec` 詳細的用法，以下程式都執行 `ls -l`：
```c
char *argv[] = {"ls", "-l", NULL};
char *envp[] = {"YEAR=2026", "COURSE=SystemProgramming", "SEMESTER=Fall", NULL};

execl("/bin/ls", "ls", "-l", NULL);
execlp("ls", "ls", "-l", NULL);
execl("/bin/ls", "ls", "-l", NULL, envp);
execv("/bin/ls", argv);
execvp("ls", argv);
execve("/bin/ls", argv, envp);
```

---

用 `exec` 並不能真的創造一個新進程，所以 `fork` 就來了，非遲但到。
當一個行程呼叫 `fork()` 時，系統會建立一個新的進程，稱為子進程（child process）；呼叫 `fork()` 的原始進程則稱為父進程（parent process）。在一般情況下，父進程與子進程會從 `fork()` 呼叫之後繼續執行。

```c
#include <unistd.h>  
// returns: 0 if in the child, process ID of child if in the parent, -1 on error 
pid_t fork(void);
```
呼叫 `fork` 後，系統會把父進程的狀態複製給子進程（乾一直打成紫禁城）。此時需要透過 `fork` 的回傳值分辨目前執行的身份是 parent 還是 child。如果 `fork` 回傳大於 0 的值表示在 parent，回傳 0 表示在 child。
`fork` 會失敗的原因通常是目前進程數量達到 Kernel 上限（4194304個），或每個使用者能擁有的進程數量達到上限（47812個）。

舉例來說：
```c
int main() {
    if (fork() == 0) { // fork 後 child 會從判斷回傳值開始
        printf("Hello from child\n");
    } else {
        printf("Hello from parent\n");
    }
    return 0;
}
```
輸出：
```
$ gcc fork.c && ./a.out
Hello from parent
Hello from child
```

子進程與父進程的不同之處在於， `fork` 後的那一刻他們都有相同的 Memory Layout、Program Counter、Call Stack、File Descriptor Table、Environment Variables、Effective UID/GID 等等，這種情況叫做子進程「繼承」父進程的狀態（Inheritance）。

當然還是有些東西不會繼承，如：Threads、POSIX File Locks（用 `fcntl` 設定的鎖）、Nonblocking IO Tasks 等。

除此之外，他們也不會共用記憶體空間，舉例來說：
```c
int main() {
    int x = 114514;
    if (fork() == 0) {
        x = 1919810;
        printf("child: x = %d\n", x);
    } else {
        printf("parent: x = %d\n", x);
    }
    return 0;
}
```
輸出：
```c
parent: x = 114514
child: x = 1919810
```

不論 child 如何更改 `x`， parent 所讀到的還會是原本的值。因此，變數 `x` 會被複製一份到 child 的記憶體中， Linux 為了節省系統開銷，採用了 Copy-On-Write 機制，只有當資料真的需要被修改時，才建立一份獨立的副本，它讓作業系統不必在建立 child process 時，立刻複製 parent process 的所有記憶體內容。

在 `fork` 完成後，此時 parent 和 child 的虛擬記憶體會對應到同一個記憶體分頁，此時這個分頁會被設為唯讀，讓兩者暫時無法直接修改這個共用頁面。假設 child 要寫入時，就會觸發頁面錯誤（Page Fault），說明出了某些問題。
在系統確認完這次是一個合法的寫入後，就會配置一個新的實體記憶體頁面，並將 child 的虛擬記憶體映射改成指向新頁面，然後將兩邊的頁面都設為可寫入。

`fork` 的常用場景：
- 父進程與子進程同時執行不同部份的程式，常用在 server
- 程式想要執行其他 Program 時，搭配與 `exec` 使用，如 shell

因為 CPU 會作排程，所以無法確定 parent 或 child 哪個先執行，所以最好的辦法，就是在父子進程間實作同步機制，給你做一個 Sleep 或 Pipe…。

`fork` 後是否繼承表：

| Item                                                       | Inherited?                    | Reason                                                               |
| ---------------------------------------------------------- | ----------------------------- | -------------------------------------------------------------------- |
| Global variables                                           | Yes                           | Part of the process's memory                                         |
| Local variables                                            | Yes                           | Part of the process's memory                                         |
| Heap memory                                                | Yes                           | Part of the process's memory                                         |
| Environment variables                                      | Yes                           | Represented in the process's memory                                  |
| File descriptors                                           | Yes                           | The child receives copies of the descriptor table entries            |
| Current working directory                                  | Yes                           | The child inherits the directory state                               |
| Signal mask                                                | Yes                           | Explicitly inherited                                                 |
| Pending signals                                            | No                            | The child's pending-signal set starts empty                          |
| PID                                                        | No                            | The child receives a new PID                                         |
| Parent PID                                                 | Different                     | The child's PPID identifies its parent                               |
| POSIX process-associated record locks (`fcntl`, `F_SETLK`) | No                            | Explicitly excluded from inheritance                                 |
| `flock()` locks on Linux                                   | Shared                        | Parent and child descriptors refer to the same open file description |
| Threads                                                    | No, except the calling thread | Only the thread that called `fork()` exists in the child             |

---

與 `fork` 很像的是 `vfork`：

```c
#include <unistd.h>
// returns: 0 in child, process ID of child in parent, -1 on error
pid_t vfork(void);
```
`fork` 讓父、子進程擁有各自的記憶體空間；`vfork` 則暫時讓子進程在父進程的位址空間中執行，並暫停父進程，直到子進程呼叫 `exec` 系列函式或 `_exit`。
`vfork` 的設計目的，是讓子進程可以快速呼叫 `exec` 執行另一個程式，免去了複製父進程程式碼、記憶體的開銷。不過，現在 `fork` 通常已實裝 COW 機制，因此 `vfork()` 的效能優勢不像早期那麼重要。

舉例：
```c
pid_t pid = vfork(); // 父進程卡在這
if (pid == 0) {
    execve(path, argv, envp);
    _exit(127);
}
// 等 _exit 後父進程繼續執行_
```

如果子進程沒有呼叫 `exec/_exit` ，或者修改父進程變數、呼叫函式，皆屬於未定義行為（Undefined Behavior），無法預期什麼會發生。

舉例：
```c
int x = 10;
pid_t pid = vfork();
if (pid == 0) {
    x = 20;
    _exit(0);
}
```

注意應該呼叫 `_exit` 來結束，不應該呼叫 `exit` 或 `return 0`，這些方式會清除 `atexit` 註冊的函式導致父進程結束的行為改變，即將介紹 `_exit` 。
因為 `vfork` 預設使用者大概會呼叫 `exec` ，所以可以省去先複製父進程 Program 再切換到 `exec` 的 Program 的開銷。可以說 `vfork` 的限制比 `fork` 多，且現在 `fork` 也優化了，一般情況下不建議用。

---
### `exit`

```c
#include <stdlib.h> (specified in ISO C)
void exit(int status);
void _Exit(int status);
#include <unistd.h> (specified in POSIX.1)
void _exit(int status);
```
`exit` 用來*正常*結束進程，也就是說會釋放資源，而 `_exit/_Exit` 不會。`status` 是結束狀態，常看到的 `return 0` 就是結束狀態 `0`，非零值代表不正常結束（執行錯誤等等），需要使用者自行解讀回傳值。

| 行為                  | `exit()` | `_Exit()`    | `_exit()`    |
| ------------------- | -------- | ------------ | ------------ |
| 定義標準                | ISO C    | ISO C（C99 起） | POSIX        |
| 執行 `atexit()` 註冊的函式 | 是        | 否            | 否            |
| 刷新 `stdio` 緩衝區      | 是        | 否            | 否            |
| 關閉 `stdio` streams  | 是        | 不執行標準 I/O 清理 | 不執行標準 I/O 清理 |
| 關閉進程的檔案描述符          | 是，經由終止程序 | 是，經由終止程序     | 是            |
| 終止進程                | 是        | 是            | 是            |

![](exit-detail.png)
來源：SP2026Fall sp08-proc-control.pdf

```c
#include <stdlib.h>
// Returns 0 if OK, nonzero on error
int atexit(void (*func)(void));
```
註冊一個函式 `func`，然後該函式會在 `exit()` 執行時執行。父進程註冊的 `atexit` 函式 `fork` 後會被繼承。

舉例：
```c
static void exit_handler(void) {
    printf("All tasks done... Leaving...\n");
}
int main(void) {
	atexit(exit_handler);
	printf("Doing some tasks here...\n");
	return 0;
}
```
輸出：
```
$ gcc exit.c && ./a.out
Doing some tasks here...
All tasks done... Leaving...
```

如果註冊了多個 `exit_handler`：
```c
static void exit_handler1(void) {
    printf("Exit 1\n");
}
static void exit_handler2(void) {
    printf("Exit 2\n");
}
int main(void) {
	atexit(exit_handler1);
	atexit(exit_handler2);
	printf("Doing some tasks here...\n");
	return 0;
}
```
輸出：
```
Doing some tasks here...
Exit 2
Exit 1
```

是 `exit_handler2` 先執行，就像 stack 一樣先進後出。

---
### `wait`

```c
#include <sys/wait.h>
// Both return: process ID if OK, 0, or -1 on error
pid_t wait(int *statloc);
pid_t waitpid(int pid, int *statloc, int options);
```
- `wait` 用於等待**任一**子進程發生狀態改變，回傳改變後的狀態
- `waitpid` 用於等待**指定的**子進程發生狀態改變，回傳改變後的狀態，可傳入 `option` 參數
`statloc` 傳入 `NULL` 可以忽略 child 的狀態回傳值。注意這裡的「子進程」不包含孫子進程，只能是該 parent 的 direct child。

這裡的狀態改變是指以下任一發生：子進程終止（terminated）、子進程被信號暫停（stopped by signal）、暫停中的子進程被信號恢復（resumed by signal）。
在子進程狀態改變後， Kernel 會傳送 `SIGCHLD` 信號給 parent，預設是會忽略這個信號。

其中 `waitpid` 會根據傳入的 `pid` 改變行為：
- `pid == -1`：等待所有子進程
- `pid > 0` ：等待指定的子進程 `pid`
- `pid == 0`：等待所有與 parent 擁有相同 `group id` 的子進程
- `pid < -1`：等待所有 `group id == |pid|` 的子進程

`option` 可以是以下多個值 bitwise OR：
- `WNOHANG`：Don't wait if there's nothing to report.
- `WUNTRACED`：Also report stopped children.
- `WCONTINUED`：Also report resumed children.

POSIX.1 也定義了一些 macro 來判斷 status：
![](wait-status-ifmacro.png)

舉例：
```c
int main() {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
    } else if (pid == 0) {
        printf("do some heavy work here... ");
        sleep(2);
        printf("heavy work done.\n");
        return 123;
    } else {
        int stat;
        if (wait(&stat) != pid) perror("wait");
        if (WIFEXITED(stat)) {
            printf("child returned %d.\n", WEXITSTATUS(stat));
        } else {
            printf("child terminated unexpectedly.\n");
        }
    }
    return 0;
}
```
輸出：
```
$ gcc wait.c && ./a.out
do some heavy work here... heavy work done.
child returned 123.
```

---
### Zombie Process & Orphan Process

child 執行完後，因為 `wait` 需要獲取 child 的終止資訊，所以系統會保留 `child` 的 PID 、狀態訊息等，並釋放 child 在執行時間的所有資源，之後 child 會留在系統的進程列表上，且不佔用任何 CPU 資源。在 `wait` 執行後，系統才會把 child 的資訊從進程列表上刪除。
也就是說，如果 parent 不執行 `wait` ，那麼 child 會一直留在進程列表上，佔用一個 PID 值，此時 child 稱為 **Zombie Process**。
因此，如果一個系統內的 Zombie Process 太多（那是挺多的），會導致程式無法創造新的進程。

可以用 `ps aux | grep 'Z'` 找出所有 Zombie Process：
```
$ ps aux | grep 'Z'
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
admin      18128  0.0  0.0   9316  2580 pts/0    S+   17:11   0:00 grep --color=auto Z
```

如果 child 還沒執行完，parent 就已經終止了，那麼 child 會失去它的 parent，此時 child 稱為 **Orphan Process**。接著系統會把 child 的 parent 設為 Init 這個 process， Init 會呼叫 `wait` 來正常回收 child，所以 child 不會變成 zombie process。
Init 是 Unix 系統啟動後，由核心建立的第一個進程，傳統上 PID 為 1， 它負責啟動並管理系統中的其他服務與進程。

如果 child 執行完了，parent 不呼叫 `wait`，且 parent 也結束了，此時 child 會變成 orphan process ，然後被 Init 回收，所以 child 不會變成 zombie process。

傳統上會利用 double fork 來建立 daemon，並避免 zombie process：
```c
pid_t pid = fork(); // parent -> child
if (pid < 0) perror("fork");
if (pid == 0) {
    pid_t daemon = fork(); // parent -> child -> grandchild
    if (daemon < 0) perror("daemon fork");
    if (daemon > 0) exit(0); // parent -> child(x) -> grandchild
    
    // daemon task here...
    exit(0);
}

if (waitpid(pid, NULL, 0) != pid) perror("waitpid"); // wait for child

// parent task continue...
exit(0);
```

此時 child 建立的 grandchild，也就是 daemon ，因為 child 結束了所以變成 orphan process，被 Init 接管後會自動呼叫 `wait` ，所以沒有 zombie process 的問題，而 parent 也可以繼續執行工作不需要被 `wait` 卡著。

現在 Linux 有 `systemd`（也就是 Init） 來管理 daemon 服務，所以不需要自己作 `fork`。

---
## Inter-Process Communication

Inter-Process Communication（簡稱 IPC），是用來專門給多個進程間互相溝通的通道，常用的 IPC 方式有：
- Pipes
- FIFOs
- Stream Pipes
- Message Queues
- Semaphores
- Shared Memory
- Sockets
- Streams

---
### Pipe

```c
#include <unistd.h>
// Returns 0 if OK, -1 on error
int pipe(int fd[2]);
```
呼叫 `pipe` 後，會在 Kernal Space 開一個 buffer，並開啟兩個 FD：`fd[0]` 與 `fd[1]`。
`fd[0]` 是讀取 buffer， `fd[1]` 是寫入的 buffer 用的，兩者的檔案類型都是 FIFO。
注意， Pipe 只能用在有相同祖先的進程之間，也就是說，Pipe 只能從父進程繼承過來使用。

因為只能從 `fd[0]` 讀取、`fd[1]` 寫入，所以也被叫做半雙向（half duplex）通道，形象化的稱為 Pipe，類比圖：
![](pipe-diagram.png)

在 `fork` 之後，因為 `fd[0]` 與 `fd[1]` 是 File Descriptor，所以會被複製。因此，在 child 中可以讀取 `fd[0]` 來存取 parent 在 `fd[1]` 寫入的訊息：
![](fork-pipe.png)
來源：SP2026Fall sp07-proc-control.pdf

因為 child 不會需要寫入訊息，所以可以把 `fd[1]` 關閉。而 parent 不需要讀取訊息，所以可以把 `fd[0]` 關閉。
因為此時 child 與 parent 複製 FD 後，兩者 `fd[0]` 與 `fd[1]` 雖然是相同數字，不過卻是兩個指標指向同一個 File Description，所以關閉其中一方的 FD 不會導致整個通道關閉：
![](fork-pipe-fd.png)

舉例：
```c
char msg[] = "hello from parent";
int main() {
    int fd[2];
    if (pipe(fd) < 0) perror("pipe");

    pid_t pid = fork();
    if (pid < 0) perror("fork");

    if (pid > 0) {
	    close(fd[0]);
	    write(fd[1], msg, sizeof(msg));
	    wait(NULL);
    } else {
        close(fd[1]);
        char buf[128];
        int n = read(fd[0], buf, sizeof(buf));
        printf("child received: %s\n", buf);
    }
}
```
輸出：
```
$ gcc pipe.c && ./a.out
child received: hello from parent
```

Pipe IO 操作的行為會根據有沒有另一端而有所不同：

| Reader/Writer     | `read` 結果          | `write` 結果                          |
| ----------------- | ------------------ | ----------------------------------- |
| 有 Reader 有 Writer | 有資料就讀，沒資料就阻塞       | 有空間就寫，空間滿時阻塞                        |
| 有 Reader 沒 Writer | 有資料就讀，沒資料回傳 0（EOF） | X                                   |
| 沒 Reader 有 Writer | X                  | 觸發 `SIGPIPE`，寫入進程異常中止，`errno=EPIPE` |
| 沒 Reader 沒 Writer | Pipe 關閉            | Pipe 關閉                             |

開啟 `O_NONBLOCK` 後行為也會改變：

| Reader/Writer     | `read` 結果          | `write` 結果            |
| ----------------- | ------------------ | --------------------- |
| 有 Reader 有 Writer | 沒資料回傳 `EAGAIN`     | 空間滿時可能 `EAGAIN` 或部份寫入 |
| 有 Reader 沒 Writer | 有資料就讀，沒資料回傳 0（EOF） | X                     |
| 沒 Reader 有 Writer | X                  | 觸發 `SIGPIPE`          |
| 沒 Reader 沒 Writer | Pipe 關閉            | Pipe 關閉               |

如果嘗試寫入超過 `PIPE_BUF` 大小的數據，那寫入的數據可能會跟其他寫入的數據混合（有空間時多筆寫入會競爭）；如果寫入的數據小於等於 `PIPE_BUF` ，那保證寫入的數據是一塊連在一起的（Atomic Operation）。

要避免數據混合，就要避免寫入超過 `PIPE_BUF` 大小的數據，或者將一串數據拆成兩個 Pipe 來傳輸，舉例：
```c
int command_pipe[2];
int data_pipe[2];
pipe(command_pipe);
pipe(data_pipe);

//ensure the data/cmd sent is < PIPE_BUF
void write_command(const char *cmd) {
    write(command_pipe[1], cmd, strlen(cmd));
}
void write_data(const void *data, size_t len) {
    write(data_pipe[1], data, len);
}
```

--- 
### FIFO

FIFO 其實就是有路徑的 Pipes（Named Pipes），與 Pipe 不同的是，FIFO 可以透過路徑存取：
```c
#include <sys/types.h>
#include <sys/stat.h>
// Returns 0 if OK, -1 on error
int mkfifo(const char *path, mode_t mode);
```
`path` 是 FIFO 的路徑，`mode` 是 FIFO 的檔案權限，`mode` 一定要包含 Read/Write。
FIFO 的好處是，他不只有相同祖先的進程可以使用，只要知道該 FIFO 路徑的進程都可以使用 `open/read/write` 來操作。
與 Pipe 一樣，FIFO 的 buffer 是存在 Kernel Space 的記憶體中，所以 FIFO 檔案實際上不儲存內容到硬碟。
FIFO 的其他行為與 Pipe 一樣：
- 如果目前 buffer 沒有東西可以讀取，那 `read(fd[0], ...)` 會卡著直到有人寫入 `fd[1]` 。相反地，如果 buffer 滿了（常數 `PIPE_BUF` 通常設為 4KB），`write(fd[1], ...)`  也會卡著直到有人讀取 `fd[0]`。可以設定 `O_NONBLOCK`。
- 如果 parent 與 child 都關閉 `fd[1]`，那嘗試讀取 `fd[0]` 會讀到 EOF；如果 parent 與 child 都關閉 `fd[0]`，那嘗試寫入 `fd[1]` 會導致 `SIGPIPE` 發生，寫入的進程異常終止。
- 如果嘗試寫入超過 `PIPE_BUF` 大小的數據，那寫入的數據可能會跟其他寫入的數據混合；如果寫入的數據小於等於 `PIPE_BUF` ，那保證寫入的數據是一塊連在一起的（Atomic Operation）。

比較特殊的是， 在使用 `open` 開啟 FIFO 時，讀取端會等待寫入端開啟、寫入端會等待讀取端開啟，同時，有沒有設定 `O_NONBLOCK` 也會有區別：

| 開啟方式                                 | 沒有對應的另一端時                     |
| ------------------------------------ | ----------------------------- |
| `open(FIFO, O_RDONLY)`               | 阻塞等待 Writer                   |
| `open(FIFO, O_WRONLY)`               | 阻塞等待 Reader                   |
| `open(FIFO, O_RDONLY \| O_NONBLOCK)` | 立即成功                          |
| `open(FIFO, O_WRONLY \| O_NONBLOCK)` | 立即失敗，回傳 `-1`， `errno = ENXIO` |

舉例：
```c
// writer
int main() {
    char fifo_path[] = "/tmp/my_fifo";
    char message[] = "Hello World!";
    mode_t fifo_mode = S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH;
    mkfifo(fifo_path, fifo_mode);
    printf("Waiting for a reader to join...\n");
    int fd = open(fifo_path, O_WRONLY);
    write(fd, message, sizeof(message));
    printf("Sent: %s\n", message);
    close(fd);
    return 0;
}
```

```c
// reader
int main() {
    char fifo_path[] = "/tmp/my_fifo";
    char buf[128];
    printf("Waiting for a writer to join...\n");
    int fd = open(fifo_path, O_RDONLY);
    read(fd, buf, sizeof(buf));
    printf("Received: %s\n", buf);
    close(fd);
    return 0;
}
```

因為 FIFO 開啟會有互相等待的行為，所以可以在 `open` 成功後立刻移除 FIFO 的**路徑**，也不會造成 FIFO 失效：
```c
// writer
int main() {
    ...
    printf("Waiting for a reader to join...\n");
    int fd = open(fifo_path, O_WRONLY);
    unlink(fifo_path);
    write(fd, message, sizeof(message));
    ...
}
```

---
### Synchronization

因為 Pipe 有沒有寫入會卡著讀取端的特性，所以可以利用 Pipe 來同步兩個進程的執行順序：
```c
int main() {
    int fd[2];
    if (pipe(fd) < 0) perror("pipe");
    
    pid_t pid = fork();
    if (pid < 0) perror("fork");
    
    if (pid == 0) {
        close(fd[1]);
        
        printf("waiting for parent...\n");
        char buf[16];
        read(fd[0], buf, sizeof(buf));
        
        printf("child job here...\n");
        return 0;
    }
    
    close(fd[0]);
    
    printf("parent job here...\n");
    sleep(2);
    
    char sig[] = "ok";
    write(fd[1], sig, sizeof(sig));
    
    wait(NULL);
    printf("all job done.\n");
}
```
輸出：
```
$ gcc sync.c && ./a.out
parent job here...
waiting for parent... // wait for 2 seconds
child job here...
all job done.
```

如果兩者需要互相等待，那麼就可以開兩個 Pipe ，舉例來說讓 parent 與 child 同時退出：
```c
int pfd1[2], pfd2[2];
bool init_pipes() {
    return pipe(pfd1) == 0 && pipe(pfd2) == 0;
}
void wait_parent() {
	char buf[16];
    read(pfd1[0], buf, sizeof(buf));
}
void tell_parent() {
    char msg[] = "ok";
    write(pfd2[1], msg, sizeof(msg));
}
void wait_child() {
    char buf[16];
    read(pfd2[0], buf, sizeof(buf));
}
void tell_child() {
    char msg[] = "ok";
    write(pfd1[1], msg, sizeof(msg));
}

int main() {
    if (!init_pipes()) perror("pipe");
	pid_t pid = fork();
	if (pid < 0) perror("fork");
	
	if (pid == 0) {
	    printf("child job here...\n");
	    sleep(3);
	    printf("child done...\n");
	    tell_parent();
	    wait_parent();
	    return 0;
	}
	
	printf("parent job here...\n");
	sleep(3);
	printf("parent done...\n");
	tell_child();
	wait_child();
	printf("all done.\n");
	return 0;
}
```
輸出：
```
$ gcc wait2.c && ./a.out
parent job here...
child job here...
parent done...
child done...
all done.
```

所以可以用 Pipe 來解 Race Condition，但蠻蠢的。

考慮以下程式：
```c
int main(void) {
    if (fork() == 0) {
	    int pfd[2];
	    pipe(pfd);
	    if (fork() == 0) {
	        close(pfd[1]);
	        char buf[128];
	        read(pfd[0], buf, sizeof(buf));
	        close(pfd[0]);
	        
	        // daemon job...
	    }
	    close(pfd[0]);
	    char msg[] = "Ok";
	    write(pfd[1], msg, sizeof(msg));
	    close(pfd[1]);
	    exit(0);
    }
    wait(NULL);
}
```
這個程式的作用是讓 grandchild 等 child 結束再開始執行，**但是 grandchild 接收到消息的那一刻不代表 child 真的結束了**，因為有可能在接收完訊息後，CPU 讓 grandchild 開始執行，而不去執行 child 的 `exit(0)`，所以 child 實際上還沒結束。
一個解決辦法就是讓 parent 與 grandchild 通訊，讓 parent 在 `wait(NULL)` 結束後再發送訊息給 grandchild。

---

同步處理有個重要的問題叫做 Deadlock（死鎖），是當多個工作都必須互相等待對方完成才能執行時，無限互相等待的迴圈。（a situation wherein two or more competing actions are waiting for the other to finish, and thus neither ever does.）
前面的 code 不會產生 deadlock 的原因是，雙方的工作是在等待對方之前就已經完成，而 Deadlock 是因為在**等待之後**才能完成。

以 `vfork` 來舉例：
```c
int var = 10;
int main() {
    pid_t pid = vfork();
    if (pid < 0) perror("vfork");
    if (pid == 0) {
        while (var < 20) sleep(1);
        _exit(0);
    }
    var += 100;
    return 0;
}
```

因為 `vfork` 會卡著父進程，而子進程又必須等待 `var >= 20` 才能繼續執行，所以屬於雙方互卡的操作，死機了。解決 Deadlock 的辦法就是定義好程式的行為，搞清楚誰該先等待，或者使用其他機制，從編寫時就避免掉。

---

一段（File IO & Process）的 Cheatsheet：[SP-Midterm-Cheatsheet](SP-Midterm-Cheatsheet.txt) ，每頁 4 面可以壓到 2 頁以下。

--- 

### Signal

Signal 信號，用來通知一個進程某個事件發生了，進程可以註冊 signal handler 來捕捉與處理信號，由於信號能在任一時間點抵達，所以是一種異步的溝通方式。

假設 Process A 要發起信號給 Process B， Kernel 首先會接收到 Process A 的信號，接著作以下三者其中一個：
- 忽略信號
- 用 Process B 的 signal handler 處理信號
- 用預設 signal handler 處理信號

如果選擇用 Process B 的 signal handler 處理信號，Kernel 會先將該信號設成 pending 狀態，再去檢查該信號能不能被送達（deliver）到 Process B（根據 Process B 對該信號的設定）。如果 Process B 設定阻擋（block）該信號，且 Process B 沒有忽略該信號，信號會被保留，直到：
- Process B 設定不阻擋該信號
- Process B 設定忽略該信號

> [!NOTE] 多個信號的 Race Condition
> 如果多個被阻擋的信號同時抵達 Process B，且 Process B 在信號送達後 unblock 這些信號，在 Linux 中只有一個信號會被執行；POSIX.1 則允許信號被多次執行。
> 如果多個信號同時被**送達**到 Process B，那麼這些信號不一定會按抵達順序執行。

在執行 signal handler 時， Process B 會先保留先前的執行狀態，然後「context switch」到 signal handler，待 handler 執行完後再回到原本的進度。

```c
void handler (int sig) { /* ... */ }
while (1) {
    do_task_A();
    // 收到 signal -> 切出去 handler -> 再切回來
    do_task_B();
}
```

流程大致如下：
1. Process A 發起信號 X 到 Process B
2. Kernel 將信號 X 設成 pending 並加入 Process B 的 signal pool
3. Kernel 檢查 signal pool 中的任何信號能否送到 Process B
4. 如果有，打斷（interrupt） Process B 並讓其執行對應的 signal handler

Unix 定義了一些預設信號，Core 是指 Terminate + Core Dump， Term 是指僅 Terminate， Ign 是 Ignore：
```
Signal       Standard   Action  Comment
────────────────────────────────────────────────────────────────────────
SIGABRT      P1990      Core    Abort signal from abort(3)
SIGALRM      P1990      Term    Timer signal from alarm(2)
SIGBUS       P2001      Core    Bus error (bad memory access)
SIGCHLD      P2001      Ign     Child stopped, terminated, or continued
SIGCLD         -        Ign     A synonym for SIGCHLD
SIGCONT      P1990      Cont    Continue if stopped
SIGEMT         -        Term    Emulator trap
SIGFPE       P1990      Core    Erroneous arithmetic operation
SIGHUP       P1990      Term    Hangup detected on controlling terminal
                                or death of controlling process
SIGILL       P1990      Core    Illegal Instruction
SIGINFO        -                A synonym for SIGPWR
SIGINT       P1990      Term    Interrupt from keyboard
SIGIO          -        Term    I/O now possible (4.2BSD)
SIGIOT         -        Core    IOT trap.  A synonym for SIGABRT
SIGKILL      P1990      Term    Kill signal
SIGLOST        -        Term    File lock lost (unused)
SIGPIPE      P1990      Term    Broken pipe: write to pipe with no
                                readers; see pipe(7)
SIGPOLL      P2001      Term    Pollable event (Sys V);
                                synonym for SIGIO
SIGPROF      P2001      Term    Profiling timer expired
SIGPWR         -        Term    Power failure (System V)
SIGQUIT      P1990      Core    Quit from keyboard
SIGSEGV      P1990      Core    Invalid memory reference
SIGSTKFLT      -        Term    Stack fault on coprocessor (unused)
SIGSTOP      P1990      Stop    Stop process
SIGTSTP      P1990      Stop    Stop typed at terminal
SIGSYS       P2001      Core    Bad system call (SVr4);
                                see also seccomp(2)
SIGTERM      P1990      Term    Termination signal
SIGTRAP      P2001      Core    Trace/breakpoint trap
SIGTTIN      P1990      Stop    Terminal input for background process
SIGTTOU      P1990      Stop    Terminal output for background process
SIGUNUSED      -        Core    Synonymous with SIGSYS
SIGURG       P2001      Ign     Urgent condition on socket (4.2BSD)
SIGUSR1      P1990      Term    User-defined signal 1
SIGUSR2      P1990      Term    User-defined signal 2
SIGVTALRM    P2001      Term    Virtual alarm clock (4.2BSD)
SIGXCPU      P2001      Core    CPU time limit exceeded (4.2BSD);
                                see setrlimit(2)
SIGXFSZ      P2001      Core    File size limit exceeded (4.2BSD);
                                see setrlimit(2)
SIGWINCH     P2024      Ign     Window resize signal (4.3BSD, Sun)
```


其中 `SIGKILL` 與 `SIGSTOP` 不能被設成 block、ignore 或被 signal handler 捕捉
- `SIGKILL`：預設終止進程
- `SIGSTOP`：暫停進程執行，直到收到 `SIGCONT`

---
#### `signal(2)`

```c
#include <signal.h>  
// returns the old disposition of the signal signum if OK, SIG_ERR on error  
typedef void (*sighandler_t) (int); // data type of signal handlers  
sighandler_t signal(int signum, sighandler_t handler);
```
用來改變指定 `signum` 信號的 `handler`。
`handler` 的值除了是函式指標，還可以是 `SIG_IGN` 與 `SIG_DFL`。注意如果更改 `SIGKILL` 或 `SIGSTOP` 的設定，`signal()` 會回傳 `SIG_ERR`。

如果要指定除了預設信號以外的信號，可以使用 `SIGUSR1` 與 `SIGUSR2`，此外 `SIGRTMIN` 到 `SIGRTMAX` 之間的號碼也可以使用。

在 `fork` 後，設定的 handler 會繼承給子進程。

舉例：
```c
void sig_usr(int signo) { printf("received signal: %d\n", signo); }
int main() {
    printf("pid = %d\n", getpid());
	if (signal(SIGUSR1, sig_usr) == SIG_ERR)
	    perror("signal(SIGUSR1)");
	if (signal(SIGUSR2, sig_usr) == SIG_ERR)
	    perror("signal(SIGUSR2)");
	while (1) pause();
}
```
輸出：
```
pid = 27399
// kill -USR1 27399 on another terminal
received signal: 10
```

---
#### `sigset(3)`、`sigprocmask(2)`、`sigpending(2)`

```c
#include <signal.h>
typedef struct {
    unsigned long sig[_NSIG_WORDS];
} sigset_t;
// All return: 0 if OK, -1 on error
int sigemptyset(sigset_t *set);
int sigfillset(sigset_t *set);
int sigaddset(sigset_t *set, int signo);
int sigdelset(sigset_t *set, int signo);
int sigismember(const sigset_t *set, int signo);
```

`sigset_t` 是一個用來表示多個信號集合的型別。 Unix 提供了四個函式來操作 `sigset_t`，分別可以：清空、填滿集合，將指定的信號加入集合，檢查信號是否在集合中。

---

```c
#include <signal.h>  
// Returns 0 if OK, -1 on error  
int sigprocmask(int how, const sigset_t *set, sigset_t *oset);
```
前面提到進程可以決定要不要阻擋某個信號，而 `sigprocmask` 就是用來設定該行為的。
`how` 可以是以下多個值：
- `SIG_BLOCK`：將 `set` 中設定的信號加入阻擋集合。
- `SIG_UNBLOCK`：將 `set` 中設定的信號從阻擋集合中移除。
- `SIG_SETMASK`：將阻擋集合替換維 `set`。

若 `set` 是 `NULL` 則不做任何事，`oset` 用來儲存更改前的集合。因此可以將 `set` 設為 `NULL`，`oset` 指向一個空的 `sigset_t` ，來取得目前設定阻擋的集合。
`sigprocmask` 將集合更改完後，若有任何信號被 unblock 了，那在 `sigprocmask` 回傳前至少會處理一個 pending 信號。
`sigprocmask` 在 `fork` 後會繼承給子進程。

---

```c
#include <signal.h>  
// Returns 0 if OK, -1 on error  
int sigpending(sigset_t *set);
```
`sigpending` 用來得知有哪些信號正在 pending，只有在 `set` 指到非法記憶體位址才會回傳 `-1`，注意在 `fork` 後，pending 的信號不會被繼承。

---
#### `sigsuspend`、`pause`、`sleep`

```c
#include <unistd.h>
// returns -1 and set errno to EINTR on signal handled.
int pause(void);
unsigned sleep(unsigned seconds);
```
`pause` 讓進程暫停，直至接收到處理行為不是 `SIG_IGN` 的信號，例如 `SIGKILL`。當信號被處理時回傳 `-1` 並將 `errno` 設為 `EINTR`。
`sleep` 暫停程式直到 `seconds` 倒計時結束，或者某個不是 `SIG_IGN` 的信號抵達。如果信號在倒計時結束前抵達，則回傳剩餘的秒數。

---

```c
#include <signal.h>
// Returns −1 with errno set to EINTR (If it returns to the caller)
int sigsuspend(const sigset_t *sigmask);
```
`sigsuspend` 會將 `sigprocmask` 與 `pause` 合成一個原子操作。當 `sigsuspend` 接收到一個信號並處理完後，會恢復成 `sigsuspend` 執行前的 signal mask。

將 `sigsuspend` 展開約等於：
```c
sigset_t old, new; // new is a parameter
sigprocmask(SIG_SETMASK, &new, &old);  // these two
pause();                               // are bond together
sigprocmask(SIG_SETMASK, &old, NULL);
```

為什麼需要 `sigsuspend`？如果直接執行上方的程式碼，當我們用 `sigprocmask` 解鎖部份 signal 後，在 `pause` 之前可能會有其他 signal 抵達並被處理，此時再呼叫 `pause` 就不是我們想要的行為了。

舉例來說，如果我們要等待某個特定的信號（如 `SIGINT`），可以這樣寫：
```c
sigset_t wait, old;
sigfillset(&wait);
sigdelset(&wait, SIGINT);
sigprocmask(SIG_SETMASK, &wait, &old);
pause();
sigprocmask(SIG_SETMASK, &old, NULL);
```

但這樣有 Race Condition，當第一個 `sigprocmask` 執行完後，在 `pause` 執行前 `SIGINT` 可能抵達並被處理，接著 `pause` 才暫停程式，導致程式卡死。
用 `sigsuspend` 就可以避免這樣的問題：
```c
sigset_t wait;
sigfillset(&wait);
sigdelset(&wait, SIGINT);
sigsuspend(&wait);
```

實務上會再搭配一次 `sigprocmask` 來防止訊號在 `sigsuspend` 之前就抵達：
```c
bool event_ready = false;
void handler(int signo) {
     event_ready = true;
}
int main() {
     signal(SIGINT, handler);
     
     sigset_t block, wait, old;
     sigemptyset(&block);
     sigaddset(&block, SIGINT);
     sigprocmask(SIG_BLOCK, &block, &old); // 先封鎖 SIGINT
     
     sigfillset(&wait);
     sigdelset(&wait, SIGINT);
     
     while (!event_ready) {
         sigsuspend(&wait); // 只開放 SIGINT
     }
     
     sigprocmask(SIG_SETMASK, &old, NULL); // 恢復之前的 mask
}
```

---
#### `kill(2)`、`raise(3)`、`abort(3)`

```c
#include <signal.h>
// Returns 0 if OK, -1 on error  
int kill(pid_t pid, int signo);  

#include <stdlib.h>
// Returns 0 if OK, -1 on error  
int raise(int signo);
void abort(void);
```
`kill` 用來發送信號給別人。
`raise` 用來發送信號給自己。
`abort` 會解鎖 `SIGABRT` 並發送 `SIGABRT` 給自己，用來象徵程式異常終止。如果 `SIGABRT` 被設定忽略，或是被 handler 捕捉，`abort` 仍會終止進程（先把 `SIGABRT` 設成 `SIG_DFL`，然後再次發起）。

`kill` 需要滿足發送方的 Real/Effective UID 其一對上接收方的 Real/Effective UID。
`kill` 的 `pid` 參數會影響發送給誰，類似 `waitpid`：
- `pid > 0` ：發給指定 `pid`
- `pid == 0`：發給跟目前進程擁有相同 PGID 的進程（`pid=0,1,2` 除外）
- `pid < 0`：發給 `PGID = |pid|` 的進程
- `pid == -1`：發給所有進程

如果發送的 `signo == 0`，如果指定的進程不存在，那 `kill` 回傳 `-1` 並把 `errno` 設成 `ESRCH`。因此可以用 `kill` 來測試進程存不存在，只是可能在 `kill` 回傳時進程就存在了，所以沒什麼用。

> [!NOTE] PGID
> `PGID` 是作業系統用來將多個相關行程綁定成一個群組的編號，主要用於工作控制與批次發送訊號。可以用 `getpgrp()` 取得目前進程的 `PGID`，通常用該組別第一個進程的 `pid` 當作整個組的 `PGID`，`setpgid(pid, pgid)` 可將進程加入某個群組。

---
#### `alarm(2)`

```c
#include <unistd.h>  
unsigned int alarm(unsigned int seconds);
```

一個比較特殊的發送信號方式，`alarm` 可以設定在 `seconds` 秒後發送 `SIGALRM` 給自己，如果之前已經有呼叫過 `alarm` 且那次倒數還沒結束，新的 `alarm` 會覆蓋秒數並從頭開始數。因此，可以用 `alarm(0)` 來取消之前註冊的倒數計時。

`alarm` 的倒計時並不準確，而且不能等待 0.5 秒，如果要精確到毫秒或以下要用 `timer_create()` / `timer_settime()`。
如果先前沒有尚未結束的倒計時，`alarm` 會回傳 `0` ，否則回傳之前倒計時剩下的秒數。

這樣看來 `alarm` 很沒用限制還一堆，但可以用 `alarm` 讓 Blocking IO 超時中斷：
```c
char buf[100];
void handler(int signo) {}
int main() {
    if (signal(SIGALRM, handler) == SIGERR) return perror("signal"), errno;
    alarm(5);
    int ret = read(STDIN_FILENO, buf, sizeof(buf));
    if (errno == EINTR) {
        printf("Intput not found in 5 seconds.\n");
    } else if (ret > 0) {
        alarm(0);
        printf("Entered: %s\n", buf);
    } else {
        perror("read");
    }
}
```

當 `read` 還沒讀到輸入且已經等待 5 秒時，`alarm` 會發起 `SIGALRM` 給自己，接著 `read` 會被 `SIGALRM` 打斷，回傳 `-1` 並設定 `errno=EINTR` 。

輸出：
```
Intput not found in 5 seconds.
```

不過 Linux 中，`signal` 會預設給信號加上 `SA_RESTART` 旗標，讓 `read` 即使受到信號打斷，還是會重起 `read`，導致過了 5 秒程式還沒停下來。所以應該用 `sigaction` 設定信號並把 `SA_RESTART` 拔掉。

--- 
#### `sigaction(2)`

```c
#include <signal.h>
struct sigaction {
    void       (*sa_handler)(int);
    void       (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t   sa_mask;
    int        sa_flags;
};
// Returns 0 if OK, -1 on error
int sigaction(int signo, const struct sigaction *act, struct sigaction *oact);
```

`sigaction` 是 `signal` 的進階版本。早期在 BSD 與 System V 上，`signal` 有不同的實作方式，導致可移植性很差，所以才加入了 `sigaction`，讓使用者能夠明確控制 `signal` 的行為。實際上， Linux 也在手冊中寫到這點：
>  **WARNING**: the behavior of **`signal()`** varies across UNIX versions, and has also varied historically across different versions of Linux.  **Avoid its use**: use **`sigaction(2)`** instead.

`signo` 指定了要設定的信號，`act` 給定了新的信號處理行為，`oact` 則被用來儲存舊的信號處理行為。

`struct sigaction` 的各欄位：
- 一般情況使用 `sa_handler`，可指定函式指標、`SIG_IGN` 或 `SIG_DFL`。
- 若在 `sa_flags` 中加入 `SA_SIGINFO`，系統則會改呼叫 `sa_sigaction`，透過 `siginfo_t*` 取得發送者的 PID、UID 或實時訊號夾帶的資料。
- `sa_mask` 指定在執行此 handler 的過程中，**暫時阻塞**哪些其他訊號（避免 handler 執行到一半又被別的訊號打斷，造成 Race Condition）。正在觸發的訊號本身，在 handler 執行期間預設就會自動被阻塞（除非設定 `SA_NODEFER`）。

`sa_flags`（行為控制旗標的 bitmask）：

| 常用旗標               | **作用說明**                                                      |
| ------------------ | ------------------------------------------------------------- |
| **`SA_RESTART`**   | 若系統呼叫（如 `read`、`write`、`wait`）被此訊號中斷，在 handler 執行完後自動重啟該系統呼叫。 |
| **`SA_SIGINFO`**   | 改用三個參數的 `sa_sigaction`。                                       |
| **`SA_NODEFER`**   | 該訊號觸發自己的 handler 時，不要自動阻塞該信號本身。                               |
| **`SA_NOCLDSTOP`** | 僅用於 `SIGCHLD`：子行程暫停（`SIGSTOP`）或恢復（`SIGCONT`）時不發送通知，只在終止時發送。   |
| **`SA_NOCLDWAIT`** | 僅用於 `SIGCHLD`：子行程終止時自動回收資源，不產生殭屍行程（Zombie）。                   |
| **`SA_RESETHAND`** | 一次性觸發：handler 執行完一次後，自動將該訊號恢復為 `SIG_DFL` 預設動作。                |
> [!NOTE] `SA_NODEFER`
> 預設情況下，進入 Handler 的瞬間，系統會自動將該訊號加入訊號遮罩中暫時封鎖，防止 Handler 執行到一半又被同一個訊號打斷，直到 Handler 執行結束時才把訊號遮罩還原，重新允許接收該訊號。不論用 `signal` 或是 `sigaction` 設定 Handler 都會執行該動作，除非在 `sigaction` 中指定 `SA_NODEFER` 旗標。
> 傳統 System V 或較舊的 Unix 版本中，`signal` 設定 handler 時，系統進入 handler 後會將該信號的處理行為設成 `SIG_DFL`，所以需要在 `signal` 中再次設定 handler，但如果趕在再次設定 handler 之前就接收到另一個信號，那新的信號會被 `SIG_DFL` 處理，因此之前的信號設計是不可依賴的（unreliable）。

比較特殊的 `sa_sigaction` 可以獲得更多資訊：
```c
void handler(int sig, siginfo_t *info, void *ucontext);
```

```c
struct siginfo {
    int si_signo; /* signal number */
    int si_errno; /* if nonzero, errno value from errno.h */
    int si_code; /* additional info (depends on signal) */
    pid_t si_pid; /* sending process ID */
    uid_t si_uid; /* sending process real user ID */
    void *si_addr; /* address that caused the fault */
    int si_status; /* exit value or signal number */
    union sigval si_value; /* application-specific value */
    /* possibly other fields also */
};
```

- `si_signo`：接收到的信號代碼，同 `sig` 參數。
- `si_errno`：若為非零值，代表與此訊號相關聯的錯誤碼。
- `si_code` 說明訊號的來源或觸發原因，比較常見的值有：
	- `SI_USER`：由使用者行程透過 `kill()` 或 `raise()` 發送。
	- `SI_QUEUE`：透過 `sigqueue()` 發送的即時訊號（帶有自訂資料）。
	- `SI_TIMER`：由 POSIX 計時器（`timer_settime()`）觸發。
	- `SI_KERNEL`：由系統核心直接發送。

大部分信號都會設定 `si_signo` 、`si_errno`、`si_code` 這三個欄位，其他信號會包含其他資訊，例如：
- 當 `si_code` 為 `SI_USER` 或 `SI_QUEUE` 時設定：
	- `si_pid` ：發送訊號的行程 PID。
	- `si_uid` ：發送訊號的行程實際使用者 ID（Real UID）。
	- `si_value`：透過 `sigqueue()` 夾帶的自訂資料，包含整數 `si_value.sival_int` 或指標 `si_value.sival_ptr`。
- 當子行程終止、暫停或恢復執行時設定：
	- `si_pid`：狀態改變的子行程 PID。
	- `si_uid` ：子行程的 Real UID。
	- `si_status`：子行程的 Exit Code 或導致它終止的訊號編號。
	- `si_utime` / `si_stime` ：該子行程消耗的 User CPU 與 System CPU 時間。
- 當程式崩潰、存取無效記憶體或算術錯誤時設定：
	- `si_addr`：對於 `SIGSEGV`或 `SIGBUS`，`si_addr` 指向發生錯誤的**記憶體位址**。對於 `SIGILL`或 `SIGFPE`，則指向發生錯誤的**指令位址**。

#### Reentrant Functions

由於信號能在任一時間抵達，因此也能在信號 A 的 signal handler 執行過程中，信號 B 抵達並打斷當前信號 A。或者，在函式 Func 執行過程中，信號抵達且 signal handler 再次呼叫該函式 Func。

能夠在被打斷後再次呼叫，卻不會造成奇怪現象的函式，就叫做 Reentrant Functions。

Non-reentrant 的例子：
```c
char* strtoupper(char* str) {
    static char buffer[MAX_SIZE];
    for (int i = 0; str[i]; i++)
        buffer[i] = toupper(str[i]);
    buffer[index] = '\0';
    return buffer;
}
```

當 `strtoupper` 執行時，會把字串處理結果複製到本地的 `buffer` 中，如果此時某個信號打斷並再次呼叫 `strtoupper` ，裡面的 `buffer` 會被新的字串結果覆蓋掉，所以 `strtoupper` 不是 reentrant。

其他 Non-reentrant 的例子包含：`malloc`、`free`、`printf`、`strtok` 等等。`malloc`/`free` 在請求記憶體時會加鎖，如果加完鎖的同時，又再次請求記憶體會造成死鎖。`printf` 在寫入 C library buffer 時也會加鎖，因此會產生與 `malloc`/`free` 相同現象。`strtok` 則是會回傳本地的靜態變數指標。

要保證某個函式是 Reentrant ，必須符合：
1. 不使用任何全域變數或本地靜態變數
2. 不回傳指向本地靜態變數的指標
3. 不呼叫任何 Non-reentrant Functions
4. 對於使用 `malloc` 的 handler 要預先配置記憶體

Unix 有舉出 Reentrant System Calls：
![](reentrant.png)

#### code trace

這裡主要回答這些問題：
1. signal 與 signal handler 是如何被儲存的？
2. signal 何時被處理？又是如何處理的？
3. 送給 process 與送給 thread 的 signal 有何不同？

**一、signal 與 signal handler 是如何被儲存的？**
- 在 Linux kernel 中，每個 thread 都有一個對應的資料結構 `task_struct`（對 `task_struct`不是 PCB），裡面存放了與信號相關的資訊，主要透過 `sigset_t`  bitmask 儲存。
- 先假設信號的範圍是 1-31，也就是預設信號（`SIGINT`、`SIGKILL` 那類），這些信號會存在 `task_struct->pending` 這個 bitmask 中。如果在 thread 處理前連續送了 5 次 `SIGINT`，bit 只會維持在 `1`，最後 thread 只會收到一次。
- `task_struct->blocked` 也是一個 bitmask。如果某個 bit 是 `1`，信號依然會留在 `pending` 中，直到該 bit 被解除遮蔽。但如果該信號的處理行為是 `SIG_IGN`，那麼 kernel 不會將該信號加入 `pending` 中。
- signal handler 則是存在 `task_struct->sighand->action` 中，記錄著這個信號是 `SIG_DFL`、`SIG_IGN`，還是呼叫哪個 signal handler 函式位址。

**二、signal 何時被處理？又是如何處理的？**
- 當行程因為 System Call 結束、硬體中斷結束、被排程器重新喚醒，所有準備從 Kernel Space 切換回 User Space 的時刻，kernel 會順便檢查是否有未遮蔽且等待處理的信號，如果有 kernel 就會進入信號處理流程。
- Kernel 會在 Stack 上，加入一塊叫做 Signal Frame 的資料。這塊資料裡面存放了行程原本的 CPU 暫存器狀態（包括原本的 `PC/RIP` 指令指標、Stack Pointer、各通用暫存器等）。
- 一回到 User Space，CPU 就會以為自己「本來就是要去執行 signal handler」，於是開始跑 signal handler 的程式碼。
- 當 signal handler 執行完畢（遇到 `return`），CPU 會跳到剛剛放在 stack 上的返回位址，觸發一個系統呼叫 `rt_sigreturn()`，讓執行權再次回到 Kernel Space。Kernel 收到 `rt_sigreturn` 後，會從 Stack 上的 Signal Frame 把原本保存的 CPU 暫存器狀態還原。

**三、送給 process 與送給 thread 的 signal 有何不同？**
- 針對特定 thread 的信號：這類信號只會送進該 thread 自己的 `pending` 佇列，因此只看該 thread 自己的 mask，不會轉交給其他 thread 處理。
- 針對整個 process 發送的信號：Kernel 會挑出「任何一個沒有 block 這個信號」的 thread 來處理它，如果所有 thread 都 block 住了，信號就會一直留在 `task_struct->shared_pending` 中，直到有任何一個 thread 解除了這個信號的 mask。

---
## Nonlocal Jumps

一般的 `goto` 只能在同一個函式內使用，如果想要從一個函式跳到另一個函式去，或者從發生錯誤要從深層遞迴呼叫中跳出，就需要用到 Nonlocal Jumps。

這些跳轉具體來說是改變 Frame Pointer 指向 Call Stack 上的位置，回想一下 Memory Layout：
![](process-memory-layout.png)

其中的 Stack 除了儲存區域變數以外，還包含了每次函式呼叫傳入的參數、函式的區域變數、函式的 Return Address 等等，這些關於一次函式呼叫的資訊構成了一個 Stack Frame，而 Frame Pointer 則告訴 CPU 該看哪個 Stack Frame，來得知目前執行函式所要用到的東西。

舉例來說，如果 `main()` 呼叫 `foo()` ，`foo()` 再呼叫 `bar()` ：
```cpp
int bar(int z) {
    char buf[16];
    buf[z] = z;
    putc(buf[z]);
    return z + 3;
}

int foo(int x) {
    int y = 2;
    return bar(x + y);
}

int main() {
	int x = 10;
	foo(x);
}
```

就會在 `main()` 的 Stack Frame 再疊上 `foo()` 的 Stack Frame，並在 `foo()` 的 Stack Frame 再疊上 `bar()` 的：
```
HIGH MEMORY ADDRESS (Stack Bottom)
            ┌─────────────────────────────────────────────┐ 0x7FFF_F060
            │  OS / Runtime Return Context                │
            ├─────────────────────────────────────────────┤
            │  main() Local Variables                     │
  Frame 1   │  (e.g., int x = 10;)                        │
  main()    ├─────────────────────────────────────────────┤
            │  Arguments passed to foo()                  │
            ╞═════════════════════════════════════════════╡ 0x7FFF_F040
            │  Return Address (back to main)              │
            ├─────────────────────────────────────────────┤
            │  Saved Frame Pointer (points to main's FP)  │ ◄──┐
  Frame 2   ├─────────────────────────────────────────────┤    │
  foo()     │  foo() Local Variables                      │    │ (Chained
            │  (e.g., int y = 2;)                         │    │  Back-link)
            ├─────────────────────────────────────────────┤    │
            │  Arguments passed to bar()                  │    │
            ╞═════════════════════════════════════════════╡ 0x7FFF_F020
            │  Return Address (back to foo)               │    │
            ├─────────────────────────────────────────────┤    │
            │  Saved Frame Pointer (points to foo's FP) ──┼────┘
  Frame 3   ├─────────────────────────────────────────────┤ ◄── Frame Pointer
  bar()     │  bar() Local Variables                      │
  (Active)  │  (e.g., char buf[16];)                      │
            ├─────────────────────────────────────────────┤
            │  Saved Registers / Alignment Padding        │
            └─────────────────────────────────────────────┘ ◄── Stack Pointer
            ┆                                             ┆
            ┆       Unused / Free Stack Space             ┆
            ┆       (Grows downwards on next Push)        ┆
            ▼                                             ▼
LOW MEMORY ADDRESS (Growth Direction)
```
由於 Stack 是從高位指向低位，所以實際是下長的。與 Frame Pointer 不同，Stack Pointer 指向 Stack 的頂端。

在函式 return 時，Stack Frame 會被釋放，並讀取 Stack Frame 中的 Return Address 跳回到呼叫該函式的函式。以前面例子來看， `bar()` 結束後釋放 Stack Frame 並回到 `foo()`，`foo()` 再 return 回到 `main()`。

---
### `setjmp/longjmp`

Nonlocal Jumps 主要靠兩個函式實現：
```c
#include <setjmp.h>
int setjmp(jmp_buf env);
void longjmp(jmp_buf env, int val);
```

`setjmp` 負責儲存目前執行環境資訊，`longjmp` 則讓程式回到 `setjmp` 儲存的環境。

在 `setjmp` 設定環境時，會回傳 `0`。當呼叫 `longjmp(env, val)` 回到 `env` 儲存的環境時，則會回傳 `val` 讓使用者分辨是 `setjmp` 設定環境了，還是從 `longjmp` 回來的。

可以用 `fork` 的概念來思考，呼叫 `fork` 時，在父進程中 `fork` 回傳 pid，而在子進程中 `fork` 回傳 0。與 `fork` 一樣，`longjmp` 跳轉回去時也是從 `setjmp` 的回傳值開始執行。

舉例：
```c
jmp_buf env;
if (setjmp(env) == 0) {
    // first setup the environment
} else {
    // back from longjmp
}
...
longjmp(env, 1);
```

如果 `longjmp` 傳入 `val=0`，那系統會自動改為 1 防止混淆。

那 `jmp_buf` 具體來說儲存了什麼東西？因為 `jmp_buf` 會跟隨作業系統改變，但大致上儲存：
- Program Counter：用來回到 `setjmp` 執行的機器碼位置
- Stack and Frame Pointers：用來恢復到 `setjmp` 所在的函式的 Stack Frame
- Registers：**有可能**用來恢復到 `setjmp` 執行時的暫存器狀態

因為可以由很多地方跳回到 `setjmp`，所以需要依靠 `longjmp` 傳入的 `val` 值來判斷是從哪裡跳回來的，或者期望在跳回來後做什麼事。

舉例：
```cpp
jmp_buf env;
int ret = setjmp(env);
if (ret == 0) {
	// jmp setup
} else if (ret == 1) {
    // task 1...
} else if (ret == 2) {
    // task 2...
}
...
longjmp(env, 1);
...
longjmp(env, 2);
```

注意使用 `longjmp` 跳回去時，因為**有可能**恢復 Stack Frame 以及 Registers，所以 Local Variables （或叫 Automatic Variables）**有可能**會被恢復到 `setjmp` 時的數值，但 Global/Static/Volatile Variables 不會恢復，之所以說「有可能」，主要取決於系統的實作。

> [!NOTE] `volatile` keyword
> `volatile` 關鍵字告訴編譯器要將該變數存在記憶體中，禁止將該變數放入暫存器提升存取速度。

舉例：
```cpp
int x = 10;
jmp_buf env;
int main() {
	static int y = 20;
    volatile int z = 30;
    int a = 1, b = 2, c = 3;
    if (setjmp(env) == 0) {
	    x = -10, y = -20, z = -30;
        a = 3, b = 4, c = 5;
	    longjmp(env, 1);
    } else {
        printf("(%d, %d, %d)\n", x, y, z);
        printf("(%d, %d, %d)\n", a, b, c);
    }
}
```
輸出（開 `-O2` ）：
```
(-10, -20, -30)
(1, 2, 3)
```

開了 `-O2` 之後，編譯器會優化並把區域變數放到暫存器中，所以 `a, b, c` 會被還原到 `setjmp` 時的狀態，Global/Static/Volatile 變數不會被恢復。

Nonlocal Jumps 還有一些限制，當要跳轉回去的 Stack Frame 不存在時，該次跳轉行為是 Undefined Behavior，舉例來說：
```c
jmp_buf env;
void P1() { P2(); P3(); }
void P2() { setjmp(env); }
void P3() { longjmp(env, 1); }
```

P2 設定完後就返回到 P1，此時 P2 的 Stack Frame 已經被釋放了，P3 執行 `longjmp` 後跳往一個不存在的 Stack Frame，這是未定義行為。

```
Stack: P1
       ^
Stack: P1 P2  // setjmp
          ^
Stack: P1 P3  // longjmp
           ^  // where to jump?
```

此外，從深層呼叫跳回去後，在那之前的 Stack Frame 也不保證會存在：
```c
jmp_buf env1, env2;
void P1() {
    if (setjmp(env1) == 0) {
        P2();
    } else {
        printf("back to P1\n");
        longjmp(env2, 1); // Undefined Behavior
    }
}
void P2() {
    P3();
}
void P3() {
    if (setjmp(env2) == 0) {
        longjmp(env1, 1);
    } else {
        printf("from P1\n");
    }
}
```

總結來看，`setjmp/longjmp` 的設計只能：
1. 跳往未結束的函式
2. 從深層函式跳往淺層

除此之外的行為都是 Undefined Behavior。

---
### `sigsetjmp/siglongjmp`

回想一下在進入 Handler 時，系統會自動將接收到的信號加入信號遮罩，避免在執行 Handler 時被同個信號打斷，並在 Handler return 時將該信號移出遮罩。

如果在 Handler 中跳回 `main` 之類的其他函式，那信號會永遠不被移出遮罩，該信號後續不會被處理：
```c
jmp_buf env;
void handler(int signo) {
    longjmp(env, 1);
}
int main() {
    signal(SIGINT, handler);
    if (setjmp(env) == 0) {
        raise(SIGINT);
    } else {
        raise(SIGINT); // blocked
    }
}
```

因此我們需要一種機制，可以在跳回去時恢復遮罩。

```c
#include <setjmp.h>
// Returns: 0 if called directly, nonzero if returning from a call to siglongjmp
int sigsetjmp(sigjmp_buf env, int savemask);
void siglongjmp(sigjmp_buf env, int val);
```

兩者功能跟 `setjmp/longjmp` 相同，在 `sigsetjmp` 時可以傳入非 0 值，表示要儲存當下的 signal mask，之後 `siglongjmp` 回去就會恢復 mask。

換言之 `savemask` 是一個 bool 值。

## Process Memory Layout

在 Unix 系統中，進程被設計為不需要知道其他進程的記憶體長什麼樣子，比方說 Firefox 在執行時不需要知道 Chrome 使用哪些實體記憶體區段，以及存取某個位址會不會干擾到 Chrome 正常運作。

因此，每個進程都有自己的「記憶體位址空間」，稱作虛擬記憶體。在虛擬記憶體的架構下，每個進程可以隨意存取自己虛擬記憶體中的資料。在存取時，由硬體 Memory Mapping Unit 將虛擬記憶體的位址轉換成實體記憶體上的位址。

在 64 位元的系統中，虛擬記憶體的位址範圍從 `0x0000000000000000` 到 `0xFFFFFFFFFFFFFFFF`，總大小為 256 TiB。其中某些區段被劃分成專屬用途，從低位到高位分別是：

![](proc-memory-layout.png)

在知道哪些變數會存在什麼區段後，可以寫程式得知目前 process 的記憶體分布：
```c
int global_var;
int main() {
    int local_var;
    int* heap_var = (int*)malloc(sizeof(int));
    printf("bss around %p\n", &global_var);
    printf("stack around %p\n", &local_var);
    printf("heap around %p\n", heap_var);
}
```
輸出：
```
bss around 0x57a39cddd014
stack around 0x7fff50183f5c
heap around 0x57a3d1735010
```

現在大多家用電腦的記憶體容量為 8GB~32GB，明顯小於上限 256TB，那 Unix 是如何對每個進程管理虛擬記憶體的？在每個進程裡面，又是如何管理某段地址儲存什麼東西？

在 Linux 中，每個行程的虛擬位址空間（`mm_struct`）只記錄「目前合法且正在使用中的連續記憶體區間」，每一個區間就是一個 Virtual Memory Area（VMA，`struct vm_area_struct`）。上圖中的每一個區塊都是一個 VMA，比方說 Text segment 是一段 VMA，Stack 也是一段 VMA。

每個 VMA 主要記錄這幾件事：
1. 區間範圍：`vm_start` 與 `vm_end`。
2. 存取權限：`vm_flags`（是否可讀 `R`、可寫 `W`、可執行 `X`，或是 shared / private）。
3. 對應的實體來源：這段位址背後是對應到哪個檔案（`vm_file` + offset），還是沒有對應檔案的匿名記憶體（如 Heap/Stack）。

進程的 `mm_struct` 會透過 Maple Tree 把所有 VMA 組織起來，用來快速查詢某個虛擬位址落在哪一個 VMA 內。但存取記憶體不會用到 VMA， VMA 只是用來管理記憶體區段的用途以及權限等等。

可以用該指令查詢目前進程的 VMA：
```bash
cat /proc/self/maps
```

### `mmap`

`mmap` 用來向 Kernel 申請建立一個新的 VMA，即在現有的虛擬位址空間裡劃出一塊合法區域，這塊記憶體通常位在 Memory Mapped Segment。

```c
#include <sys/mman.h>
// Returns: the starting address of mapped region if OK, MAP_FAILED on error
void *mmap(void *addr, size_t len, int prot, int flags, int fd, off_t offset);
// Returns: 0 if OK, -1 on error
int munmap(void *addr, size_t len);
int mprotect(void *addr, size_t len, int prot);
```

- `addr` 指定分配的 VMA 開始的地址
	- 如果 `addr==NULL`，由 kernel 決定地址
	- 如果 `addr!=NULL`，kernel 會把這個地址當作提示，具體行為取決於 `flags` 是否傳入 `MAP_FIXED`
- `len` 指定 VMA 的大小
- `prot`：指定 VMA 的存取權限
	- 可以是 `PROT_READ`、`PROT_WRITE`、`PROT_EXEC` 的 bitwise OR，或只傳入 `PROT_NONE`
	- `PROT_READ/PROT_WRITE/PROT_EXEC`：Region can be read/write/exec
	- `PROT_NONE`：Region cannot be accessed
- `flags`：可以是 `MAP_SHARED` 、 `MAP_PRIVATE`、或 `MAP_ANONYMOUS` 與 `MAP_FIXED` 的 bitwise OR
	- `MAP_SHARED`：所有對於這塊區域的改動會在進程間共享，如果 `fd` 指向一個檔案，對該區域的改動會作用到檔案上
	- `MAP_PRIVATE`：這塊區域採用 COW，改動不會寫回原檔案，且不會影響其他進程
	- `MAP_ANONYMOUS`：不對應任何檔案，純粹配置一塊初始化為 0 的記憶體（此時 `fd` 設為 `-1`、`offset` 設為 `0`）
	- `MAP_FIXED`：告訴 kernel 在 `addr` 指定的位置配置 VMA，如果不行那 `mmap` 回傳 `MAP_FAILED`
- `fd`：指定這塊 VMA 的來源 file descriptor
- `off`：`fd` 的 offset
- `munmap` 則把指定 `addr` 開頭的且大小為 `len` 的區段釋放回去
- `mprotect` 更改指定 `addr` 開頭且大小為 `len` 的記憶體區段權限

因為 `mmap` 只是在 Maple Tree 上加入一個新的區間，並沒有實際分配對應的實體記憶體（有點像 File Hole）。
只有當存取到沒有配置記憶體的區段，才引發 Page Fault，此時才真正分配記憶體並將與實體地址的對應關係加入 Page Table 中。

注意這跟 `malloc` 的行為不同，`malloc` 實際上是操作 Heap 的整塊 VMA，如果目前 Heap 內的空間不夠用了，才會延伸 Heap 的 VMA 並分配新的空間（用 `sbrk(2)`）。
如果 Heap 內的空間還夠，那麼只是將 Heap 內某塊空間發配給程式。不過 `malloc` 在分配大型記憶體空間（超過 128KiB）時，不會去擴張 Heap，反而會呼叫 `mmap` 直接劃出一塊新的大空間。
可以把 `malloc` 想成 User Space 的一種 `mmap` ，因為已經劃分出一大塊記憶體了，只要在 User Space 分配給要用的人，並在釋放時自行紀錄這塊記憶體沒用到即可，不需要進入 Kernel Space。

`mmap` 的用途：
1. 高效讀寫大型檔案：處理數百 MB 甚至數 GB 的檔案時，不需要先在記憶體配置等大的緩衝區再呼叫 `read()`，系統會透過缺頁中斷（page fault）按需將實際存取到的分頁載入記憶體，並支援隨機存取（random access）。資料庫系統（如 SQLite、LMDB）常用此機制。
2. IPC：多個行程同時以 `MAP_SHARED` 映射同一個檔案，或由父行程建立 `MAP_SHARED | MAP_ANONYMOUS` 映射後再 `fork()`，不同進程就能直接讀寫同一塊實體記憶體，是目前速度最快的 IPC 方式之一。
3. 配置大型記憶體：C 標準函式庫（如 glibc 的 `malloc`）在程式申請超過特定門檻（預設通常為 128 KB）的記憶體時，底層不會去擴張 `heap`，而是直接呼叫 `mmap(..., MAP_ANONYMOUS | MAP_PRIVATE, -1, 0)`，釋放時再用 `munmap` 立即歸還給作業系統，減少記憶體碎片。
4. 載入執行檔與動態函式庫：作業系統在啟動程式或載入 `.so` 共享函式庫時，底層正是透過 `mmap` 將程式碼區段（以 `PROT_READ | PROT_EXEC`）映射到行程空間，並讓多個執行相同程式的進程共用同一份唯讀實體記憶體。

舉例，使用 `mmap` 複製檔案：
```c
int main() {
    int fd1 = open("file1", O_RDONLY);
    int fd2 = open("file2", O_RDWR | O_CREAT | O_TRUNC, 0644);
    
    struct stat statbuf;
    fstat(fd1, &statbuf);
    size_t sz = statbuf.st_size;
    ftruncate(fd2, sz); // resize fd2 to sz
    
    void* src = mmap(NULL, sz, PROT_READ, MAP_SHARED, fd1, 0);
    void* dst = mmap(NULL, sz, PROT_WRITE, MAP_SHARED, fd2, 0);
    
    close(fd1); // 關閉不影響記憶體映射
    close(fd2);
    
    memcpy(dst, src, sz);
    munmap(src, sz);
    munmap(dst, sz);
    printf("file size %lu copied.\n", sz);
}
```
輸出：
```
$ cat file1
merry christmas!
$ ./a.out
file size 17 copied.
$ cat file2
merry christmas!
```

舉例，使用 `mmap` 做 IPC：
```c
typedef struct {
    bool flag;
    int data;
	pthread_mutex_t mutex;
	pthread_cond_t cond;
} ipc_t;

int main() {
	ipc_t* ipc;
	ipc = (ipc_t*)mmap(NULL, sizeof(ipc_t), PROT_READ | PROT_WRITE,
	                   MAP_SHARED | MAP_ANONYMOUS, -1, 0);
	
	pthread_mutexattr_t mutexattr;
	pthread_mutexattr_init(&mutexattr);
	pthread_mutexattr_setpshared(&mutexattr, PTHREAD_PROCESS_SHARED);
	pthread_mutex_init(&ipc->mutex, &mutexattr);
	pthread_mutexattr_destroy(&mutexattr);
	
	pthread_condattr_t condattr;
	pthread_condattr_init(&condattr);
	pthread_condattr_setpshared(&condattr, PTHREAD_PROCESS_SHARED);
	pthread_cond_init(&ipc->cond, &condattr);
	pthread_condattr_destroy(&condattr);
	
	ipc->flag = false;
	ipc->data = 0;
	
	pid_t pid = fork();
	if (pid == 0) {
	    sleep(1);
		pthread_mutex_lock(&ipc->mutex);
		ipc->flag = true;
		ipc->data = 42;
		pthread_cond_signal(&ipc->cond);
		pthread_mutex_unlock(&ipc->mutex);
		exit(0);
	}
	
	pthread_mutex_lock(&ipc->mutex);
	while (!ipc->flag)
		pthread_cond_wait(&ipc->cond, &ipc->mutex);
	printf("received data: %d\n", ipc->data);
	pthread_mutex_unlock(&ipc->mutex);
	
	wait(NULL);
	pthread_mutex_destroy(&ipc->mutex);
	pthread_cond_destroy(&ipc->cond);
	munmap(ipc, sizeof(ipc_t));
	return 0;
}
```
輸出：
```
received data: 42
```
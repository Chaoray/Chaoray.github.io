---
title: SPFall2026 - Thread
description: ""
summary: ""
date: 2026-12-14
isCJKLanguage: true
categories: []
tags:
  - 筆記
draft: false
---
## What is Thread?

Thread 線程，在現代的系統中，Process 再分割成更小的工作單位叫 Thread。 Thread 與 Process 的關係就好比系統與 Process 的關係，系統下可以有很多 Process 同時運作，Process 下也可以有很多 Thread 同時運作。

Thread 與 Process 不同的地方在於，Process 會有自己的 address space, open files, pending alarms/signals, signal handlers 等等，而 Thread 會與其他 Thread 共用以上這些東西，因此 Thread 比起 Process 可以更省資源，可以簡單把 Thread 想像成同時執行的函式。

每個 Thread 會擁有：
- Thread ID
- Call Stack
- Program Counter
- Signal Mask
- `errno` variable
- Scheduling Properties
- Thread-specific Attributes
### Multithreading Models

兩種抽象的 Thread 實作方式有：
1. User Threads：由 User Space 實現 Thread 間的工作排程，不需要 Kernel 介入。
2. Kernel Threads：由 Kernel 支援 Thread 工作排程

**Many-to-one Model**
由 User Thread 實現，使用者自行排程多個抽象的 Thread ，在 Kernel 看來 User Space 只有一個 Thread。
- 優點：不需要額外修改 Kernel 設計
- 缺點：如果其中一個 Thread 呼叫 slow system call ，所有 thread 會卡住；雖說是多線程卻沒辦法利用多個 CPU 資源，總之就是一坨

![](many-to-one.png)

**One-to-one Model**
由 Kernel Threads 實現，User Space 每個 Thread 都由 Kernel 調度管理。
- 優點：可以最大化利用多 CPU 的好處
- 缺點：較耗費系統資源（需要呼叫很多 System Calls）
![](one-to-one.png)

## Thread Control

POSIX 標準在 1995 年納入了 thread 設計，簡稱為 **pthreads**，現在所有 linux 系統都支援 thread。 POSIX 定義了約 60 多個 System Call 來控制 threads 的行為。

系統在一開始會創建第一個 Process 叫做 Init，在 Process 內部用來執行 `main()` 函式的 thread 叫做 **main thread**。
### Identification

```c
#include <pthread.h>
// pthread_self() always succeeds
pthread_t pthread_self(void);
// Returns: nonzero if equal, 0 otherwise
int pthread_equal(pthread_t tid1, pthread_t tid2);
```

`pthread_self` 回傳目前 thread 的 id，這個 id 的型別是 `pthread_t`，在不同系統中 `pthread_t` 的實作方式有可能不同（用 `struct`, `unsigned int` 等實現），所以要使用 `pthread_equal` 來檢查兩個 `pthread_t` 是否相等。

### Creation

```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_create(pthread_t *tidp, pthread_attr_t *attr, void *(*start_rtn)(void *), void *arg);
```

`pthread_create` 創建新的 thread，並指定 thread 開始執行的函式 `start_rtn`：
- `tidp`：傳入 `pthread_t` 指標，儲存新 thread 的 tid
- `attr`：指定 thread 屬性，傳入 `NULL` 使用預設參數
- `start_rtn`：傳入函式指標，指定 thread 從哪個函式開始執行
- `arg`：傳給 `start_rtn` 的參數

`pthread_create` 會失敗的原因大多為觸發系統的 thread 上限，或者 `attr` 設定了超出權限的屬性。

在 `pthread_create` 被呼叫時，新的 thread 就會開始執行，且不保證 `pthread_create` 先執行還是新的 thread 先執行。

舉例：
```c
void* func(void* arg) {
    printf("%s", (char*)arg);
    pthread_exit(NULL);
}
int main() {
    pthread_t tid;
    pthread_create(&tid, NULL, func, "Hello Thread!\n");
    pthread_join(tid, NULL);
    return 0;
}
```
輸出：
```
Hello Thread!

```

如果要傳送多個參數給 `func`， 可以把這些參數包成一個結構傳入 `arg` ：
```c
typedef struct {
    int x;
    char c;
    char str[50];
} targs;
void* func(void* arg) {
    targs* args = (targs*)(arg);
    printf("x = %d\n", args->x);
    printf("c = %c\n", args->c);
    printf("str = %s\n", args->str);
}
int main() {
    pthread_t tid;
    targs arg = { 10, '#', "packed args." };
    pthread_create(&tid, NULL, func, &arg);
    pthread_join(tid, NULL);
    return 0;
}
```
輸出：
```
x = 10
c = #
str = packed args.
```

### Attributes

前面說過 `pthread_create` 可以指定 thread 的屬性，這些屬性具體包含：
- `detachstate`：線程的分離狀態，未分離的執行緒必須呼叫 `pthread_join()` 回收資源，否則會產生殭屍執行緒。
- `guardsize`：在堆疊末端額外配置的未映射記憶體大小（預設通常為一個分頁，如 4 KB），用來偵測 Stack Overflow 並觸發 `SIGSEGV`。設為 `0` 可關閉。
- `stackaddr`：同時指定手動配置的記憶體起始位址與大小。設定後系統不再自動建立警戒區，需自行管理記憶體生命週期。
- `stacksize`：指定執行緒專屬堆疊的位元組數。需大於系統下限 `PTHREAD_STACK_MIN`（常見為 8 MB）。建立大量執行緒時調小此值可節省虛擬記憶體。

除此之外還有許多：`inheritsched`、`schedpolicy`、`schedparam`、`scope` 等。

這些屬性由 `pthread_attr_t` 型別描述：
```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_attr_init(pthread_attr_t *attr);
int pthread_attr_destroy(pthread_attr_t *attr);
```

`pthread_attr_init` 初始化 `attr` 指標，`pthread_attr_init` 則釋放該指標相關的記憶體。
因為不同系統對於 `pthread_attr_t` 有不同實作，所以會用專門的 syscall 來設定這些屬性：

舉例來說，**`detachstate`**：
```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_attr_getdetachstate(const pthread_attr_t *attr, int *detachstate);
int pthread_attr_setdetachstate(pthread_attr_t *attr, int detachstate);
```
`detachstate` 可傳入 `PTHREAD_CREATE_JOINABLE` 與 `PTHREAD_CREATE_DETACHED`。

其他屬性也是大同小異的呼叫方式，我好懶且很雜就不寫了。

舉例：
```c
void* func(void* arg) {
    int i = 10;
    while (i--) sleep(1); // heavy work
    return NULL;
}
int main() {
    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_attr_setdetachstate(attr, PTHREAD_CREATE_DETACHED);
    
    pthread_t tid;
	pthread_create(&tid, &attr, func, NULL); // no need to pthread_join
    pthread_attr_destroy(attr);
    pthread_exit(NULL);
    return 0;
}
```

注意最後要加上 `pthread_exit` ，因為 `return 0` 隱含呼叫了 `exit(0)` ，會直接終止所有線程。`pthread_exit(NULL)` 僅終止 main thread ，讓其他線程執行完 process 再退出。

### Termination

會終止整個進程的行為（如呼叫 `exit()`、`_exit()`、`_Exit()` ），想當然所有線程也會終止。
除此之外，有三個方式可以終止一個線程：
1. `start_rtn` 執行完畢
2. 該線程呼叫 `pthread_exit()`
3. 其他線程對該線程呼叫 `pthread_cancel()`

即使 main thread 已經執行完，Process 在所有 thread 終止前，都不會正式終止。

```c
#include <pthread.h>
void pthread_exit(void *rval_ptr);
// Returns: 0 if OK, error number on failure
int pthread_join(pthread_t thread, void **rval_ptr);
```

`pthread_exit` 終止目前線程並回傳一個指標 `rval_ptr` ，裡面可以包含線程終止狀態。
就像 Process 一樣，線程終止後還會在 Thread Table 上佔一個位置，目的是讓其他線程可以得知線程終止的資訊。
因此在 Thread 終止後需要呼叫 `pthread_join` 來釋放 thread 資源並取得終止狀態，如同 Process 終止後不呼叫 `wait` 會變成 Zombie Process ，可能會變成 Zombie Thread？

`pthread_join` 會等待指定的 `pthread_t` 終止，並回收相關資源，同時可以傳入指標 `rval_ptr` 來取得終止狀態（可以是 `NULL`）。
如果 thread 是因為被呼叫 `pthread_cancel` 而終止的，那 `rval` 會被設為 `PTHREAD_CANCELED`。

舉例：
```c
void* func(void* arg) {
    printf("thread returning\n");
    return ((void*)6767LL);
}
int main() {
	pthread_t tid;
	pthread_create(&tid, NULL, func, NULL);
	void* ret;
	pthread_join(tid, &ret);
    printf("thread 1 exit code %ld\n", (long)ret);
}
```
輸出：
```
thread returning
thread 1 exit code 6767
```

預設情況下，thread 會被加上 `joinable` 屬性，擁有該屬性的 thread 的 stack、exit status 會在 `pthread_join` 時被釋放，為了不發生 Memory Leaks，這些 thread 都應該被 `pthread_join` 回收。
如果不想要 `pthread_join` 卡住其他線程，又想要自動釋放資源，可以使用 `pthread_detach`：

```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_detach(pthread_t tid);
```

呼叫 `pthread_detach` 後，該 thread 的資源會在執行完後釋放。如果對已經 detach 的 thread 呼叫 `pthread_join` ，則是未定義行為。

### Cancellation

```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_cancel(pthread_t tid);
```

`pthread_cancel` 用來終止其他線程，被終止的線程會立刻終止，或在 cancellation point 才終止。透過呼叫 `pthread_join` 並檢測回傳值 `rval_ptr` 是否為 `PTHREAD_CANCELED` 得知該 thread 是否被外部終止。

thread 也可以設定自己能否被 cancel：
```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_setcancelstate(int state, int *oldstate);
```

`state` 可傳入 `PTHREAD_CANCEL_ENABLE` 或 `PTHREAD_CANCEL_DISABLE` 來設定是否接收 cancel 請求。`oldstate` 用來儲存先前的狀態。

cancelability type 則決定在接收到 cancel 請求後 thread 何時終止：
```c
#include <pthread.h>
// Returns: 0 if OK, error number on failure
int pthread_setcanceltype(int type, int *oldtype);
```

`type` 可以是以下的值：
- `PTHREAD_CANCEL_ASYNCHRONOUS`：執行緒在收到請求的瞬間有可能被立即終止，因為容易造成記憶體洩漏所以比較少使用。
- `PTHREAD_CANCEL_DEFERRED`：執行緒不會立刻被終止，而是會繼續執行，直到遇見下一個 cancellation point 才終止。

cancellation point 是指某些 system call（多為 slow syscall），當這些 system call 被呼叫時才會執行緒才會被終止，比如：
![](cancellation-points.png)

除此之外還有很多，像 `chmod`、`puts`、`mkfifo` …等等等等等等。

如果該執行序設定 `PTHREAD_CANCEL_ENABLE` + `PTHREAD_CANCEL_DEFERRED`，又不呼叫這些 cancellation point 的話，需要呼叫 `pthread_testcancel` 工人製造 cancellation point：
```c
#include <pthread.h>
void pthread_testcancel(void);
```

總結來說，如果一個 thread 收到 cancel 請求：
1. 若設定 `CANCEL_DISABLE`，請求會被保留直到切換回 `CANCEL_ENABLE` 才處理。
2. 若設定 `CANCEL_ENABLE`，由 cancelability type 決定時間點：
	- 若設定 `ASYNCHRONOUS` ，立即終止執行緒。
	- 若設定 `DEFERRED`，等到執行到下一個 Cancellation Point 時才終止。

### Cleanup

在 thread 退出前，可以執行 cleanup handler 釋放資源，就像 atexit handler 一樣：
```c
#include <pthread.h>
void pthread_cleanup_push(void (*rtn)(void *), void *arg);
void pthread_cleanup_pop(int execute);
```

`pthread_cleanup_push`  註冊 cleanup handler 指標 `rtn`，可傳入參數 `arg`，先註冊的 cleanup handler 會後執行，如同使用 stack 儲存 handler。
當發生以下三種狀況時，`rtn` 會被呼叫：
- 呼叫 `pthread_exit`
- 執行緒處理 cancel 請求
- 呼叫 `pthread_cleanup_pop(execute)` 且 `execute != 0`

`pthread_cleanup_pop` 當 `execute != 0` 時會執行所有註冊的 cleanup handler 並清空堆疊。
如果 `exeute == 0` 那麼僅會將堆疊最上方的 cleanup handler 移出，不執行它。
- `exeute != 0` 的使用時機：正常執行完畢時也需要做同樣的善後（例如直接透過清理函式來解鎖 Mutex），可避免重複寫兩次釋放程式碼。
- `exeute == 0` 的使用時機：正常執行路徑已經手動釋放資源，只有在異常中斷（如被 `cancel`）時才需要觸發清理函式。

舉例：
```c
void cleanup(void* arg) {
    printf("cleanup started.\n");
}
void* worker(void* arg) {
    pthread_cleanup_push(cleanup, NULL);
	...
	pthread_cleanup_pop(1);
	return NULL;
}
```

在多數 POSIX 實作（如 Linux glibc）中，`pthread_cleanup_push` 與 `pthread_cleanup_pop` 是透過巨集實作的，前者包含左大括號 `{`，後者包含右大括號 `}`。因此兩者必須在同一個函式內成對出現，否則會編譯失敗。

此外，正常的 `return` 不會觸發清理函式，如果執行緒在 `push` 與 `pop` 之間直接執行 `return` 結束函式，清理函式不會被呼叫。若需提前離開執行緒，應改用 `pthread_exit()` 或跳轉至呼叫 `pthread_cleanup_pop()` 處。

### Thread and `fork()`

在某個 thread 呼叫 `fork()` 後，新的 child process 會只有該 thread 存在。

在 `fork()` 後， child process 會繼承 parent 的 mutex、conditional variable 等等的狀態，因為 mutex 只能被上鎖的 thread 解鎖，該 mutex 可能永遠不會被解鎖。

解決方法有兩個：
1. 呼叫 `exec()` 蓋掉原本的 program
2. 使用 fork handler 在 parent 中解除鎖

```c
#include <pthread.h>
// returns 0 if OK, error number on failure
int pthread_atfork(void (*prepare)(void), void (*parent)(void), void (*child)(void));
```

`pthread_atfork` 可以一次指定三個 handler，這些 handler 會在 `fork()` 附近被觸發：
- `prepare`：**在 parent 內**，在 `fork()` 創建 child 之前被呼叫
- `parent`：**在 parent 內**，在 `fork()` 創建 child 後，`fork()` 返回之前
- `child`：**在 child 內**，在 `fork()` 返回前被呼叫

三者也可以傳入 `NULL`，表示不設定該 handler。

舉例來說：
```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
int shared_data = 0;
void prepare() {
    pthread_mutex_lock(&mutex);
}
void parent() {
    pthread_mutex_unlock(&mutex);
}
void child() {
    pthread_mutex_unlock(&mutex);
}
void* thread_function(void* arg) {
    pthread_mutex_lock(&mutex);
    shared_data++;
    pthread_mutex_unlock(&mutex);
    return NULL;
}
int main() {
	pthread_atfork(prepare, parent, child);
	pthread_create(&thread, MULL, thread_function, NULL);
	if (fork() == 0)
		exit(0);
	else
		printf(“%d\n”, shared_data);
}
```

執行流程大致如下：
1. `thread_function()` 獲取鎖
2. `main()` 呼叫 `fork()`
3. `prepare()` 卡住 `fork()` 直到 `thread_function` 釋放鎖再獲取鎖（注意此時鎖由 main thread 持有）
4. `fork()` 創建 child process
5. 在 child 內，`child()` 釋放鎖（由 main thread 呼叫）
6. 在 parent 內，`parent()` 釋放鎖（由 main thread 呼叫）

### Thread and Signals

在這裡要釐清一下：
- signal handler 是由整個 process 共用的
- signal mask 是每個 thread 獨有的
- 在呼叫 `pthread_create()` 時，signal mask 會從 parent thread 繼承給 child thread

當一個 signal 抵達時：
- 與硬體錯誤相關的信號，會送給造成該錯誤的 thread
- 除此之外的信號，會送給隨機一個 thread

所以 signal handler 會由哪個 thread 執行取決於該 signal 的類型。

```c
#include <signal.h>
// all returns 0 if OK, error number on failure
int pthread_sigmask(int how, const sigset_t *set, sigset_t *oset);
int sigwait(const sigset_t *set, int *sig);
```

`pthread_sigmask` 修改目前呼叫該函式的 thread 的 signal mask，使用方法與 `sigprocmask` 相同。
那之前的 `sigprocmask` 是修改哪個 thread 的 signal mask？在 POSIX 標準中，如果程式是多執行緒的，呼叫 `sigprocmask()` 的行為是 Undefined Behavior。在 Linux 中，會修改呼叫 `sigprocmask` 的 thread 的 signal mask。

`sigwait` 阻塞目前 thread 的執行，直到 `set` 指定的其中一個信號被被該 thread「捕獲」。在呼叫 `sigwait` 前應改使用 `pthread_sigmask` 阻擋 `set` 指定的所有信號。

「捕獲」舉體來說是：
- 當指定的信號送到 process 時，`sigwait` 會暫時解鎖該信號，並將其從 pending 狀態移出，並恢復 signal mask
- 此時原本處理該信號的 signal handler 不會被呼叫
- `sig` 指標則回傳該信號值

類比來說，即使用目前的 thread 當作 signal handler 使用。
如果使用 `sigwait` 捕捉 `SIGSTOP` 或 `SIGKILL` 會回傳錯誤，如果多個 thread 同時使用 `sigwait` 捕捉信號，只有一個 thread 會從 `sigwait` 返回。

```c
#include <signal.h>
// returns 0 if OK, error number on failure
int pthread_kill(pthread_t thread, int signo);
```

`pthread_kill` 可以傳送信號 `signo` 給指定的 `thread`，如果傳送的是 `SIGKILL` 信號，則當該 thread 接收到信號時，整個 process 會被終止。

## Synchronization

多線程的難點在於無法控制哪件事情先發生，舉例來說，兩個 thread 同時修改一個變數 `x`：
```c
int x = 10;
void* func1(void* arg) {
    x += 20;
    return NULL;
}
void* func2(void* arg) {
    x += 30;
    return NULL;
}
```

可以把 `+=` 這個動作拆成兩部份：計算 -> 賦值，有可能發生以下狀況：
1. 如果 `func1` 先計算完成得知新的 `x=30` ，再換 `func2` 計算新的 `x=40`，`func2` 接著更改 `x` 為 `40`，接著 `func1` 將 `x` 賦值為 `30`。
2. 如果 `func1` 先計算完成得知新的 `x=30`，接著更改 `x` 為 `30` ，再換 `func2` 計算新的 `x=50`，`func2` 接著更改 `x` 為 `50`。

CPU Scheduling 會影響結果，即所謂的 Race Condition，對於 multithread 這種平行程度很高的設計，我們需要一些機制來保證「存取並修改共用資料」這件事情，在 multithread 的環境下是「sequentially consistent」（順序一致的）的。

一段程式若會修改共用資料，且該段程式會被兩個以上執行緒同時執行，該段程式叫做 **Critical section** ，同常會導致 Race Condition。

這些機制常見為：mutex、conditional variable、rwlock、semaphore、spinlock 等。
### mutex

Mutex (Mutual Exclusion)，中文互斥鎖，用來確保某個資源在同一時間只有一個執行緒能存取。它有以下特點：
- 當 Mutex 被某個執行緒鎖上時，其他執行緒會阻塞，直到持有該鎖的執行緒釋放手中的鎖。
- 當 Mutex 被釋放時，所有在等待鎖的執行緒會一同競爭，在第一個執行序取得鎖後，其他執行緒會繼續阻塞。
- 只有取得 Mutex 鎖的執行緒能夠釋放鎖。

簡單比喻：想像有一個只有一把鑰匙的上鎖房間，門外有很多人（執行緒）會共同爭奪鑰匙，只有第一個搶到鑰匙的人可以開鎖進去房間，且房間一次只能容納一人。

用上面的例子來講解：
```c
int x = 10;
mutex_t mutex; // 宣告某個 mutex
void* func1(void* arg) {
    mutex.lock();  // 假設 func1 先上鎖
    x += 20;
    mutex.unlock();
    return NULL;
}
void* func2(void* arg) {
    mutex.lock();  // func1 已取得鎖，阻塞
    x += 30;
    mutex.unlock();
    return NULL;
}
```

若是 `func1` 先取得鎖，在 `func2` 嘗試 `mutex.lock()` 時會被阻塞，直到 `func1` 釋放鎖 `mutex.unlock()`，此時 `func2` 才會取得鎖並修改 `x`。因為在上鎖期間沒有其他 thread 能夠修改 `x` ，所以不會出現之前的情況一（`x=30`）。

```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_mutex_init(pthread_mutex_t *mutex, const pthread_mutexattr_t *attr);
int pthread_mutex_destroy(pthread_mutex_t *mutex);
```

`pthread_mutext_t` 是 mutex 在 unix 中的型別，有兩種方式可以初始化一個 mutex：
1. 對於靜態宣告的 mutex，使用 `pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;`
2. 對於動態宣告的 mutex，使用 `pthread_mutex_init(&mutex, NULL);` 

在 mutex 使用完後，用 `pthread_mutex_destory(&mutex);` 釋放。

```c
#include <pthread.h>
// all returns 0 if OK, error number on failure
int pthread_mutex_lock(pthread_mutext_t *mutex);
int pthread_mutex_trylock(pthread_mutext_t *mutex);
int pthread_mutex_unlock(pthread_mutext_t *mutex);
```

`pthread_mutex_lock` 與 `pthread_mutex_trylock` 都是用來取得鎖的。
如果指定的 mutex 已經被鎖上，那麼 `pthread_mutex_lock` 會阻塞直到鎖被釋放。
對一個已上鎖的 mutex 使用 `pthread_mutex_trylock` ，函式立即會回傳 `EBUSY`。

`pthread_mutex_unlock` 用來釋放持有的鎖，如果嘗試釋放不屬於目前執行緒的鎖，會產生 Undefined Behavior。

其中 `pthread_mutex_init` 可傳入第二個參數 `attr` ，傳入 `NULL` 使用預設的 Mutex 屬性。這些屬性包含：
- `pshared`：可設定為 `PTHREAD_PROCESS_PRIVATE` 與 `PTHREAD_PROCESS_SHARED`，若設定為 `SHARED` 則該 mutex 可以跨進程共用。預設為 `PRIVATE`。
- `robust`：可設定為 `PTHREAD_MUTEX_STALLED` 與 `PTHREAD_MUTEX_ROBUST`。預設為 `STALLED`。
	- 若設定為 `STALLED`，則當持有該 mutex 的執行緒未釋放鎖就退出，該鎖無法被其他執行緒釋放。
	- 若設定為 `ROBUST` ，則當持有該 mutex 的執行緒未釋放鎖就退出，其他執行緒嘗試持有鎖時會回傳 `EOWNERDEAD`，並且使用 `pthread_mutex_consistent` 來解鎖該 mutex。

用法與 thread 屬性大同小異：
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_mutexattr_init(pthread_mutexattr_t *attr);
int pthread_mutexattr_destroy(pthread_mutexattr_t *attr);
int pthread_mutexattr_getpshared(pthread_mutexattr_t *attr);
int pthread_mutexattr_setpshared(pthread_mutexattr_t *attr, int pshared);
int pthread_mutexattr_getrobust(pthread_mutexattr_t *attr, int *robustness);
int pthread_mutexattr_setrobust(pthread_mutexattr_t *attr, int robustness);
```

使用 mutex 要考慮會不會造成 Deadlock，以及鎖該設計的多細，如果程式只會存取一大塊資料中的一小段，那麼應該要給該段資料加上一個獨立的 mutex 嗎？還是整大塊資料共用一個 mutex 就好？

一個 mutex 掌管的範圍太大，可能會讓等待鎖的時間增加（如果 A 修改的區域與 B 完全不同，那 A 等待鎖沒意義），導致 multithread 的優勢沒發揮出來。
如果 mutex 細分太多，會讓上鎖與解鎖操作的開銷變得明顯，且程式的設計也變得更複雜且難以管控。
### rwlock

跳過，用 file record lock 的方式理解就好。

初始化與釋放：
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_rwlock_init(pthread_rwlock_t *rwlock, const pthread_rwlockattr_t *attr);
int pthread_rwlock_destroy(pthread_rwlock_t *rwlock);
```

操作 rwlock：
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_rwlock_rdlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_wrlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_unlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_tryrdlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_trywrlock(pthread_rwlock_t *rwlock);
```

### conditional variable

執行緒可能需要等待某個事件發生，比方說某個 flag 從 `false` 變成 `true`。如果只用 Mutex 搭配 `while` 迴圈不斷檢查條件，會浪費 CPU 資源。

Conditional Variable （簡稱 CV）就是為此而生的：讓執行緒在條件未滿足時阻塞（休眠），直到另一個執行緒改變狀態並發送通知將其喚醒，它必須搭配一個 mutex 使用。

POSIX 的 Conditional Variable 支援兩種操作： wait & notify。
- wait：原子性地釋放 `mutex` 並讓當前執行緒進入休眠。當被喚醒時，必須重新競爭並取得 `mutex` 後，才會從停止 wait 動作。
- notify：喚醒正在監聽該 CV 且休眠的執行緒。

notify 可以選擇喚醒其中一個正在休眠的執行緒（signal），或者喚醒所有與該 CV 相關的執行緒（broadcast）。

它必須與一個 Mutex 綁定，原因在於「檢查條件」與「進入休眠」這兩個動作之間存在 Race Condition。如果沒有鎖的保護，可能會發生 Lost Wake-up 問題：
1. 執行緒 A 檢查條件，發現條件不成立（例如 `flag == false`）。
2. 此時發生 Context Switch，切換到執行緒 B。
3. 執行緒 B 將 `flag` 設成 `true`，並呼叫 `notify()` 發送喚醒訊號（但此時 A 還沒阻塞）。
4. 切回執行緒 A，A 進入休眠狀態。結果就是 A 錯過了通知，可能永遠醒不過來。

換言之 mutex 的作用也可以說成：確保因為正確的條件醒來後，條件不會再改變。

**初始化與釋放：**
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_cond_init(pthread_cond_t *cond, const pthread_condattr_t *attr);
int pthread_cond_destroy(pthread_cond_t *cond);
```
與 mutex 相同，有兩種方式可以初始化一個 cv：
1. 對於靜態宣告的 cv，使用 `pthread_cond_t cond = PTHREAD_COND_INITIALIZER;`
2. 對於動態宣告的 cv，使用 `pthread_cond_init(&cond, NULL);` 

並用 `pthread_cond_destroy(&cond)` 釋放資源。

**`wait()` 操作：**
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_cond_wait(pthread_cond_t *cond, pthread_mutex_t *mutex);
int pthread_cond_timedwait(pthread_cond_t *cond, pthread_mutex_t *mutex, const struct timespec *tsptr);
```

`pthread_cond_wait` 阻塞目前的執行緒，並等待其他執行緒通知（notify）。
- 呼叫 `pthread_cond_wait` 時，必須要持有 `mutex` 的鎖，否則是 Undefined Behavior（因為它會釋放鎖）。
- 如果被 `cond` 阻塞，會自動釋放 `mutex` 鎖並進入休眠狀態
- 當收到通知時，會自動重新**嘗試**取得 mutex 鎖，如果該 mutex 鎖已經被鎖上，則再次進入休眠。否則取得鎖，並從 `pthread_cond_wait` 返回。

`pthread_cond_timedwait` 可傳入時間資訊，在指定的時間後立即返回。

**`notify()` 操作：**
```c
#include <pthread.h>
// the following returns 0 if OK, error number on failure
int pthread_cond_signal(pthread_cond_t *cond);
int pthread_cond_broadcast(pthread_cond_t *cond);
```

`pthread_cond_signal` 可以通知並喚醒至少一個因為 `cond` 阻塞的執行緒。
`pthread_cond_broadcast` 則通知並喚醒**所有**因為 `cond` 阻塞的執行緒。
如果目前沒有執行緒在因為 `cond` 阻塞，則兩個函式沒有作用。

經典的 producer-consumer 模式，`consumer` 等待 `flag` 變為 `true`：
```c
bool flag = false;
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
void* consumer(void* arg) {
    pthread_mutex_lock(&mutex);
    while (!flag) {
        pthread_cond_wait(&cond, &mutex); // release lock and block
    }
    // lock acquired now. do task
    pthread_mutex_unlock(&mutex);
}
void* producer(void* arg) {
    pthread_mutex_lock(&mutex);
    flag = true;
    pthread_mutex_unlock(&mutex);
    pthread_cond_signal(&cond);
}
```

轉化成流程圖：
![](cond-flow-diagram.png)

通常 Conditional Variable 會搭配一個 bool 條件使用來判斷是否某件事情發生了，因此從 `pthread_cond_wait` 返回不代表 bool 值為 `true`，僅僅表示有其他執行緒呼叫 `pthread_cond_signal` 而已。

當執行緒被喚醒後，bool 值不為 `true` 的情況叫做 Spurious Wakeup，通常來說有兩種狀況會產生 Spurious Wakeup：
1. 即使沒有執行緒呼叫 `signal/broadcast` 卻被喚醒
2. 被喚醒後並取得鎖的期間，bool 被設成 `false`（多發於 `broadcast`）

第一種情況原因是：系統確保「只有在收到訊號時才喚醒執行緒」開銷很高。系統為了讓 `pthread_cond_wait` 有比較低的開銷，允許 cv 不完全準確。還有可能因為接收到訊號後，該信號中斷 `pthread_cond_wait` 的執行並讓執行緒被喚醒。

第二種情況原因可以考慮以下程式，三個 thread 並行的狀態：
```c
void* thread1() {
    pthread_mutex_lock(&m);
    while (a != 0) pthread_cond_wait(&v, &m);
    pthread_mutex_unlock(&m);
}
void* thread2() {
    pthread_mutex_lock(&m);
    a = 0;
    pthread_mutex_unlock(&m);
    pthread_cond_signal(&v);
}
void* thread3() {
    pthread_mutex_lock(&m);
    a = 1;
    pthread_mutex_unlock(&m);
}
```

有可能執行流程是：
1. thread 2 修改 `a=0` 並釋放鎖
2. thread 3 取得鎖，修改 `a=1` 並釋放鎖
3. thread 2 喚醒 thread 1
4. thread 1 被喚醒，從 `pthread_cond_wait` 返回
5. thread 1 檢測 `a!=0` 繼續陷入休眠

在這個流程中，thread 1被喚醒了，但 `a!=0`，說明從 `pthread_cond_wait` 返回不等價條件成立。
source: #[Why does pthread_cond_wait have spurious wakeups?](https://stackoverflow.com/questions/8594591/why-does-pthread-cond-wait-have-spurious-wakeups)

所以就像在 producer-consumer 模式中所示範的，檢查條件是否成立不能使用 `if` 來檢查，必須使用 `while` 來防止 Spurious Wakeup 導致未預期的程式行為。

再來說說 producer 的部份，是該先 `signal` 還是該先 `unlock(mutex)`？
```c
pthread_cond_signal(&v);
pthread_mutex_unlock(&m);
// or?
pthread_mutex_unlock(&m);
pthread_cond_signal(&v);
```

第一種寫法（先 `signal`），會導致多餘的 context switch：
1. producer 呼叫 `signal` 喚醒 consumer
2. 切到 consumer 發現鎖還沒被釋放，開始等待鎖
3. 切回 producer 釋放鎖
4. 再次切到 consumer 並取得鎖

第二種寫法（後 `signal`）就沒有這個問題：
1. producer 先釋放鎖再呼叫 `signal`
2. 切到 consumer 取得鎖，繼續執行

但第二種寫法要注意的是，如果 consumer 在喚醒後立刻呼叫 `pthread_cond_destroy(&v)` ，如果發生 Spurious Wakeup：
1. producer 釋放鎖
2. consumer 因為 spurious wakeup 醒來，呼叫 `destroy(&v)`
3. producer 呼叫 `signal(&v)` ，那不炸了嗎？

簡而言之如果不考慮效能，那第一種寫法是相對比較安全的（但你不要寫 `destroy` 不就好了）。
### semaphore

semaphore ，中文號誌 / 訊號量，如果將 mutex 比喻成只有一把鑰匙的房間，semaphore 就是有很多把鑰匙的房間。

Semaphore 的本質是一個整數計數器，搭配兩個原子操作：
- **`wait()`：**
    - 嘗試取得資源，將計數器減 1（`count--`）。
    - 如果減完後 `count >= 0`，代表還有資源，執行緒順利通過並繼續執行。
    - 如果 `count < 0`（或原本就是 0），代表資源已滿，執行緒會進入阻塞狀態排隊等待，直到有人釋放資源。
- **`post()`：**
    - 釋放資源，將計數器加 1（`count++`）。
    - 如果有其他執行緒正在排隊等待，系統會喚醒其中一個。

**初始化與釋放：**
```c
#incldue <semaphore.h>
// Return 0 on success, -1 on error and set errno
int sem_init(sem_t *sem, int pshared, unsigned int value);
int sem_destroy(sem_t *sem);
```

`pshared` 是一個 bool 值，用來標示該 semaphore 能否在 process 間共用，而 `value` 則表示一開始計數器的值是多少（有幾把鑰匙）

**`wait()`與 `post()` 操作：**
```c
#incldue <semaphore.h>
// Return 0 on success, -1 on error and set errno
int sem_wait(sem_t *sem);
int sem_post(sem_t *sem);
```
### spinlock

mutex 能夠在等待鎖的時候進入阻塞狀態，此時不消耗 CPU 資源。相反的 spinlock 則不斷測試鎖的狀態，用一個迴圈等待鎖被釋放（spinning）。

spinlock 的優點在於：mutex 「進入睡眠」與「被喚醒」需要進行 context switch，開銷會比較大，通常需要幾微秒。如果 Critical Section 的程式碼非常短（例如只修改幾個變數，耗時僅數十奈秒），用 spinlock 的成本遠低於 context switch 的成本。

缺點也很明顯：等待期間 CPU 核心會維持 100% 使用率，不適合鎖定時間較長的操作，且在單核心系統上容易造成 deadlock。

**初始化與釋放：**
```c
#include <pthread.h>
// Return 0 on success, -1 on error and set errno
int pthread_spin_init(pthread_spinlock_t *lock, int pshared);
int pthread_spin_destroy(pthread_spinlock_t *lock);
```

**`lock()` 與 `unlock()` 操作：**
```c
#include <pthread.h>
// Return 0 on success, -1 on error and set errno
int pthread_spin_lock(pthread_spinlock_t *lock);
int pthread_spin_trylock(pthread_spinlock_t *lock);
int pthread_spin_unlock(pthread_spinlock_t *lock);
```
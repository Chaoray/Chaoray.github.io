---
title: SPFall2026 - Thread
description: ""
summary: ""
date: 2026-12-14
isCJKLanguage: true
categories: []
tags:
  - 筆記
draft: true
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
- `exeute == 0` 的使用時機：正常執行路徑已經手動釋放資源，只有在異常中斷（如被 `cancel`）時才需要觸發清理函式，最後將這些 handler 移除。

## Synchronization


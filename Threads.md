# Thread

Lightweight process in C. POSIX standard defines a pthread library interface for all operating systems.

Link with `-pthread` when compiling on Linux.

The syscall `pthread_create` creates thread. Once created, the thread executes as a function. So if the thread needs to be run indefinitely, it needs to be put in the infinite loop.

Example thread creation:

```c
#include <stdint.h>
#include <stdio.h>
#include <pthread.h>

void *thread_func(void *data)
{
    printf("in thread function\n");
    return NULL;
}

int main()
{
    int ret;
    pthread_t tid;

    ret = pthread_create(&tid, NULL, thread_func, NULL);
    if (ret != 0) {
        return -1;
    }

    printf("in main\n");

    pthread_join(tid, NULL);

    return 0;
}
```

## Using  Threads

**Thread CPU affinity**

## Locks

## Activating threads

## Usecases

# Thread pools


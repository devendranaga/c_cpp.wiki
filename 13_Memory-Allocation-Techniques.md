# C memory allocator

C library provides three APIs to perform memory allocation.

1. `malloc`: allocates memory
2. `calloc`: allocates and zeros the allocated memory
3. `realloc`: reallocate / expand the memory

Every allocation must be freed, otherwise it leads to memory leaks. Memory leaks leads to out of memory if the program runs for a longer duration.

Example malloc / free:

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int *a;

    a = malloc(sizeof(int));
    if (!a) {
        return -1;
    }

    *a = 10;

    printf("%p %d\n", a, *a);

    free(a);

    return 0;
}
```

Malloc prototype: `void *malloc(size_t length);`

`malloc` can fail and returns `NULL` on failure. Not checking the return value after the `malloc` call and de-referencing it causes program crash or a segfault.

Passing `NULL` to `free` is undefined behavior because some library functions accept and ignore the `NULL` and some would crash the program which called it.

Every time the program runs, the returned pointer from the `malloc` call will be new. The underlying memory allocator would return a free memory block available during the time of the call.

Allocating the array with malloc:

```c
int *a = malloc(sizeof(int) * 4); // 4 is the number of elements of the array

// elements of the array can be accessed in the way arrays are accessed

a[0] = 1;
a[1] = 2;
a[2] = 3;
a[3] = 4;
```

Out of bounds accesses silently results in memory access violations and results in unexpected behavior.

The allocated array is an integer array and can only hold 4 items. This means accessing anything out of the array bounds results in memory violation.

For example, setting `a[4] = 5` results in a memory violation.

# Linux memory allocator
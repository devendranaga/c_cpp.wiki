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

# Linux memory allocator
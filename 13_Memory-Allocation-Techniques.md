# C memory allocator

C library provides three APIs to perform memory allocation.

`malloc`: allocates memory
`calloc`: allocates and zeros the allocated memory
`realloc`: reallocate / expand the memory

Every allocation must be freed, otherwise it leads to memory leaks. Memory leaks leads to out of memory if the program runs for a longer duration.

# Linux memory allocator
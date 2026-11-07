# Pointers

Pointers store addresses of variables. These addresses can be virtual or real addresses based on the OS or the coding that is being done.

In general on a MMU less system such as Cortex-M or Cortex-R, these addresses are physical addresses.
On a MMU based system running Linux, these addresses are virtual addresses sometimes.

It is important to know this and the keyword `volatile` when discussing the pointers in depth.

## Pointer to arrays

Pointers can point to arrays and be accessed the same way as arrays.

```c
int array[5];
int *p;

p = array;
p = &array[0];

int i;

for (i = 0; i < 5; i ++) {
    printf("%d\n", p[i]);
}
```

Another approach,

```c
int i;

for (i = 0; i < 5; i ++) {
    printf("%d\n", *(p + i));
}
```

Allocating arrays using pointer,

```c
int *p;

p = calloc(1, sizeof(int) * 5); // 5 integers
if (!p) {
    return -1;
}

int i;

for (i = 0; i < 5; i ++) {
    p[i] = i;
}
```

Passing arrays to functions via pointers,

```c
void f(int *p)
{
    int i;

    for (i = 0; i < 5; i ++) {
        p[i] *= i;
    }
}

int main()
{
    int array[5] = {1, 2, 3, 4, 5};

    f(array);

    int i;
    for (i = 0; i < 5; i ++) {
        printf("%d\n", array[i]);
    }
    return 0;
}
```

## Pointer to strings

Strings are arrays of characters with `\0` termination.

```c
char str[] = "hello";
char *p = str;

printf("%s %s\n", str, p);
```

**Pointer to an array of strings**

```c
#include <stdint.h>
#include <stdio.h>

int main()
{
    char *strings[] = {
        "hello", "hi"
    };
    uint32_t i;
    char *ptr;

    for (i = 0; i < 2; i ++) {
        ptr = strings[i];

        printf("%s\n", ptr);
    }

    return 0;
}
```

The value in `[]` represents the number of items in the array not the string length. Setting `1` inside `[]` gives a segfault / memory access violation.

## Pointer to structures

```c
#include <stdio.h>

struct s {
    int i;
    char p[10];
};

int main()
{
    struct s s1 = {
        .i = 2,
        .p = "hello"
    };
    struct s *s_ptr = &s1;

    printf("%d %s\n", s_ptr->i, s_ptr->p);

    return 0;
}
```

**Pointer to an array of structures**

```c
#include <stdio.h>

struct s {
    int i;
    char r[10];
};

int main()
{
    struct s s_list[] = {
        {
            1, "hello_1"
        },
        {
            2, "hello_2"
        }
    };
    struct s *s_ptr;
    int i;

    for (i = 0; i < 2; i ++) {
        s_ptr = &s_list[i];

        printf("i=[%d] %d %s\n", i, s_ptr->i, s_ptr->r);
    }

    return 0;
}
```

## Pointer to functions

## Pointer to pointers

## Void pointer


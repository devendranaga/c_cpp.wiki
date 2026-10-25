# Arrays

`int a[5];` defines an array of 5 elements with index from 0 to 4. Not from 1 to 5.

`a[5]` leads to undefined behavior accessing the elements out of bounds.
`a[-1]` is invalid too.

Example array usage:

```c
int main()
{
    int a[5];
    int i;

    for (i = 0; i < 5; i ++) {
        a[i] = i;
    }

    for (i = 0; i < 5; i ++) {
        printf("a[%d] = %d\n", i, a[i]);
    }

    return 0;
}
```

The undefined behavior that comes with the out of bounds access can be checked first using `-Warray-bounds` argument to the `clang`.

Example out of bounds array access:

```c
#include <stdio.h>

int main()
{
    int a[5];
    int i;

    for (i = 0; i < 5; i ++) {
        a[i] = i;
    }

    for (i = 0; i < 5; i ++) {
        printf("a[%d] = %d\n", i, a[i]);
    }

    a[5] = 5;

    return 0;
}
```

Running `clang array.c -Warray-bounds` results in the compiler warning as follows.

```bash
array.c:16:5: warning: array index 5 is past the end of the array (that has type 'int[5]') [-Warray-bounds]
   16 |     a[5] = 5;
      |     ^ ~
array.c:5:5: note: array 'a' declared here
    5 |     int a[5];
      |     ^
1 warning generated.
```

**Adding array elements**

```c
int main()
{
    int a[5] = {1, 2, 3, 4, 5};
    int b[5] = {1, 0, 1, 0, 1};
    int r[5];
    int i;

    for (i = 0; i < 5; i ++) {
        r[i] = a[i] + b[i];
    }

    for (i = 0; i < 5; i ++) {
        printf("r[%d] = %d\n", i, r[i]);
    }

    return 0;
}
```

**2-D arrays**

**3-D arrays**

# Strings

Array of characters terminated with `NUL` or `\0`.

`char str[] = {'H', 'e', 'l', 'l', 'o', '\0'};`

**strlen**

The `my_strlen` function looks for the null termination (`\0`) and if its matched the loop terminates. The counter counts up in the loop until the condition in the loop fails.

Below is a sample implementation:

```c
str = "Hello";
count = 0;

while (*str) {
    count ++;
    str ++;
}
```

Otherways to do it more elegantly,

```c
str = "Hello";
count = 0;

while (str[count] != '\0') {
    count ++;
}
```

Assume that `count` is set to 0 in the beginning. `*str` is simply checked instead of comparing it against `*str != '\0'` because both are similar.

Example strlen program: https://godbolt.org/z/Mzo45Pq6c

**strcmp**

**strchr**

**strcpy**

## Array of structures

List of structures can be represented in an array format. See `structures` section in the wiki for more details on structures.

```c
struct item {
    int a;
    int r;
};

struct item items[20];
```

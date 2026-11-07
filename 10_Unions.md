# Unions

Unions help in choosing the types in the group.

```c
#include <stdio.h>

union u {
    int a;
    int b;
};

int main()
{
    union u u1;

    u1.a = 1;

    printf("u1.a %d u1.b %d\n", u1.a, u1.b);

    u1.b = 2;

    printf("u1.a %d u1.b %d\n", u1.a, u1.b);

    return 0;
}
```


**Unions with register access**

Most usecases are the unions with the register accesses when writing drivers.

The val is set, the results come inturn in the a and b. Setting `A0B0C0D0` follows value `a` in `C0D0` and `b` in `A0B0`.

```c
#include <stdint.h>
#include <stdio.h>

union a_reg {
    struct a_reg_data {
        uint32_t a:16;
        uint32_t b:16;
    } reg;

    uint32_t val;
};

int main()
{
    union a_reg a_data;

    a_data.val = 0xA0B0C0D0;

    printf("a_data.a [%x] a_data.b [%x]\n", a_data.reg.a, a_data.reg.b);

    return 0;
}
```
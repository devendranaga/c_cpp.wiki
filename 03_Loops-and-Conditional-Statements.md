# If .. else.. if else if..

**if**

```c
int a = 10;

// if condition checks if the value is non-zero
if (a) {
    printf("a is non zero\n");
}

// compare a against 10
if (a == 10) { ... }

a = -1;

// even if a is negative the check passes and the code inside if executes
if (a) {
    printf("a is non zero\n");
}

a = 0;

if (a) { // a is zero and if condition will not execute here
    printf("a is non zero\n");
}
```

**if else**

```c
int a = 4;

if (a % 2 == 0) {
    printf("even\n");
} else {
    printf("odd\n");
}
```

**if..else if**

```c
int a = 4;

if (a == 2) {
    printf("a is 2\n");
} else if (a == 3) {
    printf("a is 3\n");
} else if (a == 4) {
    printf("a is 4\n");
} else {
    printf("none of the values 2, 3 or 4\n");
}
```

# for

```c
for (initialization; comparison ; increment / decrement) {
    ...
}
```

Examples:

```c
for (int i = 0; i < 5; i ++) {
    printf("i = %d\n", i);
}
```

**Otherways to write the for loop**

```c
i = 0;
for (; i < 5; ) {
    printf("i = %d\n", i);
    i ++;
}
```

**decrement operation**

```c
for (i = 5; i > 0; i --) {
    printf("i = %d\n", i);
}
```

**Infinite loop**

```c
for (;;) {
    printf("Hello\n");
}
```

# while

Similar to for loop but only check. Initialization and post increment / decrement operations are not available.

Example while,

```c
int i = 0;

while (i < 5) {
    printf("i = %d\n", i);
    i ++;
}
```

Not having `i ++` there results in an infinite loop.

Valid expressions in `while` are similar to that of values in `for` condition.

```c
int i = 0;

while (i) {
    printf("i = %d\n", i);
    i ++;
}
```

similar to the `if` statement, the statement in the `while` loop never gets executed.

**Infinite loop:**

```c
int i = 0;

while (1) {
    printf("i = %d\n", i);
    i ++;
}
```

# do.. while

In `do.. while` it will execute first and then performs the checks. This means the loop runs exactly once at minimum.

**Example do.. while:**

```c
int i = 0;

do {
    printf("i = %d\n", i);
    i ++;
} while (i < 5);
```

Example code: https://godbolt.org/z/4c1Gq41M7

The code shown above where the `while` never executes, in here, the code executes in infinite loop.

```c
int i = 0;

do {
    printf("i = %d\n", i);
    i ++;
} while (i);
```

# switch

# goto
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

# do.. while

# switch

# goto
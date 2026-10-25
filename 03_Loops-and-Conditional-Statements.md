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


# for

# while

# do.. while

# switch

# goto
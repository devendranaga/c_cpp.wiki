# Structures

Structure holds various types together into one container. This helps organizing the variables that act on a common operation together.

Example:

```c
struct personal_details {
    char name[20];
    uint32_t age;
};
```

The above structure has a meaning to it about a person's details.

To declare the structure, simply do

```c
struct personal_details p;
```

There are many ways to initialize the structures,

```c
struct personal_details p;

strcpy(p.name, "hari");
p.age = 34;
```

or

```c
struct personal_details p = {
    .name = "Hari",
    .age = 34,
};
```

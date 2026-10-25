# Enums

Enums can define types.

```c
enum fruit_type {
    Apple,
    Orange,
    Guava,
};
```

Enums are integers, doing `sizeof(enum fruit_type)` results in 4 bytes.

First variable in the enum always starts with 0, unless otherwise they are assigned a value.
 
Example link: https://godbolt.org/z/xrj7Mzfsq

Assigning value to enum types,

```c
enum fruit_type {
    Apple = 1,
    Orange,
    Guava,
};
```

The values from `Orange` will start with 2 automatically. This means the variables count up by 1.

The type assignment can happen anywhere in the enum list.

Enums can be `typedef`ed as well.

```c
typedef enum ip_protocol {
    Icmp = 1,
    Tcp = 6,
    Udp = 17,
};

ip_protocol protocol = Tcp;
```

Enums does not require the type after them as well.

```c
enum {
    Icmp = 1,
    Tcp = 6,
    Udp = 17,
};

int protocol = Tcp;
```

Enumerations are generally signed integers. So to make it implicitly unsigned integer, the last element can be assigned to unsigned int max which is `0xFFFFFFFF`.

```c
enum {
    Apple = 1,
    Orange = 2,
    Banana = 0xFFFFFFFF
};
```




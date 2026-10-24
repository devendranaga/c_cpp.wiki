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

strcpy(p.name, "Hari");
p.age = 34;
```

or

```c
struct personal_details p = {
    .name = "Hari",
    .age = 34,
};
```

Arrays can be part of the structure as well.

```c
struct personal_detail_list {
    struct personal_details p[256];
    uint32_t num_details;
};
```

The above structure defines a structure which then contain an array of structures and an integer variable that informs how many such array items it contains.

## No named structs

```c
struct item {
    uint32_t id;
    struct {
        uint32_t inner;
    } r;
};
```

The internal structure does not need a name to reference it. To access the variable `inner` simply use,

```c
struct item i;
uint32_t inner = i.r.inner;
```

It is not required to define the inner structure variable `r` as well. Without defining it, the compilation works.
To access the variable `inner` in this case is,

```c
struct item i;
uint32_t inner = i.inner;
```

The optional use of this variable declaration would be useful when reading the code making the variable type mean more meaning.

## Packed structures and Alignment

```c
struct ingress_frame {
    uint8_t rx_buf[2048];
    uint16_t frame_len;
} __attribute__ ((__packed__));
```

When defining packed for the `typedef` declare it as follows:

```c
typedef struct ingress_frame __attribute__ ((__packed__)) {
    uint8_t rx_buf[2048];
    uint16_t frame_len;
};
```

Example of an Aligned structure,

```c
struct ip_hdr {
    uint32_t version:4;
    uint32_t ihl:4;
    uint32_t dscp:6;
    uint32_t ecn:2;
    uint16_t total_len;
    uint16_t id;
    uint16_t flags_fragoff;
    uint8_t ttl;
    uint8_t protocol;
    uint16_t chksum;
    uint32_t src_ipaddr;
    uint32_t dst_ipaddr;
} __attribute__ ((aligned(32)));
```

Running `sizeof(struct ip_hdr)` returns 32 bytes instead of 20. Example test: https://godbolt.org/z/ae6xxK7ne

**Usecases:**

1. Alignment to a cacheline size prevents false sharing by other parts of the code / programs. This helps maximize the performance of the program by using the data structure directly from the cache instead of fetching it from the RAM or other intermediate storage.

2. Some architectures such as Cortex-M7 or Cortex-R52 require the variable sizes must be multiples of word (4 bytes). Not aligning to the word boundary would result in a data abort exception.

3. Some architectures provide the performance optimizations such as special instructions that can operate on a word or double word aligned data byte order.

4. DMA controllers require the buffers to be aligned multiples of the word / DMA beat length bytes.



## Bit fields

```c
struct tcp_flags {
    uint32_t ecn:1;
    uint32_t syn:1;
    uint32_t fin:1;
    uint32_t ece:1;
    uint32_t urg:1;
    uint32_t ack:1;
    uint32_t psh:1;
};
```

Running `sizeof(struct tcp_flags)` on an AARCH64 gcc gives 4 bytes because the compiler aligns the structure to the architecture width by adding the unused pad bits to round to 32 bits.

Adding packed on the above structure returns 1 byte.

Example test: https://godbolt.org/z/7d4Yqqbf9


## Structures that refer themselves

Structure of same type can be placed in the same structure with a pointer.

```c
struct ingress_frame {
    uint8_t rx_bytes[2048];
    uint16_t rx_len;

    struct ingress_frame *next;
};
```

Defining the variable instead of a pointer would have the compiler resolve the type of the next variable. Without the type deduction the compiler cannot allocate memory for this variable. Declaring the `next` field as a variable would then mean that its a recursion and that the `next` can contain further of such types as infinitely possible. Example of compiler failure: https://godbolt.org/z/39Gc766bs

Pointers are 8 bytes on 64 bits and 4 bytes on 32 bits architectures and so the type deduction is not really required if the `next` becomes a pointer.

The usecases of self referential structures are with data structures such as lists, queues, stacks, and trees. We will not cover these in this wiki.






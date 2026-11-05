# Sockets

## Creating socket

Prototype:

```c
int socket(int domain, int type, int protocol); 
```

| S.No | Domain | Type |
|------|--------|----------|
| 1 | `AF_INET` | `SOCK_STREAM`, `SOCK_DGRAM` |
| 2 | `AF_INET6` | `SOCK_STREAM`, `SOCK_DGRAM` |
| 3 | `AF_UNIX` | `SOCK_STREAM`, `SOCK_DGRAM` |

Protocol is kept 0 in most cases.


## Socket options

| S.No | socket option | purpose |
|------|---------------|---------|
| 1 | `SOL_SOCKET` | `SO_REUSEADDR` |

## TCP sockets

**Client API:**

```c
int server_connect(uint16_t port)
{
    int fd;
    int ret;

    // create socket
    fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) {
        return -1;
    }

    struct sockaddr_in servaddr;

    servaddr.sin_family = AF_INET;
    servaddr.sin_port = htons(port);
    servaddr.sin_addr.s_addr = htonl(INADDR_ANY);

    ret = connect(fd, (struct sockaddr *)&servaddr, sizeof(servaddr));
    if (ret < 0) {
        goto err;
    }

    return fd;

err:
    if (fd > 0) {
        close(fd);
    }

    return -1;
}
```

## UDP sockets

## Threaded based connection management

## Unix domain sockets



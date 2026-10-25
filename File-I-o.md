# C File I/O

The header `stdio.h` contains the file operation APIs.

`fopen` will open the given file, it also contains a mode variable.

| S.No | Mode | Description |
|------|------|-------------|
| 1 | `r` | read operation |
| 2 | `w` | write operation |
| 3 | `a` | append operation |
| 4 | `rb` | read binary operation |
| 5 | `wb` | write binary operation |

`fopen` returns a file pointer.

Prototype: `FILE *fopen(const char *filename, const char *mode);`

`fclose` closes the file. It accepts the file pointer.

Prototype: `void fclose(FILE *fp);`

`fgets` reads the file contents into the buffer from the file pointer.

Prototype: `void *fgets(char *str, size_t size, FILE *fp);`

Example file read:

```c
#include <stdio.h>
#include <string.h>

int main()
{
    FILE *fp;

    fp = fopen("fileio.c", "r");
    if (!fp) {
        return -1;
    }

    char str[512];

    while (fgets(str, sizeof(str), fp)) {
        printf("%s", str);
    }

    fclose(fp);
    return 0;
}
```

# Linux File I/O

## Linux file syscalls

## Linux mmap based file operations

## Stat syscall

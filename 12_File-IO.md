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

Example **file read**:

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

Observe that here `fgets` is used to only check the `NULL` validity and if its not null, the the buffer is used to print on the screen. If the `fgets` returns `NULL` the while statement breaks and the file is closed with `fclose`.

Example **file write**:

```c
#include <stdio.h>

int main()
{
    FILE *fp;

    fp = fopen("./test", "w");
    if (!fp) {
        return -1;
    }

    fprintf(fp, "Hello\n");

    fclose(fp);

    return 0;
}
```

Observe that we can use `fprintf` to write to the file.

`fprintf` takes `FILE *` argument and accepts variable number of arguments. Alternatively `fprintf(stderr, "Hello\n");` prints the text on the console.

There are 3 handles to handle the console that process owns.

1. `stdin` : refers to the input stream.
2. `stdout` : refers to the output stream. The underlying library / OS will buffer the stream before writing to the stream.
3. `stderr` : refers to the output stream but no buffering. The data that's written will directly appear on the console.

# Linux File I/O

## Linux file syscalls

## Linux mmap based file operations

## Stat syscall

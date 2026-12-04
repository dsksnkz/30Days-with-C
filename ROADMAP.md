# Roadmap: Days 8–30 (Detailed C Tutorial)

Each day covers the core concepts, a practical code example, and a hands-on build task. Use [cppreference](https://en.cppreference.com/w/c) or *C Programming: A Modern Approach* (K. N. King) alongside these lessons.

**Compiler Flags:** Keep compiling with `-Wall -Wextra`. From Day 11 onward, add `-g -fsanitize=address,undefined` during testing to catch memory leaks and undefined behavior immediately. *(On Windows with MSYS2, sanitizers aren't available; use WSL or test carefully.)*

---

## Week 2: Pointers, Structs, and Memory

### Day 8: Pointers
Every variable lives at a specific numeric address in memory. A **pointer** is a variable that stores a memory address rather than a direct value.

* **`&` (Address-of operator):** Returns the memory address of a variable (`&x`). `scanf("%d", &x)` requires `&` so it knows where in memory to write user input.
* **`*` (Dereference operator):**
  1. In a declaration (`int *p`), it declares `p` as a pointer to an `int`.
  2. In an expression (`*p = 10`), it accesses the value stored at the address inside `p`.
* **`NULL`:** Represents a pointer pointing to nothing. Initialize unused pointers to `NULL` and always check for `NULL` before dereferencing to avoid segmentation faults.

```c
#include <stdio.h>

void add_ten(int *n) {
    if (n == NULL) return;
    *n = *n + 10; // Modifies the original variable via its address
}

int main(void) {
    int x = 5;
    int *p = &x;

    printf("Address: %p | Value: %d\n", (void *)p, *p);
    *p = 20;
    add_ten(&x);
    printf("x is now: %d\n", x); // Prints 30
    return 0;
}
```

**Build:** Write `swap(int *a, int *b)` to swap two variables in `main`, and `min_max(int arr[], int n, int *min, int *max)` to return both the smallest and largest values in an array via pointers.

---

### Day 9: Pointers and Arrays
When passed to a function, an array name **decays** into a pointer to its first element (`&arr[0]`).

* **Pointer Arithmetic:** Adding `1` to a pointer (`p + 1`) advances the memory address by `sizeof(*p)` bytes (e.g., 4 bytes for `int`, 1 byte for `char`) to reach the next element.
* **Passing Array Length:** Inside a function, `sizeof(arr)` returns the size of a pointer (8 bytes on 64-bit systems), not the array. Always pass the element count `n` alongside an array.
* **Strings & `const`:** A C string is a `char` array terminated by `'\0'`. Use `const char *s` when a function only reads a string to prevent accidental edits.

```c
#include <stdio.h>

void print_chars(const char *str) {
    while (*str != '\0') {
        printf("%c ", *str);
        str++; // Advances 1 byte to the next char
    }
    printf("\n");
}

int main(void) {
    int nums[3] = {10, 20, 30};
    int *p = nums;
    printf("Second item: %d\n", *(p + 1)); // Equivalent to nums[1]
    print_chars("Hello");
    return 0;
}
```

**Build:** Implement `my_strlen`, `my_strcpy`, and `my_strcmp` using only pointers (`*p`, `p++`) and zero `[]` brackets. Verify their behavior against `<string.h>`.

---

### Day 10: Structs
A `struct` groups related variables of different types under one custom data type.

* **`typedef struct`:** Creates an alias so you can declare variables as `Book b;` instead of `struct Book b;`.
* **`.` vs `->`:** Use `.` when accessing members of a struct value (`b.year`), and `->` when accessing members through a struct pointer (`ptr->year`, shorthand for `(*ptr).year`).

```c
#include <stdio.h>
#include <string.h>

typedef struct {
    char title[100];
    int year;
} Book;

void update_year(Book *b, int new_year) {
    b->year = new_year; // Pointer access
}

int main(void) {
    Book library[2];
    strcpy(library[0].title, "The C Programming Language");
    library[0].year = 1978; // Direct value access

    update_year(&library[0], 1988);
    printf("%s (%d)\n", library[0].title, library[0].year);
    return 0;
}
```

**Build:** Create an array of 5 `Book` structs. Print all of them, find the oldest book, and sort the array by `year` using a loop.

---

### Day 11: Dynamic Memory
Local variables live on the **stack** and vanish when their function returns. When data size isn't known until runtime, allocate memory on the **heap** using `<stdlib.h>`.

* **`malloc(size_t bytes)`:** Allocates uninitialized memory.
* **`calloc(size_t count, size_t size)`:** Allocates memory for an array and initializes all bytes to zero.
* **`realloc(void *ptr, size_t new_bytes)`:** Resizes an existing allocation. Always assign the result to a temporary pointer first so you don't lose the original block if `realloc` returns `NULL`.
* **`free(void *ptr)`:** Releases heap memory. Every `malloc`/`calloc` needs exactly one `free`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *arr = malloc(3 * sizeof(int));
    if (!arr) return 1;

    for (int i = 0; i < 3; i++) arr[i] = (i + 1) * 10;

    int *temp = realloc(arr, 5 * sizeof(int));
    if (!temp) {
        free(arr);
        return 1;
    }
    arr = temp;
    arr[3] = 40;
    arr[4] = 50;

    free(arr);
    arr = NULL; // Avoid dangling pointers
    return 0;
}
```

**Build:** Ask the user how many numbers to store, `malloc` that exact count, fill it, print the average, and `free` it. Run with `-fsanitize=address` or `valgrind` to confirm zero leaks.

---

### Day 12: Strings, Safely
Writing past the end of a fixed buffer causes a **buffer overflow**, corrupting adjacent memory. Never use `gets()` or unbounded `scanf("%s", buf)`.

* **`fgets(buf, sizeof(buf), stdin)`:** Safely reads up to `sizeof(buf) - 1` characters. Strip the trailing newline via `buf[strcspn(buf, "\n")] = '\0';`.
* **`snprintf(buf, sizeof(buf), fmt, ...)`:** Formats strings safely within buffer bounds.
* **`strtol(str, &endptr, 10)`:** Converts text to a `long` integer while checking `endptr` and `errno` for invalid characters or overflow.
* **`strstr` & `strtok`:** `strstr(haystack, needle)` finds a substring; `strtok(str, delim)` splits a string into tokens in-place.

```c
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>

int read_int(const char *prompt) {
    char buf[64];
    while (1) {
        printf("%s", prompt);
        if (!fgets(buf, sizeof(buf), stdin)) continue;

        errno = 0;
        char *endptr;
        long val = strtol(buf, &endptr, 10);

        if (endptr == buf || (*endptr != '\n' && *endptr != '\0') || errno == ERANGE) {
            printf("Invalid integer. Try again.\n");
            continue;
        }
        return (int)val;
    }
}
```

**Build:** Build and test `read_int(const char *prompt)` so it loops until the user enters a valid integer. Reuse this helper in future projects.

---

### Day 13: Multi-file Programs and Make
Splitting large programs into modules speeds up compilation and keeps code organized.

* **Header Files (`.h`):** Hold struct definitions and function declarations. Wrap them in **include guards** (`#ifndef`, `#define`, `#endif`) to prevent duplicate definitions.
* **Source Files (`.c`):** Hold function implementations. Functions marked `static` are private to that `.c` file.
* **`Makefile`:** Automates builds. Command lines under targets must start with a literal **Tab** character.

```c
// book.h
#ifndef BOOK_H
#define BOOK_H

typedef struct {
    char title[100];
    int year;
} Book;

void print_book(const Book *b);

#endif
```

```makefile
# Makefile
CC = gcc
CFLAGS = -Wall -Wextra -g

app: main.o book.o
	$(CC) $(CFLAGS) -o app main.o book.o

main.o: main.c book.h
	$(CC) $(CFLAGS) -c main.c

book.o: book.c book.h
	$(CC) $(CFLAGS) -c book.c

clean:
	rm -f *.o app
```

**Build:** Move your `Book` struct and functions into `book.h` and `book.c`, keep `main` in `main.c`, and compile with `make`.

---

### Day 14: Project — Library Management System
Combine Week 2 concepts into a multi-file application (`library.h`, `library.c`, `main.c`, `Makefile`):

1. **Structs:** `Book` (`title`, `author`, `is_borrowed`) and `Library` (`Book *books`, `size_t count`, `size_t capacity`).
2. **Dynamic Growth:** Initialize `capacity` to `4` with `malloc`. Whenever `count == capacity`, double `capacity` using `realloc`.
3. **Menu Features:** Use `read_int` to drive a menu supporting:
   * **Add** a book
   * **Borrow** a book (reject if `is_borrowed == 1`)
   * **Return** a book
   * **List** all books
   * **Search** books by title using `strstr`
4. **Cleanup:** Free `lib->books` on exit and verify zero leaks with AddressSanitizer.

---

## Week 3: Files and Data Structures

### Day 15: File I/O
C interacts with files through `FILE *` streams from `<stdio.h>`.

* **`fopen(path, mode)` & `fclose(fp)`:** Open files in `"r"` (read), `"w"` (write/overwrite), or `"a"` (append) mode. Always check if `fopen` returns `NULL`.
* **Reading & Writing:** Use `fprintf` to write formatted text, and `fgets` (preferred for line-by-line reading) or `fscanf` to read.
* **Dates:** Use `time(NULL)`, `localtime()`, and `strftime()` from `<time.h>` to format timestamps.

```c
#include <stdio.h>
#include <time.h>

int main(void) {
    FILE *fp = fopen("journal.txt", "a");
    if (!fp) {
        perror("fopen");
        return 1;
    }

    time_t now = time(NULL);
    char date[32];
    strftime(date, sizeof(date), "%Y-%m-%d %H:%M", localtime(&now));

    fprintf(fp, "[%s] Learned C File I/O.\n", date);
    fclose(fp);
    return 0;
}
```

**Build:** Build a CLI journal that appends a timestamped entry to `journal.txt` and can read back and print all stored entries.

---

### Day 16: Linked Lists
A **linked list** stores elements in heap-allocated nodes, where each node points to the next. Unlike arrays, insertions and deletions don't require shifting elements.

* **Node Structure:** Contains data and a `struct Node *next` pointer. The last node points to `NULL`.
* **Operations:** Always update head/prev pointers carefully when inserting or deleting, and traverse the list to `free` every node individually on exit.

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

Node *push_front(Node *head, int val) {
    Node *n = malloc(sizeof(Node));
    if (!n) return head;
    n->data = val;
    n->next = head;
    return n;
}

void free_list(Node *head) {
    while (head) {
        Node *tmp = head->next;
        free(head);
        head = tmp;
    }
}
```

**Build:** Build a to-do list backed by a singly linked list supporting adding tasks, removing a task by its list number, and printing all tasks. Verify zero memory leaks.

---

### Day 17: Enums, Unions, and Bits
C provides low-level tools for state representation and bit-level manipulation.

* **`enum`:** Assigns readable names to integer constants (`enum State { IDLE, RUNNING, ERROR };`), pairing cleanly with `switch` statements.
* **`union`:** Stores different data types in the *same* memory location (sized to its largest member). Only one member is valid at a time.
* **Bitwise Operators:**
  * `&` (AND): Test or clear bits (`flags & READ`)
  * `|` (OR): Set bits (`flags |= WRITE`)
  * `^` (XOR): Toggle bits (`flags ^= EXEC`)
  * `~` (NOT): Invert all bits
  * `<<` / `>>`: Shift bits left or right (`1 << 2` equals `4`)

```c
#include <stdio.h>

enum Permission {
    PERM_READ  = 1 << 0, // 001 (1)
    PERM_WRITE = 1 << 1, // 010 (2)
    PERM_EXEC  = 1 << 2  // 100 (4)
};

int main(void) {
    unsigned int perms = 0;
    perms |= PERM_READ | PERM_WRITE; // Set read and write
    perms &= ~PERM_WRITE;            // Clear write

    if (perms & PERM_READ) printf("Read enabled\n");
    return 0;
}
```

**Build:** Create a permissions manager storing read, write, and execute flags in one `unsigned int`, with functions to set, clear, toggle, and check each flag.

---

### Day 18: Function Pointers and Sorting
A **function pointer** stores the memory address of executable code, allowing functions to be passed as arguments (callbacks).

* **Syntax:** `int (*cmp)(const void *, const void *)` declares a pointer to a function taking two `const void *` arguments and returning an `int`.
* **`qsort` & `bsearch`:** Standard library algorithms in `<stdlib.h>` that accept a comparator function returning `< 0` if `a < b`, `0` if `a == b`, and `> 0` if `a > b`.

```c
#include <stdio.h>
#include <stdlib.h>

int cmp_ints(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y); // Safe comparison without integer overflow
}

int main(void) {
    int arr[] = {42, 7, 19, 3};
    size_t n = sizeof(arr) / sizeof(arr[0]);

    qsort(arr, n, sizeof(int), cmp_ints);

    int key = 19;
    int *found = bsearch(&key, arr, n, sizeof(int), cmp_ints);
    if (found) printf("Found: %d\n", *found);
    return 0;
}
```

**Build:** Sort an array of `Book` structs by title and then by year using `qsort` with two comparator functions, then search for a book title using `bsearch`.

---

### Day 19: Hash Tables
A **hash table** maps keys (like strings) to array indices for O(1) average-time lookups.

* **Hash Function:** Converts a key into an integer, then applies `% TABLE_SIZE` (e.g., the classic `djb2` algorithm).
* **Collision Resolution (Chaining):** When two keys hash to the same bucket index, store them in a linked list at that bucket.

```c
#include <stddef.h>

unsigned long hash_djb2(const char *str) {
    unsigned long hash = 5381;
    int c;
    while ((c = (unsigned char)*str++)) {
        hash = ((hash << 5) + hash) + c; // hash * 33 + c
    }
    return hash;
}
```

**Build:** Build a word frequency counter that reads a text file, inserts/increments words in a custom hash table with chaining, extracts all entries, sorts them with `qsort`, and prints the top 10 most frequent words.

---

### Day 20: Binary Files and Command-Line Arguments
Programs receive command-line arguments through `main`'s parameters, and can read/write raw bytes directly without text formatting overhead.

* **`argc` and `argv`:** `argc` is the argument count; `argv` is an array of strings where `argv[0]` is the program name.
* **Binary Mode:** Open files with `"rb"` and `"wb"` (critical on Windows to prevent newline translation). Use `fread` and `fwrite` to read/write raw memory blocks or structs.

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "Usage: %s <source> <dest>\n", argv[0]);
        return 1;
    }

    FILE *src = fopen(argv[1], "rb");
    FILE *dst = fopen(argv[2], "wb");
    if (!src || !dst) return 1;

    char buf[4096];
    size_t bytes;
    while ((bytes = fread(buf, 1, sizeof(buf), src)) > 0) {
        fwrite(buf, 1, bytes, dst);
    }

    fclose(src);
    fclose(dst);
    return 0;
}
```

**Build:** Implement your own `copy <source> <dest>` CLI utility that copies any text or binary file in chunks and validates `argc`.

---

### Day 21: Project — Expense Tracker
Build a persistent CLI expense manager:

1. **Data Model:** Dynamic array of `Expense` structs (`date`, `category`, `amount`).
2. **Features:** Add expense, list expenses, delete expense, and calculate spending totals per category.
3. **CSV Persistence:** Save records to `expenses.csv` on exit/change using `fprintf`, and parse them back on startup with `fgets` + `strtok`/`strtod`. Gracefully handle a missing or empty file on first run without crashing.

---

## Week 4: Professional Tools

### Day 22: Debugging with GDB
Debuggers let you inspect live program state instead of littering code with `printf`. Compile with `-g` to embed debug symbols. *(On macOS, `lldb` provides equivalent commands.)*

* **`break main` / `break file.c:25`:** Pause execution at a function or line.
* **`run`:** Start the program under the debugger.
* **`next` (`n`) vs `step` (`s`):** `next` executes the current line (stepping *over* function calls); `step` steps *into* function calls.
* **`print var` (`p var`):** Inspect variable or pointer values (`p *ptr`).
* **`backtrace` (`bt`):** Displays the call stack when a crash/segfault occurs, pinpointing the exact crashing line.
* **`watch var`:** Pauses execution whenever `var` changes value.

**Build:** Intentionally introduce three bugs (e.g., a `NULL` dereference, an off-by-one loop, and an uninitialized pointer) into test programs, and diagnose each using only `gdb` or `lldb`.

---

### Day 23: Testing
Automated unit tests verify that core logic works and stays working as you refactor.

* **`<assert.h>`:** `assert(condition)` aborts the program with the file and line number if `condition` evaluates to false (`0`).
* **Edge Cases:** Always test empty inputs (`0` elements), single-element collections, boundary values, and invalid inputs.

```c
#include <assert.h>
#include <stdio.h>

int add(int a, int b) { return a + b; }

void test_add(void) {
    assert(add(2, 3) == 5);
    assert(add(-1, 1) == 0);
    assert(add(0, 0) == 0);
}

int main(void) {
    test_add();
    printf("All tests passed!\n");
    return 0;
}
```

**Build:** Write a `test.c` suite testing your Day 21 expense tracker's logic (adding, deleting, category totals, empty list edge cases) and add a `make test` target to your `Makefile`.

---

### Day 24: CMake and Libraries
**CMake** generates native build files (Makefiles, Ninja, Xcode, Visual Studio) across platforms from one configuration file.

* **External Libraries:** Link libraries using `-l` in GCC (e.g., `-lm` for `<math.h>`), or `target_link_libraries(app PRIVATE m)` in CMake.

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.15)
project(LibraryApp C)

set(CMAKE_C_STANDARD 11)
add_compile_options(-Wall -Wextra)

add_executable(library_app main.c library.c)
target_link_libraries(library_app PRIVATE m)
```

Build commands:

```bash
cmake -B build
cmake --build build
```

**Build:** Migrate your Day 14 Library Management System from `Makefile` to `CMakeLists.txt`, and add a statistics feature that uses `sqrt()` from `<math.h>`.

---

### Day 25: SQLite
Embedded SQL databases give your C programs ACID-compliant storage without flat-file parsing bugs.

* **Core SQL:** `CREATE TABLE`, `INSERT INTO`, `SELECT`, `UPDATE`, `DELETE`.
* **SQLite C API (`<sqlite3.h>`):**
  * `sqlite3_open`: Open/create a `.db` file.
  * `sqlite3_prepare_v2`: Compile a parameterized SQL query (`?` placeholders).
  * `sqlite3_bind_*`: Safely bind C variables to placeholders (prevents SQL injection).
  * `sqlite3_step`: Execute the statement or fetch the next row (`SQLITE_ROW` / `SQLITE_DONE`).
  * `sqlite3_finalize` & `sqlite3_close`: Clean up resources.

```c
#include <sqlite3.h>
#include <stdio.h>

void insert_expense(sqlite3 *db, const char *cat, double amount) {
    const char *sql = "INSERT INTO expenses (category, amount) VALUES (?, ?);";
    sqlite3_stmt *stmt;

    if (sqlite3_prepare_v2(db, sql, -1, &stmt, NULL) != SQLITE_OK) return;
    sqlite3_bind_text(stmt, 1, cat, -1, SQLITE_STATIC);
    sqlite3_bind_double(stmt, 2, amount);

    sqlite3_step(stmt);
    sqlite3_finalize(stmt);
}
```

**Build:** Replace the CSV storage in your expense tracker with SQLite (`expenses.db`), linking `-lsqlite3`.

---

### Day 26: Sockets
Network communication in C uses POSIX sockets (`<sys/socket.h>`, `<netinet/in.h>`, `<unistd.h>`). *(On Windows, use WSL for POSIX socket compatibility.)*

* **Server Lifecycle:**
  1. `socket()`: Create a TCP socket (`AF_INET`, `SOCK_STREAM`).
  2. `bind()`: Attach the socket to an IP address and port (e.g., `htons(8080)`).
  3. `listen()`: Mark the socket as passive to accept incoming connections.
  4. `accept()`: Block until a client connects, returning a new client file descriptor.
  5. `recv()` / `send()`: Exchange bytes with the client.
  6. `close()`: Tear down the connection.

```c
// Core TCP server setup snippet
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
int opt = 1;
setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

struct sockaddr_in addr = {
    .sin_family = AF_INET,
    .sin_addr.s_addr = INADDR_ANY,
    .sin_port = htons(8080)
};

bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
listen(server_fd, 10);
```

**Build:** Build a TCP echo server on port `8080` that reads incoming text with `recv` and echoes it back with `send`. Test it using `nc localhost 8080`.

---

### Day 27: Project — Tiny Web Server
HTTP is plain text sent over TCP sockets.

1. **Parse Request:** Read the first line of the client's request (e.g., `GET /index.html HTTP/1.1`) using `sscanf`.
2. **Path Safety:** Reject paths containing `..` to prevent directory traversal attacks.
3. **Send Response:**
   * If the file exists, read its contents and reply with:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: <size>

<body>
```

   * Otherwise, return `HTTP/1.1 404 Not Found\r\nContent-Length: 9\r\n\r\nNot Found`.
4. **Test:** Serve an `index.html` file and open `http://localhost:8080` in your browser.

---

## Final Stretch: Capstone

### Day 28: Design & Scaffolding
Design a full-stack C Task Manager backed by SQLite and served over your Day 27 HTTP server.

* **Module Layout:**
  * `db.h` / `db.c`: SQLite initialization and prepared statement helpers.
  * `tasks.h` / `tasks.c`: Task CRUD operations (`add_task`, `list_tasks`, `complete_task`, `delete_task`).
  * `http.h` / `http.c`: Request routing (`GET /`, `POST /add`, `POST /complete`, `POST /delete`) and HTML response rendering.
  * `main.c` & `CMakeLists.txt`: Entry point and build configuration.

**Build:** Create the project structure, initialize the SQLite `tasks` table, and implement adding and listing tasks.

---

### Day 29: Complete Features & Hardening
Connect the HTTP routes to your database layer:

1. **Web Interface:** Render an HTML form to submit new tasks and action buttons/forms to mark tasks complete or delete them.
2. **Input Validation:** Check `Content-Length`, decode URL-encoded form fields safely, and handle malformed requests without crashing.
3. **Verification:** Write unit tests for `tasks.c` and run the entire server under `-fsanitize=address,undefined` while exercising every browser action.

---

### Day 30: Ship It
Polish the capstone for public release:

1. **Zero Warnings:** Ensure `-Wall -Wextra -Werror` compiles cleanly with zero warnings.
2. **Documentation:** Write a clear `README.md` covering dependencies (`cmake`, `sqlite3`), build instructions for Linux/macOS/WSL, and sample screenshots or `curl` commands.
3. **Publish:** Initialize a Git repository, add a `.gitignore` (excluding `build/` and `*.db`), and push your project to GitHub.

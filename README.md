# assignment2
# CSE233 – Assignment 2

---

## 1. Getting Started

Create a working folder:

bash
mkdir CSE233_Assignment2
cd CSE233_Assignment2


---

## 2. Process Creation Example

Create the file:

bash
nano process_creation.c


Add:

c
#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("Child process running (PID: %d)\n", getpid());
    } else if (pid > 0) {
        printf("Parent process running (PID: %d)\n", getpid());
    } else {
        printf("fork() failed!\n");
    }

    return 0;
}


Compile and run:

bash
gcc process_creation.c -o process_creation
./process_creation


---

## 3. Background Processes

Run a command in the background:

bash
sleep 300 &


Useful commands:

| Action | Command |
|--------|---------|
| See background jobs | jobs |
| Find PID | ps aux | grep sleep |
| Pause process | kill -STOP PID |
| Resume process | kill -CONT PID |
| Kill process | kill PID |

---

## 4. Linking Example (Two C Files)

### file1.c

bash
nano file1.c


c
#include <stdio.h>

void hello() {
    printf("Hello from file1!\n");
}


### file2.c

bash
nano file2.c


c
void hello();

int main() {
    hello();
    return 0;
}


### Compile and link:

bash
gcc -c file1.c -o file1.o
gcc -c file2.c -o file2.o
gcc file1.o file2.o -o linked_program


Run:

bash
./linked_program


---

## 5. Loader Example Using ldd

Create:

bash
nano simple_program.c


c
#include <stdio.h>

int main() {
    printf("This is a simple program.\n");
    return 0;
}


Compile:

bash
gcc simple_program.c -o simple_program


Check linked shared libraries:

bash
ldd simple_program


You will typically see:

- libc.so.6 — Standard C library  
- ld-linux-x86-64.so.2 — Dynamic loader  
- linux-vdso.so.1 — Virtual dynamic shared object  

---

## 6. Makefile

Create:

bash
nano Makefile


Paste:

make
CC = gcc

all: process link loader

process:
	$(CC) process_creation.c -o process_creation

link:
	$(CC) file1.c file2.c -o linked_program

loader:
	$(CC) simple_program.c -o simple_program

clean:
	rm -f process_creation linked_program simple_program *.o


Build everything:

bash
make


---

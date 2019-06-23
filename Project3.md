# [](#header-1)<span style="color:#088A08"> *Operating System Project3: Light-weight Process :computer:* </span>

## *Design Goal 🥅*
The goal of this project is to create LWP similar to pthread for xv6.

<br><br><br>

## *The First Millestone: Design Basic LWP Operations :green_book:*

<br>

### a) Process / Thread
  1. Process: a running program
  2. Thread: working flows in a single process
  3. The difference between process/thread: a process has its own address space, while a thread shares the address space except for the stack. 

<br>

### b) POSIX Thread
  1. `pthread_create`: Create a new thread.
  2. `pthread_join`: Waits for the termination of a specific thread. Return immediately if the target thread already terminated.
  3. `pthread_exit`: Terminates the thread.

<br>

### c) Design Basic LWP Operations for xv6

#### c-1) Understanding for Milestone 2
As suggested above, the goal of this project is to build a light-weight process(LWP) in the xv6 operating system. We learned that from one to many threads can reside in a single process, and they share the address space. For this reason, multi-thread tasking is faster than multi-process tasking by requiring less cost when switching one another. The LWP is similar to a thread in that it shares the address space except for the stack. However, it is not subordinate to a single process but exists as an independent process with the characteristics mentioned earlier. Therefore, the LWP we are going to make is a **process** NOT a **thread**. I found it somewhat controversial [online](https://stackoverflow.com/questions/10484355/what-the-difference-between-lightweight-process-and-thread "link to StackOverflow"), but I will go with my version because I think it suits better with the current xv6 operating system. What we need to implement are the system calls and correct `proc` structure. Furthermore, it should cooperate well with the previously implemented scheduler algorithm. In order to properly finish this project, a thorough understanding of the POSIX thread and the working mechanism of the xv6 operating system are essential.

<br>

#### c-2) Design for Milestone 2 - First step
- `thread_create()`: Create a LWP. It sets the stack for each LWPs while they share the address space. It can also be called from another LWP (refer to the second picture below). In case of that, the LWP generated from original LWP will have the same `lwppid`. That means the manager process of two LWPs is the same. All processes and LWPs will have three variables; `pid`, `lwpid` and `lwppid`. First, `pid` is the ID for a process, and the rule of `pid` is applied the same to LWPs. Second, `lwpid` is the ID for LWPs, and the `lwpid` of normal processes will be zero. Last, `lwppid` is the ID for the parent process of given LWP.
![pic1](https://user-images.githubusercontent.com/37931902/59980421-9e4db480-9630-11e9-81c5-cbd6a7ce7351.PNG)
![pic2](https://user-images.githubusercontent.com/37931902/59980422-9ee64b00-9630-11e9-9971-32fb3309d7af.PNG)

<br>

- `thread_exit()`: Change the status of LWP as ZOMBIE. It is only called by a LWP not a normal process.
![pic3](https://user-images.githubusercontent.com/37931902/59980423-9ee64b00-9630-11e9-8053-f07805c10baa.PNG)

<br>

- `thread_join()`: Only the manager process can call `thread_join()`. It will return all resources allocated to a specific LWP. It gets panic if the status of LWP is not ZOMBIE. 
![pic4](https://user-images.githubusercontent.com/37931902/59980414-9db51e00-9630-11e9-9c66-375deb256b96.PNG)

<br>

- To pass the stress test, it is not suitable to allocate an infinite amount of free space for stacks. Instead of growing the size of the stack linearly, we used the freed space to allocate it for the newly made thread. The structure of it is based on the xv6's address space. When there is a free spot, we just give it to the newly made thread so we don't have to grow the total address space for the stack. The first picture is from [1].
![pic5](https://user-images.githubusercontent.com/37931902/59980415-9db51e00-9630-11e9-9521-d2174db0189d.png)

<br>

- In the implementation below, the `stable` contains 64 st struct in total which originated from the total number of processes we can run at the same time in xv6. `get_base()` will return where the newly made stack should locate from which it can grow down when `2*PGSIZE` is added. 
![pic6](https://user-images.githubusercontent.com/37931902/59980416-9db51e00-9630-11e9-8a1c-817257785e36.png)

<br>

#### c-2) Design for Milestone 2 - Second step

- `exit()`: In case of `exit`, it is important who called it. If it is called from a normal process, it checks whether there is a LWP belongs to it. if `num_lwp` is bigger than zero (if there is LWPs), it should kill and exit them first. So it waits until the work is done, then exits at last. If it is called from a LWP, it kills the manager process too. Then it lets the manager return the resources of it. 
- `fork()`: I put another flag, `forked` which is an integer value to notify that it is a LWP forked from a LWP. It is used for a little tuning between the code in this and exit system call. Nothing was added beside it.
- `exec()`: **implementation not finished**. The LWP that called `exec` should be the one becoming normal process, and other LWPs will be killed and all the resources will be returned by its parent(manager) process. 
- `sbrk()`: **implementation not finished**. The current implementation of `growproc` in xv6 has a little problem working with LWPs. Since the allocating address space of stacks are not divided with heap which can grow with `sbrk`. But changing all the regardings implementation goes beyond my time and ability for this project, I couldn't finish implementing it. The desired address space is like the image below.
![pic7](https://user-images.githubusercontent.com/37931902/59980418-9e4db480-9630-11e9-8996-7dd0e3b8b92d.png)

- `kill()`: I killed all the processes with the given pid as running in the while loop. Instead of stepping out at the moment it founds the one, I made it check all the procs and set the killed flag.
![pic8](https://user-images.githubusercontent.com/37931902/59980419-9e4db480-9630-11e9-9582-66728f1c69ac.png)
- `pipe()`, `sleep()`: These required no modification.

<br><br><br>

## *The Second Milestone - First step: Basic LWP Operations :blue_book:*

<br>

### Basic implementation
We need to set up and register system calls before we make the LWP. The system calls we are going to make are `pthread_create`, `pthread_join` and `pthread_exit`.

For implementation, we need to take care of 6 files:
1. `defs.h` - define functions
```c
int thread_create(thread_t* thread, void* (*start_routine)(void*), void* arg);           
void thread_exit(void* retval);
int thread_join(thread_t thread, void** retval);
```

2. `syscall.h` - define new system calls
```c
#define SYS_thread_create
#define SYS_thread_exit
#define SYS_thread_join
```

3. `syscall.c` - register new system calls (need to insert two lines for each system call)
```c
extern int sys_thread_create(void);
extern int sys_thread_exit(void);
extern int sys_thread_join(void);
[SYS_thread_create]   sys_thread_create,
[SYS_thread_exit]   sys_thread_exit,
[SYS_thread_join]   sys_thread_join,
```

4. `sysproc.c` - implement new system calls
```c
int sys_thread_create(void)
int sys_thread_exit(void)
int sys_thread_join(void)
```

5. `user.h` - register functions
```c
int thread_create(thread_t*, void*, void*);
void thread_exit(void*) __attribute__((noreturn));
int thread_join(thread_t, void**);
```

6. `usys.h` - register new system calls
```c
SYSCALL(thread_create)
SYSCALL(thread_exit)
SYSCALL(thread_join)
```

7. `types.h` - declare a new type
```c
typedef uint thread_t
```

<br>

### Core implementation

Before implementing the core parts, struct stable was defined as a global variable and used in many functions. It contains 64 st struct where each of them has a binary variable `use` which shows whether the spot is in use.
```c
struct st {
    int use;
};
struct {
    struct st st[NPROC];
} stable;
```

<br>

#### thread_create()

```c
    /* increase the total # of LWP */
    num_lwp++;
      
    /* acquire ptable lock */
    acquire(&ptable.lock);

    if(curproc->lwpid > 0) { /* when curproc = LWP */
        np->lwppid = curproc->lwppid;
        np->parent = curproc->parent;
    } else if(curproc->lwpid == 0){ /* when curproc != LWP */
        np->lwppid = curproc->pid;
        np->parent = curproc;
    } else {
        cprintf("curproc->lwpid < 0");
        return -1;
    }
```
- This if statement is used to see whether `thread_create()` is called from a normal process or a LWP. If it is not called from either of them, it returns -1.

```c
    /* set stack base(top of the thread stack) w/ function get_base() */
    np->sbase = curproc->sz + (uint)(2*PGSIZE*(get_base(np)+1));

    /* if allocation failed, return -1 */
    if((np->sz = allocuvm(np->pgdir, np->sbase, np->sbase + 2*PGSIZE)) == 0) {
        np->state = UNUSED;
        return -1;
    } 
    
    /* set esp of the LWP */
    np->tf->esp = np->sz - 4;
    *((uint*)(np->tf->esp)) = (uint)arg;
    np->tf->esp = np->sz - 8;
    *((uint*)(np->tf->esp)) = 0xffffffff;
```
- As explained above, setting the stack base is important for the stress test (and in general case too). Therefore I put a lot of care in designing this part. Understanding the basic structure of proc in xv6 should be prepared ahead of coding. The `get_base` is used to get the bottom of new stack.

```c    
    /* set eip of the LWP */
    np->tf->eip = (uint)start_routine;
    for(i=0; i<NOFILE; i++)
        if(curproc->ofile[i])
            np->ofile[i] = filedup(curproc->ofile[i]);
```
- To designate where to return, `np->tf->eip` is set to `(uint)start_routine`.

<br>

#### thread_exit()

```c
    /* set return value for LWP */
    curproc->retval = retval;
    
    /* wakeup parent(manager) process */
    wakeup1(curproc->parent);
   
    curproc->state = ZOMBIE; 
    num_lwp--;

    sched();
    panic("zombie exit\n");
```
- It is pretty much the same as the original `exit()` in xv6. Nothing special.

<br>

#### thread_join()

```c
    struct proc *p;
    struct proc *curproc = myproc();
  
    /* error if current proc is not a manager */
    if(curproc->lwpid != 0) {
        cprintf("curproc not a manager\n");
        return -1;
    }
```
- It panics if it is not a manager which means, it cannot be called from a LWP.

```c
            if(p->state == ZOMBIE) {
                /* set return value */
                *retval = p->retval;
                
                /* free up basic resources */
                kfree(p->kstack);
                p->kstack = 0;
                deallocuvm(p->pgdir, p->sbase+2*PGSIZE, p->sbase);
                
                /* set get_base regarding vars */
                stable.st[p->snum].use = 0;
                
                p->pid = 0;
                p->parent = 0;
                p->name[0] = 0;
                p->killed = 0;
                p->state = UNUSED;

                /* free up added properties */
                p->lwpid = 0;
                p->lwppid = 0;
                p->sbase = 0;
                p->snum = 0;
                p->retval = 0;
```
- To get the appropriate address for each LWP, it uses sbase. The, it returns all other resources like the usual `wait` system call in xv6.

<br>

#### get_base(): It returns where the new stack should exist.

```c
uint get_base(struct proc* p) {
    
    for(uint i=0; i<NPROC; i++) {
        if(stable.st[i].use != 0)
            continue;
        
        /* set it as being used by proc */
        stable.st[i].use = 1;
        p->snum = i;
        /* return i */
        return i;
    }
    panic("get_base() panic");
}
```

<br>

### Test file register
The user application is registered in `Makefile`. Furthermore, the compile optimization level was changed from -O2 to -O0.
```c
81:
-O2 -> -O0
170:
UPROGS=\
   _test_thread\
257:
EXTRA=\
   test_thread.c\
```

<br><br><br>

## *The Second Milestone - Second step: Interaction with other services in xv6 :orange_book:*


<br>

### Test file register
The user application is registered in `Makefile`.
```c
170:
UPROGS=\
   _test_thread2\
257:
EXTRA=\
   test_thread2.c\
```
<br>

#### exit()
```c
  /* if it is a parent process */
  if(curproc->lwpid == 0) {
    /* set killed flag */
    curproc->killed = 1;
    acquire(&ptable.lock);
    for(;;) {
        for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
            if(p->lwppid == curproc->pid) {
                /* if a LWP is ZOMBIE, return resources */
                if(p->state == ZOMBIE) {
                    kfree(p->kstack);
                    p->kstack = 0;
                    deallocuvm(p->pgdir, p->sbase+2*PGSIZE, p->sbase);
                    p->pid = 0;
                    p->parent = 0;
                    p->name[0] = 0;
                    p->killed = 0;
                    p->state = UNUSED;
                    p->lwpid = 0;
                    p->lwppid = 0;
                    p->sbase = 0;
                    p->snum = 0;
                    p->forked = 0;
                    p->retval = 0;
                    num_lwp--; /* number of lwps-- */
                } else {
                    p->killed = 1; /* set killed flag of a LWP */
                    wakeup1(p);
                }
            }
        }
        if(num_lwp == 0) {
            release(&ptable.lock);
            break;
        }
        sleep(curproc, &ptable.lock);
    }
  }
```
- If exiting process is a manager process, it should wait until all belonging LWPs exit first. Unless the resource allocation and return will cause a problem with high probability. Therefore, it repeats 1)`sleep`, 2)`wakeup`, and 3) returning resources of ZOMBIE LWP until `num_lwp` becomes zero.

```c
  else if(curproc->forked != 1) {
    /* if called from a LWP, kill manager proc */
    curproc->parent->killed = 1;
  }
```
- If exiting process is a LWP, it sets the flag of its manager process to 1. Since the manager will return all the resources, it is important to kill the manager as well.

```c
  /* if curproc is a manager */
  if(curproc->lwpid == 0) {
    wakeup1(curproc->parent);
  } else {
    /* if curproc is LWP && manager is active */
    if(curproc->parent != 0) {
      wakeup1(curproc->parent);
    } 
  }  
```
- Parent or manager might be sleeping in `wait()`, so `wakeup`.

<br>

#### fork()
```
/* if called from a LWP, set forked flag */
if(curproc->lwpid > 0) {
  np->forked = 1;
  np->lwpid = nextlwpid++;
}
```

<br><br><br>

## *Conclusion :white_check_mark:*
![pic9](https://user-images.githubusercontent.com/37931902/59980420-9e4db480-9630-11e9-8ff5-b8da78843a96.png)

<br><br><br>

## *Reference :book:*
[1] Russ Cox, Frans Kaashoek and Robert Morris, "xv6 a simple, Unix-like teaching operating system", August 29, 2017, online access: https://pdos.csail.mit.edu/6.828/2018/xv6/book-rev10.pdf

<br><br><br>

## *Question :question:*

<br><br><br>

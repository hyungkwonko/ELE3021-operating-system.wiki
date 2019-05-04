# [](#header-1)<span style="color:#088A08"> *MLFQ and Stride scheduling :clock2: :clock430: :clock8:* </span>

## *Design Goal 🥅*
To design a new scheduler with MLFQ and Stride on the abstraction level.
<br><br><br>

## *Background Information :information_source:*
### First step: Stride scheduling
  1. Default scheduler
  2. A system call to request the portion of CPU will be implemented. 
  3. Make a system call (i.e. `cpu_share`) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
  4. The total CPU portion of using `cpu_share` system call is 20%. Exception handling is needed for exceeding request.
  5. Processes that don’t call any other system calls (e.g. `cpu_share`, `run_MLFQ`) should run with equal CPU portion(100% / number of processes). So every processes newly run/terminated, all processes’ stride should be updated.
  6. If the scheduling system call is called, all processes’ stride should be updated.

### Second step: Combine the MLFQ algorithm with the Stride scheduling algorithm
  1. 3-level feedback queue
  2. Each level of queue adopts Round Robin policy with different time quantum.
  3. Each queue has a different time allotment.
  4. To prevent starvation, priority boost is required
  5. MLFQ only starts to run when `run_MLFQ` system call is called.
  6. MLFQ should run with a fixed portion of CPU (20%).
<br><br><br>

## *Current Design :new_moon_with_face:*
Only Round Robin algorithm with timer interrupt is implemented in xv6. The default value set for the tick in xv6 is about 10ms.
<br><br><br>

## *Proposed Design :full_moon_with_face:*
### Key Idea
  - A Process will be run by stride scheduling algorithm or MLFQ algorithm.
  - Two stride variable(**stride_s, stride_m**) exist. One for the Stride scheduling, another for the MLFQ scheduling. CPU share will be tracked with these variables.

### Approach: Stride scheduling algorithm
  1. Set as default
  2. `sys_cpu_share()` system call will allocate the CPU portion for each process.
  3. The total CPU portion of processes using `sys_cpu_share()` system call is 20%. Exception handler will be implemented in `sys_cpu_share()` system call.
  4. Processes that doesn’t call `sys_cpu_share()` or `run_MLFQ()` run with equal CPU portion(100% / number of processes).
  5. If a new process enters or one of the processes governed by Stride scheduling terminates,  **stride_m** and **stride_s** for each process will be updated.
  6. If a new process enters, a pass will be set the same as one of the processes already being run (random select). I don't think it matters for the performance only if the Stride scheduling is working well.
  7. Even though a process terminates, the pass will not be reset to 0 with the same reason I have above.

### Approach: MLFQ algorithm
  1. Each of the processes called `run_MLFQ()` is handled by the MLFQ.
  2. Each of them has the variable **stride_m**, and their sum will be fixed as 20% of the total CPU portion`.
  3. As mentioned, the process does not call `run_MLFQ()` will be run by Stride scheduling.
  4. There are three queues —Q0, Q1, Q2 — where Q0 has the highest priority.
  5. The time quanta for each queue: Q0=1tick, Q1=2ticks, Q2=4ticks.
  6. The time allotment to prevent gaming for each queue: Q0=5ticks, Q1=10ticks, Q2=infinite.
  7. Priority boost will be triggered for every 100ticks.
  8. A new process can enter even though the percentage already taken up by MLFQ is 20% of the total CPU. Instead, the portion each process get will be divided into smaller portion proportion to the number of processes governed by MLFQ. **stride_m** will be updated as well.
  9. If one of the processes governed by MLFQ scheduling terminates, **stride_m** and **stride_s** for each process will be updated.


### Overall Workflow (Algorithm) :motorway:
- A process run by Stride scheduling
<img src="https://user-images.githubusercontent.com/37931902/56258375-524f3280-610a-11e9-8cea-40b3d23af2c9.PNG" width="900" style="padding:1px;border:thin solid black;"/>

<br>

- A process run by MLFQ scheduling
<img src="https://user-images.githubusercontent.com/37931902/56258380-54b18c80-610a-11e9-8957-5267fad0f619.PNG" width="900" style="padding:1px;border:thin solid black;"/>

<br>

- If a process run by Stride scheduling terminates
<img src="https://user-images.githubusercontent.com/37931902/56258381-567b5000-610a-11e9-9737-c08a4ad4ef8d.PNG" width="900" style="padding:1px;border:thin solid black;"/>

<br>

- If a process run by MLFQ scheduling terminates
<img src="https://user-images.githubusercontent.com/37931902/56258382-57ac7d00-610a-11e9-816e-b4b1cad522fd.PNG" width="900" style="padding:1px;border:thin solid black;"/>

<br><br><br>

## *Implementation* :slot_machine:
### Basic implementation
We need to set up basic system calls before we use our creativity to build up scheduler which is the main part of this assignment.
The system calls we are going to set up are:
1. `getlev`: getting the level of mlfq running process.
2. `cpu_share`: set the share of CPU for the given process.
3. `run_MLFQ`: run a process with MLFQ scheduler.

For successful implementation, we need to take care of 6 different files:
1. `defs.h` - define functions
```c
int getlev(void)
int cpu_share(int)
int run_MLFQ(void)
```

2. `syscall.h` - define new system calls
```c
SYS_getlev
SYS_cpu_share
SYS_run_MLFQ
```

3. `syscall.c` - register new system calls (need to insert two lines for each system call)
```c
sys_cpu_share
sys_getlev
sys_run_MLFQ
```

4. `sysproc.c` - implement new system calls
```c
sys_cpu_share
sys_getlev
run_MLFQ
```

5. `user.h` - register functions
```c
int getlev(void)
int cpu_share(int)
int run_MLFQ(void)
```

6. `usys.h` - register new system calls
```c
SYSCALL(getlev)
SYSCALL(cpu_share)
SYSCALL(run_MLFQ)
```

### Core implementation
Core implementations are done mainly on `proc.h` and `proc.c`. We added some additional variables that MLFQ scheduling algorithm and Stride scheduling algorithm require. Four existing functions are modified; `allocproc`, `userinit`, `exit` and `scheduler`. Likewise, seven functions that we made are added to help implement the right scheduling algorithm.

**1. proc.h**

1) constant variables: which are:

```c
#define     TOP_QUANT    1     // quantum of highest queue
#define     MID_QUANT    2     // quantum of middle queue
#define     LOW_QUANT    4    // quantum of lowest queue
#define     TOP_ALLOT    5       // time allotment of highest queue
#define     MID_ALLOT    10     // time allotment of middle queue
#define     BOOSTICK     100    // required ticks for boosting
#define     SUMCPU       10000 // big integer
```

2) enum type variables: contain scheduling mode and MLFQ level. We have **STRD_SET_SCHED** in case a process calls `cpu_share()` system call. STRD_SET_SCHED and STRD_SCHED are managed separately, and this makes the implementation easy.

```c
/* scheduling mode (default = stride) */
enum sched_mode { STRD_SCHED = 0, STRD_SET_SCHED, MLFQ_SCHED };
/* mlfq_lev (TOP == HIGHEST) */ 
enum mlfq_lev { TOP = 0, MID, LOW };
```

3) `proc_strd`: structure for each process to contain requirements for STRIDE scheduling.

```c
struct proc_strd {
    int pass;
    int stride;
    int share; /* cpu share(%) */
};
```

4) `proc_mlfq`: structure for each process to contain requirements for MLFQ scheduling.

```c
struct proc_mlfq {
    int tick;
    enum mlfq_lev lev; /* level of queue */
    int priority; /* priority of processes on the same level */
};
```

5) `proc_mlfqs`: To compare the pass easily with the stride scheduled process, all mlfq processes' information are in it.

```c
struct proc_mlfqs {
    int pass;
    int stride; /* stride for all MLFQ scheduled processes */
    int share; /* share of MLFQ scheduled processes */
    int totaltick; /* # of total ticks */
    int topn; /* # of procs in high level queue */
    int midn; /* # of procs in mid level queue */
    int lown; /* # of procs in low level queue */
};
```


**2. proc.c**

1-1) introduction: before we start, we had to declare some variables.

```c
/* mlfqs structure defined in proc.h */
struct proc_mlfqs mlfqs; 
/* sum of share of stride set running processes */
int strd_share_sum = 0; 
/* sum of share of stride running processes (default) */
int strd_sum = 100; 
/* checking the number of running processes */
int num_processes = 0; 
```

1-2) `allocproc()`: set the memory and initialize the value as 0.

```c
/* init process*/
memset(&p->strd, 0, sizeof(p->strd));
memset(&p->mlfq, 0, sizeof(p->mlfq));
p->mode = 0;
```

1-3)  `userinit()`: set the memory and initialize the value as 0. mlfqs is here.

```c
memset(&mlfqs, 0, sizeof(mlfqs));
```

1-4) `exit()`: when a process exits, if it was scheduled by STRD_SET_SCHED, sum of share should be adjusted.

```c
if(curproc->mode == STRD_SET_SCHED) {
  strd_sum += curproc->strd.share;
  strd_share_sum -= curproc->strd.share;
}
```

1-5) `scheduler()`: schedule process and run one another by STRIDE / STRIDE_SET / MLFQ scheduling algorithm. 

```c
void
scheduler(void)
{
  struct proc *p;
  struct proc *tproc; // temp process
  struct cpu *c = mycpu();
  int min; // min pass
  int tpri; // temp priority
  int m; // # of mlfq running process
  enum mlfq_lev tlev = LOW; // top level of mlfq running process
 
  c->proc = 0;
  tproc = 0;
  for(;;) {
    // Enable interrupts on this processor.
    sti();
    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    
    min = 999999999;
    /* loop over STRD or STRD_SET scheduled process first*/
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->state != RUNNABLE || p->mode == MLFQ_SCHED)
        continue;
      if(min >= p->strd.pass) {
        min = p->strd.pass;
        tproc = p;
      }
    }
    /* get the # of MLFQ running processes */
    m = get_num(MLFQ_SCHED);
    /* run STRIDE scheduled process */
    if((m == 0) || (m > 0 && min < mlfqs.pass)) {
      p = tproc;
      c->proc = p;
      
      /* switch process */
      switchuvm(p);
      p->state = RUNNING;
      
      swtch(&c->scheduler, p->context);
      switchkvm();
      /* add stride to the pass */
      p->strd.pass += p->strd.stride;
    
    /* run MLFQ scheduled process */
    } else if(m > 0 && min >= mlfqs.pass) {
      
      min = mlfqs.pass;
      tpri = 999999999;
      tlev = LOW;
      
      /* loop over and find process with top level and high priority */
      for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
        if((p->state != RUNNABLE) || (p->mode != MLFQ_SCHED))
          continue;
        
        /* updae temp variables */
        if(p->mlfq.lev <= tlev) {
          if(p->mlfq.priority <= tpri) {
            tlev = p->mlfq.lev;
            tpri = p->mlfq.priority;
            tproc = p;
          }
        }
      }
        
      /* switch process */
      p = tproc;
      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;
      
      swtch(&c->scheduler, p->context);
      switchkvm();
      /* update per-process info */
      if(p->mode == MLFQ_SCHED) {
        p->strd.pass += p->strd.stride;
        p->mlfq.tick++;
        
        mlfqs.pass += (p->strd.stride / m);
        mlfqs.totaltick++;
      } else {
        panic("p->mode != MLFQ_SCHED\n");
      }
      /* per-process MLFQ level info update */
      if(p->mlfq.lev == TOP) {
        /* TOP level queue time allotment check */
        if(p->mlfq.tick >= TOP_ALLOT) {
          p->mlfq.lev = MID;
          p->mlfq.tick = 0;
          mlfqs.topn--;
          mlfqs.midn++;
        /* TOP level queue time quanta check */
        } else if(p->mlfq.tick % TOP_QUANT == 0) {
          p->mlfq.priority++;
        }
      } else if(p->mlfq.lev == MID) {
        /* MID level queue time allotment check */
        if(p->mlfq.tick >= MID_ALLOT) {
          p->mlfq.lev = LOW;
          p->mlfq.tick = 0;
          mlfqs.midn--;
          mlfqs.lown++;
        /* MID level queue time quanta check */
        } else if(p->mlfq.tick % MID_QUANT == 0) {
          p->mlfq.priority++;
        }
      } else if(p->mlfq.lev == LOW) {
        /* LOW level queue time quanta check */
        if(p->mlfq.tick % LOW_QUANT == 0) {
          p->mlfq.priority++;
        }
      } else {
        panic("p->mlfq.lev == ?\n");
      }
      /* BOOSTING */
      if(mlfqs.totaltick >= BOOSTICK) {
        for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
          if((p->state != RUNNABLE) || (p->mode != MLFQ_SCHED))
            continue;
          p->mlfq.tick = 0;
          p->mlfq.priority = 0;
          p->mlfq.lev = TOP;
        }
        mlfqs.totaltick = 0;
        mlfqs.lown = 0;
        mlfqs.midn = 0;
        mlfqs.topn = m;
      } 
    } else {
      panic("get_num(MLFQ_SCHED) < 0\n");
    }
   
    /* update stride of all processes */
    update_strd();

    /* initialize all pass to 0 if anomaly is detected */
    if(c->proc->strd.pass > 10000000) {
      init_pass();
    }
    
    c->proc = 0;
    
    release(&ptable.lock);
  }
}
```

2-1. `get_num()`: get the number of processes with the matching mode.

```c
int get_num(enum sched_mode sm) {
    int num = 0;
    struct proc *p = 0;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->state != RUNNABLE)
        continue;
      
      if(p->mode == sm)
        num++;
    }
    
    return num;
}
```

2-2. `update_strd()`: recalculate strides for all processes.

```c
int update_strd(void) {
    int n1 = get_num(STRD_SCHED);
    int n2 = get_num(MLFQ_SCHED);
    //int n3 = get_num(STRD_SET_SCHED); // unnecessary
    struct proc *p = 0;
    /* for all RUNNABLE proceeses */
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->state != RUNNABLE)
        continue;
      
      switch(p->mode) {
        case STRD_SCHED:
          p->strd.share = strd_sum / n1;
          p->strd.stride = 10001 / p->strd.share;
          break;
        case STRD_SET_SCHED:
          p->strd.stride = 10001 / p->strd.share;
          break;
        case MLFQ_SCHED:
          if(n2 <= 0) {
            p->strd.share = 0; // for implicity 
            p->strd.stride = 0; // for implicity
            mlfqs.share = 0; // for implicity
            break;
          } else {
            /* share is divided by # of MLFQ scheduled processes*/
            p->strd.share = mlfqs.share / n2;
            p->strd.stride = 10001 / p->strd.share;
            //p->mlfq.stride = 10001 / (p->mlfq.share * n2);
            break;
          }
      }
    }
    return 0;
}
```

2-3. `getlev()`: get the level of currently running mlfq process. This is a system call. A user program should be able to call this.

```c
int getlev(void) {
    return myproc()->mlfq.lev;
}
```

2-4. `get_min_pass()`: get the minimum pass among all processes.

```c
int get_min_pass(void) {
    
    int min = 99999999;
    struct proc *p;
    acquire(&ptable.lock);
    /* find minimum pass among STRD running process */
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->state != RUNNABLE)
        continue;
      
      if(p->mode == STRD_SCHED || p->mode == STRD_SET_SCHED)
        if(min > p->strd.pass)
          min = p->strd.pass;
    }
    
    release(&ptable.lock);
    /* if mlfq running processes exist, compare with them */
    if(get_num(MLFQ_SCHED) > 0)
      if(min > mlfqs.pass)
        min = mlfqs.pass;
    return min; 
}
```

2-5. `cpu_share()`: set sched_mode to STRD_SET_SCHED/STRD_SCHED. Set share of the process. update stride for all processes. initialize pass for all processes. Like above, this is a system call.

```c
int cpu_share(int share) {
   
    struct proc *p = myproc();
    int n, m;
    acquire(&ptable.lock);
    
    if(strd_share_sum < 0 || share < 0) {
        panic("share_sum < 0 || share < 0");
        return -1;
    }
   
    strd_share_sum += share;
    strd_sum -= share;
    p->mode = STRD_SET_SCHED;
    p->strd.share = share;
   
    /* code for exception handling */
    if(strd_share_sum > 20) {
        /* roll back */
        strd_share_sum -= share;
        strd_sum += share;
        p->mode = STRD_SCHED;
        
        /* if there is a mlfq running process, (80 - x) / n */
        /* else (100 - x) / n */
        /* x = shares of STRD_SET_SCHED running processes */
        n = get_num(MLFQ_SCHED);
        m = get_num(STRD_SCHED);
        
        if(n > 0) {
            p->strd.share = (80 - strd_share_sum) / m;    
        } else if(n == 0) {
            p->strd.share = (100 - strd_share_sum) / m;
        } else {
            panic("# of MLFQ running process < 0\n");
            return -1;
        }
       
        /* update stride for every process*/
        update_strd();
        /* initialize all pass */
        init_pass();
        
        release(&ptable.lock);
        return 1;
    }
    /* update stride for every process*/
    update_strd();
    /* initialize all pass */
    init_pass();
    
    release(&ptable.lock);
    return 0;  
}
```

2-6. `run_MLFQ()`: set sched_mode to MLFQ_SCHED. initialize variables recalculate strides for MLFQ running processes. initialize pass of all processes. this is a system call.
```c
int run_MLFQ(void) {
    
    struct proc *p = myproc();
    
    /* if first process by MLFQ, set information */
    acquire(&ptable.lock);
    
    if(mlfqs.share == 0) {
        mlfqs.share = 20;
        mlfqs.stride = 10001/20;
        mlfqs.pass = 0;
        //mlfqs.pass = get_min_pass();
        strd_sum -= 20;
    }
  
    /* add it to the top level*/
    mlfqs.topn++;
    /* basic set up for MLFQ running process */
    p->mode = MLFQ_SCHED;
    p->mlfq.lev = TOP;
    p->mlfq.priority = 0;
   
    /* update stride for each process */
    update_strd();
    /* initialize pass for each process */
    init_pass(); 
    
    release(&ptable.lock);
    
    return 0;
}
```

2-7. `init_pass()`: code to initialize the pass of all processes.

```c
void init_pass(void) {
  
  struct proc *p;
  /* make pass of all processes = 0 */
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
    if(p->state != RUNNABLE)
      continue;
    p->strd.pass = 0;
  }
  
  /* make pass of mlfqs struct = 0 */
  mlfqs.pass = 0;
}
```

### Test file register & modification
To test our code, `Makefile` and `test_scheduler.c` were also modified a little bit (miscellaneous). A full code can be found [here](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2014018940/tree/master/hkko-xv6 "ref3").



<br><br><br>

## *System Evaluation* :bar_chart: 
I ran the `test_scheduler()` user program 10 times. The table below describes the count (percentage) numerated by given process and the mean value for each. 

|         | CPU share | 1 | 2 | 3 | ... | 10 | **mean** |
| :-------------: |:-------------:| :-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| STRD(5) | 5% | 10397(5.1%) | 17079(5.1%) | 10255(5%) | ... | 10277(5.2%) | 11636(5.3%) |
| STRD(15) | 15% | 31221(15.3%) | 53238(15.8%) | 31446(15.5%) | ... | 30662(15.5%) | 34567(15.5%) |
| MLFQ(lev) | 10% | 10949(5.4%) | 19363(5.7%) | 12217(6%) | ... | 11181(5.6%) | 12568(5.6%) |
| MLFQ | 10% | 22317(10.9%) | 36178(10.7%) | 22115(10.9%) | ... | 21844(11%) | 24240(10.8%) |
| Default | 60% | 128941(63.3%) | 211908(63.3%) | 127407(62.6%) | ... | 124474(62.7%) | 139926(62.7%) |
| sum | 100% | 203825(100%) | 337766(100%) | 203440(100%) | ... | 198438(100%) | 222937(100%) |

This shows that _STRD(5), STRD(15), MLFQ, Default_ running process follow well with given condition, but somehow _MLFQ(lev)_ is not. I guess calling system call `getlev()` and counting down the number for each level makes the system slow, has less count in the end. But I am not sure what has caused this. I also made a bar chart and a pie chart based on the above table for easy understanding.

<br><br><br>

<img src="https://user-images.githubusercontent.com/37931902/57179545-faf6e380-6eb9-11e9-9b4f-cb6e7287cc53.png" width=650"  style="padding:1px;border:thin solid black;"/>
By looking at the gap between horizontal black lines which shows the min and max value for each scheduler, _MLFQ(lev)_ has the maximum variance compared to others.

<br><br><br>

<img src="https://user-images.githubusercontent.com/37931902/57179547-fc281080-6eb9-11e9-8d8f-b7bd803976d1.png" width=650"  style="padding:1px;border:thin solid black;"/>

<br><br><br>

## *Conclusion* :white_check_mark: 
In my algorithm, there might be some errors since _MLFQ(lev)_ was not act as we planned. But most of them follow the basic principle well.
<br><br><br>

## *Reference* :book: 
- [Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau. 2014. *Operating Systems: Three Easy Pieces* (1.00 ed.). Arpaci-Dusseau Books, pp. 75-96.](http://pages.cs.wisc.edu/~remzi/OSTEP/ "ref1")
- [xv6: Implementing a Simple Priority Scheduling Policy (Youtube Video)](https://www.youtube.com/watch?v=DZ0-GMtOtEc&list=PLrYtVwt5XyvenaqRLNEFMD5uxswTpYwmN&index=7 "ref2")
<br><br><br>

## *Questions* :question:
1. How to set the input of set_cpu_share? how to set the portion of CPU for each process?
2. How many processes can be allocated to MLFQ scheduling? Is it my design choice? How about the proportions between them?
<br><br><br>
# [](#header-1)<span style="color:#088A08"> *Operating System Project2: MLFQ and Stride scheduling :clock2: :clock430: :clock8:* </span>

## *Design Goal :goal:*
To design a new scheduler with MLFQ and Stride on the abstraction level.
<br><br><br>

## *Background Information :information_source:*
### First step: Stride scheduling
  1. Default scheduler
  2. A system call to request the portion of CPU will be implemented. 
  - Make a system call (i.e. `cpu_share`) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
  - The total CPU portion of using `cpu_share` system call is 20%. Exception handling is needed for exceeding request.
  - Processes that don’t call any other system calls (e.g. `cpu_share`, `run_MLFQ`) should run with equal CPU portion(100% / number of processes). So every processes newly run/terminated, all processes’ stride should be updated.
  - If the scheduling system call is called, all processes’ stride should be updated.

### Second step: Combine the MLFQ algorithm with the Stride scheduling algorithm
  1. 3-level feedback queue
  - Each level of queue adopts Round Robin policy with different time quantum.
  - Each queue has a different time allotment.
  - To prevent starvation, priority boost is required
  - MLFQ only starts to run when `run_MLFQ` system call is called.
  - MLFQ should run with a fixed portion of CPU (20%).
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
  - `sys_cpu_share()` system call will allocate the CPU portion for each process.
  - Total CPU portion of using `sys_cpu_share()` system call is 20%. Exception handler will be implemented in `trap.c`.
  - Processes that doesn’t call `sys_cpu_share()` or `run_MLFQ()` run with equal CPU portion(100% / number of processes).
  - If a new process enters or one of the processes governed by Stride scheduling terminates, **stride_s** for each process will be updated.
  - If a new process enters, a pass will be set the same as one of the processes already being run (random select). I don't think it matters for the performance only if the Stride scheduling is working well.
  - Even though a process terminates, the pass will not be reset to 0 with the same reason I have above.

### Approach: MLFQ algorithm
  1. Each of the processes called `run_MLFQ()` is handled by the MLFQ.
  - Each of them has the variable **stride_m**, and their sum will be fixed as 20% of the total CPU portion`.
  - As mentioned, the process does not call `run_MLFQ()` will be run by Stride scheduling.
  - There are three queues —Q0, Q1, Q2 — where Q0 has the highest priority.
  - The time quanta for each queue: Q0=10ms, Q1=20ms, Q2=40ms.
  - The time allotment to prevent gaming for each queue: Q0=20ms, Q1=40ms, Q2=160ms.
  - Priority boost will be triggered for every 400ms.
  - A new process cannot enter if the percentage already taken up by MLFQ is 20% of the total CPU.
  - If one of the processes governed by MLFQ scheduling terminates, **stride_m** for each process will be updated.


### Overall Workflow (Algorithm) :motorway:
<img src="https://user-images.githubusercontent.com/37931902/56203655-a1508580-6080-11e9-926d-d1732b0138dc.png" width="900" style="padding:1px;border:thin solid black;"/>

<br><br><br>

## *Implementation*
This will be done once my design is confirmed.
<br><br><br>

## *System Evaluation*
This will be done once my design is confirmed.
<br><br><br>

## *Conclusion*
This will be done once my design is confirmed.
<br><br><br>

## *Reference*
- [][ref1]   
- [xv6: Implementing a Simple Priority Scheduling Policy (Youtube Video)][ref2]
[ref1]:
[ref2]:https://www.youtube.com/watch?v=DZ0-GMtOtEc&list=PLrYtVwt5XyvenaqRLNEFMD5uxswTpYwmN&index=7

[구글](http://pages.cs.wisc.edu/~remzi/OSTEP/ "Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau. 2014. *Operating Systems: Three Easy Pieces* (1.00 ed.). Arpaci-Dusseau Books, pp. 75-96.")


<br><br><br>

## *Questions*
1. How to set the input of set_cpu_share? how to set the portion of CPU for each process?
2. How many processes can be allocated to MLFQ scheduling? Is it my design choice? How about the proportions between them?
<br><br><br>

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
- [Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau. 2014. *Operating Systems: Three Easy Pieces* (1.00 ed.). Arpaci-Dusseau Books, pp. 75-96.](http://pages.cs.wisc.edu/~remzi/OSTEP/ "ref1")
- [xv6: Implementing a Simple Priority Scheduling Policy (Youtube Video)](https://www.youtube.com/watch?v=DZ0-GMtOtEc&list=PLrYtVwt5XyvenaqRLNEFMD5uxswTpYwmN&index=7 "ref2")


<br><br><br>

## *Questions*
1. How to set the input of set_cpu_share? how to set the portion of CPU for each process? - this will be solved when the test program is released.
2. How many processes can be allocated to MLFQ scheduling? Is it my design choice? How about the proportions between them?
<br><br><br>

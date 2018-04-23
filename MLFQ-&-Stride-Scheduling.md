# Project 2: MLFQ & Stride Scheduling

### Explanation about design
First, when a process starts to run without the "cpu_share" system call, OS inserts the process in the first level queue of MLFQ.<br/>
And the process runs during time quantum. and OS stores the number of ticks how long the process runs in the "proc_struct".<br/>
For preventing the gaming the scheduler, simultaneously, in every timer interrupt(1 tick), OS checks whether the process exceeds the time allotment of that level or not.<br/>
If the process exceeds the time allotment of the level, OS stops the process and kick out to the next level and picks another process. If not the process exceeds the time allotment, OS allows the process to run.<br/>
For preventing the starvation, OS boosts up the processes in every 100 ticks(only MLFQ runtime). To boost up, all processes are inserted in the first level queue.
<br/> <br/>
When the "cpu_share" system call is called, setting the portion and pass  in "set_cpu_share". The summation of portion which is running under stride algorithm is stored in total_portion, and the rest of total_portion is taken by MLFQ.  And the all process is running under the stride algorithm.<br>
When the process having min_pass is MLFQ, a process is picked by MLFQ algorithm and is executed. If the stride process is picked, this one is executed.<br/>

file:///home/jinmyeonglee/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-04-22_%EC%98%A4%EC%A0%84_12.55.44.png


<br/>
### Implementation


To implementation MLFQ & Stride Scheduling. I should add some field in PCB "proc" in xv6 "proc.h".
``` c
int q_level // the current level in MLFQ
int tick // store the tick to guarantee the time quantum of each level
int allot // store the current ticks in 
int portion // required CPU share portion. if only mlfq proc, this field is 0.
int stride // stride is calculated with big enough number.
int pass // current pass
```

### Functions
I edited "scheduler()", "allocproc()" in proc.c and some part of "trap.c" for control the "yield()"<br/>
and "boost()",  "set_cpu_share()" are added in proc.c<br/>
You can check that part in the source code. There is detail in-line explanation.<br/>

<br/>

### MLFQ
MLFQ (Multi-level feedback queue) scheduling<br/>
* MLFQ consists of three queues with each queue applying the round robin scheduling.<br/>
* The scheduler chooses a next ready process from MLFQ. If any process is found
in the higher priority queue, a process in the lower queue cannot be selected
until the upper level queue becomes empty.<br/>
* Each level of queue adopts Round Robin policy with different time quantum.<br/>
– The highest priority queue: 1 tick<br/>
– Middle priority queue: 2 ticks<br/>
– The lowest priority queue: 4 ticks<br/>
* Each queue has different time allotment.<br/>
– The highest priority queue: 5 ticks<br/>
– Middle priority queue: 10 ticks<br/>
* To prevent starvation, priority boosting needs to be performed periodically.<br/>
– The priority boosting is the only way to move the process upward.<br/>
– Frequency of the priority boosting: 100 ticks<br/>
* MLFQ should always occupy at least 20% of CPU share.<br/>

<br/>

### Stride
* If a process wants to get a certain amount of CPU share, then it invokes a new
system call to set the amount of CPU share.<br/>
* When a process is newly created, it initially enters MLFQ. The process will be
managed by the stride scheduler only if the set_cpu_share() system call has been
invoked.<br/>
* The total sum of CPU share requested from processes in the stride queue can
not exceed 80% of CPU time. Exception handling needs to be properly implemented
to handle oversubscribed requests.<br/>

<br/>

### Testing
1. test mlfq yield, not yield independently.
![image](/uploads/14e717ad627c340fb33ceebec34751a1/image.png)
showing the proper ratio of the time in each level.

2. test "not yield" 4 processes simultaneously.
![image](/uploads/e7a48be67850441bc765306dea3ae811/image.png)
showing the proper ratio of the time in each level and the similar time in each process.

3. test "yield" 4 processes simultaneously.
![image](/uploads/be25ce6f492b893a9a3467e58afb5508/image.png)
showing the proper ratio of the time in each level and the similar time in each process.

4. test stride 4 processes different portions simultaneously.
![image](/uploads/a365343abe97d67c996b5e596cb678dc/image.png)
showing the proper ratio of the time in each process.

5. test complex case.
![image](/uploads/11b6cd1f9a198d9a823905170610cf13/image.png)
showing the proper ratio.

<br/>

### Considerations

1. yield: when the process calls yield(). <br/>
In that case, the execution tick may be 0 < x < time_quantum. But measuring the smaller time than 1 tick(0.1 sec) is quiet difficult.<br/>
So in my implementation, x is counted as whole 1 tick. The reason why I did so is to prevent "gaming the scheduler". If x is considered as 0 tick, there can be some case that the process yields every 0.9 tick. In that case, that process can remains the 0 level.
v
2. sleeping in stride algorithm<br/>
When a process running under stride algorithm goes to sleep, the portion of that process is taken by mlfq. And when the process wakes up, reallocate the portion. <br/>The reason why I did so is to prevent the useless time. So the total portion counts the RUNNABLE stride process. In this case some problem can be occurred. <br/>For example, if 20% sharing and 40% sharing processes is running, but 40% one can sleep. In this case the 20% sharing process would take more portion than its requirement.(by Remaining Problems / 2)

3. stride yield: pass is increased like not yielding.<br/>
When the process under stride algorithm yields, the pass increased like the process executes the whole quantum. So the pass is fast growing than real execution time. But I want to prevent the "gaming the scheduler". So I implement like this.

4. boost up<br/>
The ordinary boost up period is 100 ticks. But to guarantee time quantum of each level process, "boost up" can occur the end of time quantum. So there is some possibility that the boost up period exceeds 100 ticks.

### Remaining Problems

1. yield: when user process calls yield() regularly.<br/>
When the process is picked by scheduler, the tick in "proc" is increased first. Therefore the tick is bigger than real execution time.<br/>
So there are chance that the precess remains the lower level. This circumstance is occurred, and showing in upper "Testing" section. <br/>


2. Only the stride process is running.<br/>
Ideally, when a process require 20% cpu share and there is no other processes, the CPU sharing process should run the requiring portion.<br/>
But in my implementation, there is no "idle" process which takes the rest portion.<br/> 
So in that case the stride process runs taking more than requiring portion.

<br/>

### Requirements
Linux 16.04 LTS, QEMU emulator version 2.5.0
<br/>

### Run as below
in the "xv6-public" directory<br/>
make clean<br/>
make CPUS=1 qemu-nox<br/>

[[RTOS基本原理](https://github.com/longdreamer/FreeRTOS_Study/wiki/操作系统基本原理)]

调度程序是内核的一部分，负责决定在任何特定时间执行哪个任务。在任务生命周期内，内核可以多次挂起并稍后恢复任务。

调度策略是调度程序用来决定在任何时间点执行哪个任务的算法。(非实时)多用户系统的策略很可能允许每个任务占用“公平”的处理器时间。稍后将描述在实时/嵌入式系统中使用的策略。

除了被内核非自愿地挂起外，任务还可以选择挂起自己。如果它想延迟(睡眠)一个固定的时间，或者等待(阻塞)一个资源变得可用(如串行端口)或一个事件发生(如按键)，它就会这样做。被阻塞或休眠的任务无法执行，也不会被分配任何处理时间。

![](https://github.com/longdreamer/MarkdownPic/blob/main/suspending.png)

参照上图中的数字:

>* At (1) task 1 is executing.
>* At (2) the kernel suspends (swaps out) task 1 ...
>* ... and at (3) resumes task 2.
>* While task 2 is executing (4), it locks a processor peripheral for its own exclusive access.
>* At (5) the kernel suspends task 2 ...
>* ... and at (6) resumes task 3.
>* Task 3 tries to access the same processor peripheral, finding it locked task 3 cannot continue so suspends itself at (7).
>* At (8) the kernel resumes task 1.
>* Etc.
>* The next time task 2 is executing (9) it finishes with the processor peripheral and unlocks it.
>* The next time task 3 is executing (10) it finds it can now access the processor peripheral and this time executes until suspended by the kernel. 

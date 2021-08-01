[[RTOS基本原理](https://github.com/longdreamer/FreeRTOS_Study/wiki/操作系统基本原理)]

下图演示了实时操作系统如何调度上一页定义的任务。RTOS自己创建了一个任务——空闲任务——它只在没有其他任务能够执行的时候执行。RTOS空闲任务总是处于能够执行的状态。

![](https://github.com/longdreamer/MarkdownPic/blob/main/RealTimeScheduling.png)

参照上图:
* 在开始时，我们的两个任务都不能运行——vControlTask正在等待正确的时间来启动一个新的控制周期，而vKeyHandlerTask正在等待一个键被按下。处理器时间分配给RTOS空闲任务。
* 在t1时，发生按键。vKeyHandlerTask现在可以执行了——它比RTOS空闲任务有更高的优先级，因此被给予处理器时间。
* 在t2时，vKeyHandlerTask已经完成了密钥的处理和LCD的更新。它不能继续，直到按下另一个键，因此暂停自己和RTOS空闲任务再次恢复。
* 在时间t3一个计时器事件表明是时候执行下一个控制周期。vControlTask现在可以执行，并且作为最高优先级的任务立即调度处理器时间。
* 在t3和t4之间，当vControlTask仍在执行时，发生按键。vKeyHandlerTask现在可以执行了，但是因为它的优先级比vControlTask低，所以它不被调度任何处理器时间。
* 在t4 vControlTask完成控制周期的处理，并且不能重启，直到下一个计时器事件——它挂起自己。vKeyHandlerTask现在是具有最高优先级的任务，可以运行，因此计划处理器时间，以处理之前的按键。
* 在t5时，按键按下已经被处理，vKeyHandlerTask将自己挂起以等待下一个按键事件。同样，我们的两个任务都不能执行，并且RTOS空闲任务被调度到处理器时间。
* 在t5和t6之间处理了一个计时器事件，但不再发生按键。
* 下一次按键发生在时间t6，但在vKeyHandlerTask完成对键的处理之前，会发生一个计时器事件。现在两个任务都可以执行了。由于vControlTask具有更高的优先级，vKeyHandlerTask在完成密钥处理之前被挂起，并且vControlTask被调度到处理器时间。
* 在t8, vControlTask完成控制周期的处理，并挂起自己以等待下一个周期。vKeyHandlerTask是能够运行的最高优先级的任务，因此可以调度处理器时间，以便完成按键处理。

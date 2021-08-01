[[RTOS基本原理](https://github.com/longdreamer/FreeRTOS_Study/wiki/操作系统基本原理)]

下图演示了实时操作系统如何调度上一页定义的任务。RTOS自己创建了一个任务——空闲任务——它只在没有其他任务能够执行的时候执行。RTOS空闲任务总是处于能够执行的状态。
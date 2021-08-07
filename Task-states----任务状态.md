> [FreeRTOS教程](https://www.freertos.org/Documentation/RTOS_book.html)提供了关于任务及其行为的额外详细信息。

任务可以存在于以下状态之一:

* Running 运行状态

当任务实际执行时，它处于Running状态。它目前正在使用处理器。如果运行RTOS的处理器只有一个单核，那么在任何给定的时间里，只能有一个任务处于运行状态。
* Ready 准备就绪状态

就绪任务是那些能够执行(它们没有处于Blocked或Suspended状态)但目前没有执行的任务，因为有相同或更高优先级的任务已经处于Running状态。
* Blocked 阻塞状态

如果一个任务当前正在等待一个暂时的或外部的事件，那么它就被称为处于Blocked状态。例如，如果一个任务调用vTaskDelay()，它将阻塞(被置于Blocked状态)，直到延迟时间过期，这是一个临时事件。任务也可以阻塞等待队列、信号量、事件组、通知或信号量事件。处于Blocked状态的任务通常有一个“超时”时间，在这个时间之后，任务将会超时，并且被解除阻塞，即使任务正在等待的事件没有发生。

处于Blocked状态的任务不使用任何处理时间，并且不能选择进入Running状态。
* Suspended 挂起状态

与处于“阻塞”状态的任务一样，不能选择处于“挂起”状态的任务进入“运行”状态，但处于“挂起”状态的任务不会超时。相反，任务只有在分别通过vTaskSuspend()和xTaskResume() API显式命令进入或退出Suspended状态时才会进入或退出。

![任务状态切换](https://github.com/longdreamer/MarkdownPic/blob/main/task_state.png)


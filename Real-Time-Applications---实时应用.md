[[RTOS基本原理](https://github.com/longdreamer/FreeRTOS_Study/wiki/操作系统基本原理)]

实时操作系统(RTOSes)使用这些相同的原则来实现多任务，但它们的目标与非实时系统的目标非常不同，不同的目标反映在调度策略上。实时/嵌入式系统的设计目的是对真实世界的事件提供及时的响应。现实世界中发生的事件可能会有截止日期，在此之前实时/嵌入式系统必须做出响应，而实时操作系统的调度策略必须确保这些截止日期得到满足。

为了实现这个目标，软件工程师必须首先为每个任务分配一个优先级。RTOS的调度策略只是确保能够执行的最高优先级任务是给定处理时间的任务。这可能需要在同等优先级的任务之间“公平地”共享处理时间，如果它们准备好同时运行的话。

_举个例子：_
最基本的例子是一个包含键盘和LCD的实时系统。用户必须在一段合理的时间内得到每一个按键的视觉反馈——如果用户不能在这段时间内看到按键已被接受，那么软件产品使用起来就会很尴尬。如果最长可接受的时间是100ms -任何在0到100ms之间的响应都是可以接受的。这个功能可以实现为一个自治任务，结构如下:

 void vKeyHandlerTask( void *pvParameters )

 {

     // Key handling is a continuous process and as such the task

     // is implemented using an infinite loop (as most real time

     // tasks are).

     for( ;; )

     {

         [Suspend waiting for a key press]


         [Process the key press]

     }
}


现在假设实时系统也在执行一个依赖于数字滤波输入的控制功能。输入必须被采样，过滤，控制周期每2ms执行一次。为了正确操作过滤器，样品的时间规律性必须精确到0.5ms。这个功能可以实现为一个自治任务，结构如下:

 void vControlTask( void *pvParameters )

 {
     
     for( ;; )

     {

         [Suspend waiting for 2ms since the start of the previous
         cycle]

         [Sample the input]
         [Filter the sampled input]
         [Perform control algorithm]
         [Output result]
     }

 }

软件工程师必须将控制任务分配为最高优先级:
1. 控制任务的期限比关键处理任务的期限更严格。
2. 错过截止日期对控制任务的影响要大于关键处理程序任务。

[下一节](https://github.com/longdreamer/FreeRTOS_Study/wiki/Real-Time-Scheduling---%E5%AE%9E%E6%97%B6%E8%B0%83%E5%BA%A6)将演示实时操作系统如何调度这些任务。
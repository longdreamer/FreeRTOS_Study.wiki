### Implementing a Task - 实现一个任务
任务应该具有以下结构:

    void vATaskFunction( void *pvParameters )
    {
        for( ;; )
        {
            -- Task application code here. --
        }

        /* Tasks must not attempt to return from their implementing
        function or otherwise exit.  In newer FreeRTOS port
        attempting to do so will result in an configASSERT() being
        called if it is defined.  If it is necessary for a task to
        exit then have the task call vTaskDelete( NULL ) to ensure
        its exit is clean. */
        vTaskDelete( NULL );
    }

TaskFunction_t类型被定义为一个返回void并接受一个void指针作为其唯一参数的函数。所有实现任务的函数都应该是这种类型。该参数可用于将任何类型的信息传递给任务—这在几个标准[演示应用程序任务](https://www.freertos.org/a00102.html)中得到了演示。

任务函数永远不会返回，所以通常实现为连续循环。同样，请参阅RTOS演示应用程序以获得大量示例。

### Task Creation Macros - 任务创建宏
任务函数可以选择使用portTASK_FUNCTION和portTASK_FUNCTION_PROTO宏定义。提供这些宏是为了分别将编译器特定的语法添加到函数定义和原型中。它们的使用是不需要的，除非在文件中明确说明所使用的端口(目前仅为PIC18 fedC端口)。

上述函数的原型可以写成:

void vATaskFunction( void *pvParameters );

或者

portTASK_FUNCTION_PROTO( vATaskFunction, pvParameters );

同样，上面的函数可以写成:

    portTASK_FUNCTION( vATaskFunction, pvParameters )
    {
        for( ;; )
        {
            -- Task application code here. --
        }
    }
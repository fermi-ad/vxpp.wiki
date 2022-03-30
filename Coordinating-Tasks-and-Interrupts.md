Coordinating communications between tasks and interrupt handlers requires special care. Interrupts cannot block, so they can't insert data into message queues or take mutexes to indicate new data is available. The simplest, correct way to communicate is to have tasks disable interrupts while they access shared data:

```c++
static volatile int data = 0;

static void interrupt()
{
    ++data;
}

static void task()
{
    while (true) {
        int dataCopy;

        // ... miscellaneous code

        {
            // Open new scope to define the
            // lifetime of IntLock.

            vwpp::IntLock il;

            dataCopy = data;
        }

        // ... miscellaneous code
    }
}
```

If multiple tasks share data with an interrupt, you can add a mutex. Just make sure the tasks disable interrupts before locking the mutex.

```c++
static Mutex mtx;
static volatile int data = 0;

static void interrupt()
{
    ++data;
}

static void task()
{
    int dataCopy;

    // ... miscellaneous code

    {
        vwpp::IntLock il;
        vwpp::Mutex::Lock<mtx> lock;

        dataCopy = data;
    }

    // ... miscellaneous code
}
```

Sometimes, however, you want to notify the task when the data is updated:

```c++
static vwpp::Event<vwpp::IntSignal> evt;
static volatile int data = 0;

static void interrupt()
{
    ++data;
    evt.wakeOne();
}

static void task()
{
    while (true) {
        int dataCopy;

        {
            vwpp::IntLock il;

            evt.wait(il);
            dataCopy = data;
        }

        // ... miscellaneous code
    }
}
```

In this example, the task disables interrupts and then blocks waiting for the event. In VxWorks, when a task blocks, the OS restores the interrupt mask so interrupts can occur. After the interrupt routine updates the data, it signals the event which unblocks the task. VxWorks restores the interrupt flag before the task runs, so interrupts are again disabled and the task is free to copy the shared data. When the nested scope is closed, the `IntLock` is destroyed and interrupts are enabled (but the task already has the value saved.)

`vwpp::IntLock` and `vwpp::Events` make it easy to interact with interrupts.
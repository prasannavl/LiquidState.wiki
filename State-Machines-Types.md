* **Both Synchronous and Awaitable\* :**

    - **RawStateMachine** - Directly, raw state machines. No protective abstractions or overheads. Typically used as a base for other machines.
    - **GuardedStateMachine** - Lock-free protection over raw state machine. Minimal statemachine for independent usage.

* **Synchronous:**

    - **BlockingStateMachine** - Synchronized using Monitor and blocks until all of the requests are completed one by one. Order is not guaranteed, when parallel triggers are fired due to the nature of locks.

* **Awaitable:**

    - **ScheduledStateMachine** - Schedules the machine implementation to an external TaskScheduler. Thread-safety, order, and synchronization are the responsibility of the scheduler.
    - **QueuedStateMachine** - A lock-free implementation of a fully asynchronous queued statemachine. Order is guaranteed.

\* - Awaitable state machines are a superset of asynchronous machines. All async machines are awaitable, but the opposite `may or may not` be true.
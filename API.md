**IStateMachineCore:**
```c#
public interface IStateMachineCore<TState, TTrigger>
{
    TState CurrentState { get; }
    bool IsEnabled { get; }
    void Pause();
    void Resume();

    event Action<TriggerStateEventArgs<TState, TTrigger>> UnhandledTrigger;
    event Action<TransitionEventArgs<TState, TTrigger>> InvalidState;
    event Action<TransitionEventArgs<TState, TTrigger>> TransitionStarted;
    event Action<TransitionExecutedEventArgs<TState, TTrigger>>
                                                       TransitionExecuted;
}
```


**Synchronous:**

```c#
    public interface IStateMachine<TState, TTrigger> 
           : IStateMachineCore<TState, TTrigger>
    {
        IStateMachineDiagnostics<TState, TTrigger> Diagnostics { get; }

        void Fire<TArgument>(
                ParameterizedTrigger<TTrigger, TArgument> parameterizedTrigger, 
                TArgument argument);
        void Fire(TTrigger trigger);
        void MoveToState(TState state, 
                StateTransitionOption option = StateTransitionOption.Default);
    }
```

**Awaitable:**

```c#
    public interface IAwaitableStateMachine<TState, TTrigger> 
           : IStateMachineCore<TState, TTrigger>
    {
        IAwaitableStateMachineDiagnostics<TState, TTrigger> Diagnostics { get; }

        Task FireAsync<TArgument>(
                ParameterizedTrigger<TTrigger, TArgument> parameterizedTrigger,
                TArgument argument);
        Task FireAsync(TTrigger trigger);
        Task MoveToStateAsync(TState state, 
                StateTransitionOption option = StateTransitionOption.Default);
    }
```
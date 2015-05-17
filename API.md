**APIs:**

**IStateMachineCore:**
```c#
public interface IStateMachineCore<TState, TTrigger>
{
    IEnumerable<TTrigger> CurrentPermittedTriggers { get; }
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
public interface IStateMachine<TState, TTrigger> :
    IStateMachineCore<TState, TTrigger>
{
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
public interface IStateMachine<TState, TTrigger> : 
    IStateMachineCore<TState, TTrigger>
{
    Task FireAsync<TArgument>(
        ParameterizedTrigger<TTrigger, TArgument> parameterizedTrigger,
        TArgument argument);
    Task FireAsync(TTrigger trigger);
    Task MoveToStateAsync(TState state, 
        StateTransitionOption option = StateTransitionOption.Default);
}
```
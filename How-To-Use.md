You only ever create machines with the `StateMachineFactory` static class. This is the factory for both configurations and the machines. The different types of machines given above are automatically chosen based on the parameters specified from the factory.

**Step 1:** Create a configuration:

```c#
var config = StateMachineFactory.CreateConfiguration<State, Trigger>();
```

or for awaitable, or async machine:

```c#
var config = StateMachineFactory.CreateAwaitableConfiguration<State, Trigger>();
```

**Step 2:** Setup the machine configurations using the fluent API.

```c#
    config.ForState(State.Off)
        .OnEntry(() => Console.WriteLine("OnEntry of Off"))
        .OnExit(() => Console.WriteLine("OnExit of Off"))
        .PermitReentry(Trigger.TurnOn)
        .Permit(Trigger.Ring, State.Ringing,
                () => { Console.WriteLine("Attempting to ring"); })
        .Permit(Trigger.Connect, State.Connected,
                () => { Console.WriteLine("Connecting"); });

    var connectTriggerWithParameter =
                config.SetTriggerParameter<string>(Trigger.Connect);

    config.ForState(State.Ringing)
        .OnEntry(() => Console.WriteLine("OnEntry of Ringing"))
        .OnExit(() => Console.WriteLine("OnExit of Ringing"))
        .Permit(connectTriggerWithParameter, State.Connected,
                name => { 
                 Console.WriteLine("Attempting to connect to {0}", name);
                })
        .Permit(Trigger.Talk, State.Talking,
                () => { Console.WriteLine("Attempting to talk"); });
```

**Step 3:** Create the machine with the configuration:

```c#
var machine = StateMachineFactory.Create(State.Ringing, config);
```

**Step 4:** Use them!

* Using triggers:

>
```c#
machine.Fire(Trigger.On);
```
or 
```
await machine.FireAsync(Trigger.On);
```

* Using direct states:

>
```c#
machine.MoveToState(State.Ringing);
``` 
Or its async variants.


* To use parameterized triggers, have a look at the example [here](https://github.com/prasannavl/LiquidState/wiki/Examples).
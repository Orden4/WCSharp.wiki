The periodic events system offers the following features:
- Manages all periodic events on the same timer, while ensuring that each event fires at its appropriate time, and are removed when no longer in use.
- Offers a PeriodicTrigger class to easily create and automatically manage multi-instanceable events.

***
There are two ways to use the periodic events system. The first is using `PeriodicEvents.AddPeriodicEvent(func, period)`. This will create a PeriodicEvent handler that will continue to loop until the `func` returns false. This is mainly intended to be used when a single instance can handle everything, such as e.g. resource ticks in a map.

In most cases, you will want to use a PeriodicTrigger instead. This class allows you to easily create and add multiple instances of a trigger. Due to its design, it is automatically a multi-instanceable event, as each instance is independently managed by the PeriodicTrigger.

To begin using a PeriodicTrigger, we first need to create a new class that implements IPeriodicAction:
```
public class TestTrigger : IPeriodicAction
{
}
```

To implement this interface, simply press ALT+Enter while you have the name of the class selected and choose to implement the interface, which will produce the following:
```
public class TestTrigger : IPeriodicAction
{
	public bool Active { get; set; }

	public void Action()
	{

	}

	public void Dispose()
	{

	}
}
```
From here, we can fill in `Action` with whatever tasks should be done on every tick of this periodic action . When we no longer want the periodic action to continue, simply set `Active` to false. Upon doing so, the `Dispose` method will automatically be invoked, in which you should clean up any necessary data.

Now we just need to actually create our PeriodicTrigger to manage this periodic action. For example, the below code will, for each unit created, attach a periodic action that causes the unit to deal 10 Chaos damage to itself every second for as long as it lives.
```
public class TestTrigger : IPeriodicAction
{
	public static PeriodicTrigger<TestTrigger> periodicTrigger;

	public static void Initialize()
	{
		periodicTrigger = new PeriodicTrigger<TestTrigger>(1.0f);
		PlayerUnitEvents.Register(PlayerUnitEvent.UnitIsCreated, OnUnitCreated)
	}

	private static void OnUnitCreated()
	{
		periodicTrigger.Add(new TestTrigger
		{
			Target = GetTriggerUnit()
		});
	}

	public bool Active { get; set; }
	public unit Target { get; set; }

	public void Action()
	{
		if (UnitAlive(Target))
		{
			Target.Damage(Target, 10.0f, ATTACK_TYPE_CHAOS);
		}
		else
		{
			Active = false;
		}
	}

	public void Dispose()
	{

	}
}
```

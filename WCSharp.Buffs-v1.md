The buff system offers the following features:
* Customise various properties of each buff such as duration, effect and tick interval.
* Automatically manages buffs on any number of targets.
* Automatically handles periodic damage/healing ticks.
* Supports various events such as OnTick or OnExpire.
* Supports dispelling based on custom buff types.

# Usage
For every buff that you want to use, you need to create a new class that extends the Buff abstract class.

You'll want to create a class like this:
```csharp
public class TestBuff : Buff
{

}
```
Next, you can easily use the ALT+Enter combination to fill in the required properties by selecting "Implement abstract class", as well as create the required constructor with "Generate constructor <ClassName>(caster, target)", which will give you something like:
```csharp
public class TestBuff : Buff
{
	public override float Duration { get; set; }
	public override float Interval { get; set; }
	public override float DamagePerInterval { get; set; }
	public override attacktype AttackType { get; set; }
	public override bool IsBeneficial { get; set; }
	protected override string EffectString { get; set; }
	protected override string EffectAttachmentPoint { get; set; }

	public TestBuff(unit caster, unit target) : base(caster, target)
	{
	}
}
```
At this point, you should set these values to the appropriate values for the buff that you are creating.

Similar to the above overrides on core properties of the buff, you can also override a number of methods to extend the behaviour of the buff. These are:
| Method | Description |
|---|---|
| OnApply | Executes immediately upon application of the buff. |
| OnDeath | Executes immediately after Target dies. |
| OnDispel | Executes when an attempt is made to dispel the target. |
| OnDispose | Executes when the buff is removed for any reason whatsoever. |
| OnExpire | Executes when the buff expires by reaching the end of its duration. Does not trigger when the buff is removed via a dispel or target dies. |
| OnTick | Executes every Interval. |

These methods are not automatically overridden, as you probably don't need most or even all of them.

For example, a completed buff may look something like this:
```csharp
public class LivingBomb : Buff
{
	public override float Duration { get; set; } = 15.0f;
	public override float Interval { get; set; } = 1.0f;
	public override float DamagePerInterval { get; set; } = 10.0f;
	public override attacktype AttackType { get; set; } = ATTACK_TYPE_MAGIC;
	public override bool IsBeneficial { get; set; } = false;
	protected override string EffectString { get; set; } = @"Environment\LargeBuildingFire\LargeBuildingFire2.mdl";
	protected override string EffectAttachmentPoint { get; set; } = "origin";

	public LivingBomb(unit caster, unit target) : base(caster, target)
	{
	}

	public override void OnExpire()
	{
		// Kaboom!
	}
}
```

Finally, to apply this buff to a unit, all we need to do is:
```csharp
var caster = GetTriggerUnit();
var target = GetSpellTargetUnit();
var buff = new TestBuff(caster, target);
BuffSystem.Add(buff);
```

As the missile is its own class, it is easily extendable and usable in various ways. For example, instead of always having the duration be the same, it can be based on the level of the ability.

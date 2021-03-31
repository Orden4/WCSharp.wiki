**For basic information on lightning effects, please consult [this thread](https://www.hiveworkshop.com/threads/beginners-guide-to-lightning-effects.220370/) on Hiveworkshop.**

***

The lightning system offers the following features:

* Customise various properties of each lightning such as the duration, fade behaviour and colour
* Automatically manages any number of lightning effects
* Automatically follows moving units, if supplied
* Supports both lightning effects that last a pre-determined duration, or until cancelled.

***

The lightning system is similar in use to the Knockback system, in that you simply need to create a new Lightning object, and then add it to the system using `LightningSystem.Add(<lightning>)`.

The lightning system however, features a lot more customisable properties, many of which you'll want to set before adding it to the system. For example, a typical use of the lightning system will look like this:
```
var lightning = new Lightning("AFOD", caster, target)
{
	Duration = 1.0f,
	FadeDuration = 0.5f,
	CasterHeightOffset = 50f,
	TargetHeightOffset = 50f,
};
LightningSystem.Add(lightning);
```
Note that, if Caster/TargetHeightOffset are not specified, the lightning will be directly on the ground, which will often look strange.

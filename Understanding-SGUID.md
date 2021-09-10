## SGUID
There are three types of Actors in any Unreal Engine world:

* Actors you've placed in the Level by hand.
* Actors that are unique, but only exist at runtime.
* Actors that you spawn multiple instances of same class at runtime.

For each type of Actor above, you have to understand how Unreal Engine identifies these instances.
When you place any amount of instantiated Actors in the Level, Unreal Editor automatically resolves instance ID, these IDs created are the same at runtime.
When you have a Game Mode that is spawned at runtime, and then spawns an instance of a Character, new IDs are created, but you usually treat these Actors as *singleton* Actors. That means, if Savior knows the class of your Game Mode, it doesn't have to care if that Character is *Character_C_0* or *Character_C_55*. It knows that it's the Player's Character.
However when you spawn at runtime any amount of instances of any arbitrary class, the same process of resolving instance IDs is performed by the engine; and Savior cannot assume it knows which Actor is which, because every time the application launches, different IDs will be applied.

So, in order to identify Actors properly, Savior requires a *SGUID* property in the base class of the Actors you are spawning.
Example of a SGUID value, a property of type *Guid* (or FGuid in C++):
> 1D371B88-46704C84-75D4E493-62CCF89A

Savior uses these structs, a composition of various integer values, to properly identify Actor instances, regardless of instance ID these Actors were given by the engine. Because Unreal Engine by default applies *ID shuffling* to Actors when you package a *Shipping Build*, having a *SGUID* value is very important for Savior to be sure it knows who is who when saving and loading data.

So, you have very simple choices to deal with this...
1. Create a value for your SGUID property manually, taking pen note of who is who in your Level.
2. Use [*Create Once* Node](https://i.imgur.com/P1pnhSy.png) for Actors you keep in a list.
3. Use [*Make SGUID* Node](https://i.imgur.com/C02pdNZ.png) for Actors you spawn at runtime, but expect them to act as a *Singleton* entity.


### Example:

This Player Character is spawned at runtime... Here its ID has a suffix  " *_C_0* ", but that can be changed by the engine.
![ID](https://i.imgur.com/xxfaqPd.png)

So, to counter this inconvenience, I add to Blueprint a *SGUID* property and use in its Construction Script a *Make SGUID* node.
![MakeGUID](https://i.imgur.com/C02pdNZ.png)


***

[IMPORTANT]:

Since Fortnite cheaters appeared, Epic Games is encrypting ID of some core actors, like the main playable character.
But they only do this at runtime (shipping package), this is hardcoded into the Unreal Engine.

For the main character, it’s better to simply _Invalidate_ the SGUID value and use it that way, instead of using the Make SGUID nodes in constructor.

You won’t notice that until you package for shipping. In shipping mode Epic seem to add memory address encoded into the internal name of the actor… and that is going to change every time you launch the game (to difficult the work of memory scanners used by cheaters).

So, for a main character, I simply will NOT use the SGUID making nodes in constructor…

I just leave it as a 0000-0000-0000 guid instead.
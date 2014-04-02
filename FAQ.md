# Contents
	
    1. Who made this library?
    2. What inspired you to make this library?
    3. What is an Entity System
    4. How is this library different from EntityX, what are the use cases where it is preferable?
    5. How do I serialize my entities?

# Who made this library?

Miguel Martin (me) is the original author of this library. You may contact him by email: [miguel@miguel-martin.com](mailto:miguel@miguel-martin.com).

# What inspired this library?

Multiple blog posts/articles about entity systems. Such as:

- [Entity Systems are the Future of MMORPG](http://t-machine.org/index.php/2007/09/03/entity-systems-are-the-future-of-mmog-development-part-1/)
- [Entity Systems](http://www.tomseysdavies.com/2011/01/23/entity-systems/)

The [Artemis Framework](http://gamadu.com/artemis/index.html) also originally sparked the idea for this library. And then [entityx](https://github.com/alecthomas/entityx) further ignited this inspiration to continue to work on the library.

# What is an Entity System?

[Here](What-is-an-Entity-System) is your answer.


# How is this library different from EntityX, what are the use cases where it is preferable?

The only similarities between EntityX is the similar syntax to add systems, components, and to create entities and new (custom) components. Some of the implementation is similar (see below on entity handles, this is the only similar implementation detail, I believe), but for the most part it's quite different.

e.g.

Adding a component to an entity in EntityX:
```c++
entity.assign<Position>(1.0f, 2.0f);
```

Adding a component to an entity in anax:
```c++
entity.addComponent<Position>(1.0f, 2.0f);
```

Creating a custom component in EntityX:

```c++
struct Direction : entityx::Component<Direction> {
  Direction(float x = 0.0f, float y = 0.0f) : x(x), y(y) {}

  float x, y;
};
```

In anax:

```c++
struct Direction : anax::Component<Direction> {
  Direction(float x = 0.0f, float y = 0.0f) : x(x), y(y) {}

  float x, y;
};
```

The other similarity is how entity handles are implemented. I originally thought the way that EntityX stores entity handles was quite useful, however, I made a subtle change to the (original) design. 

EntityX's old implementation of entity handle's made it so when you invalidated/destroyed one entity handle, other handles "pointing" to the same entity would not be invalidated. e.g.

```c++
entity2 = entity1;
entity1.invalidate();
// entity2 is still valid
entity2.addComponent<Position>();
```
This is now changed, as EntityX basically does the same thing anax does; contain a count and index for entity IDs. The "count" of an entity's ID is basically incremented whenever an entity is destroyed/invalidated.

---

Here are some major differences:

- Dynamic amount of component types (I may add the option to have a static amount of component types, see #22)
- No "built-in" event system - this leaves to more freedom on how you wish to do it
- Creating/using systems is a new system is similar, but a bit different. Specifically because when you "update" your system, you have to ask the manager(?) for entities with specific components, whereas in anax this is all cached and you can access the entities with specific components you need via `getEntities()` - See [this for EntityX](https://github.com/alecthomas/entityx#systems-implementing-behavior) and [this for anax](https://github.com/miguelmartin75/anax/wiki/Using-the-Library#defining-your-own-system) for specific details (note see #20 and #34 for possible (optional?) differences in future versions of anax)
- Regarding the point above; EntityX may or may not be less efficient in the way it grabs entities with specific components. As anax caches the entities with specific components, within the system, much like Artemis. Although you can probably do this manually with entityx.
- Components in EntityX are retrieved and "stored" in a `entityx::ptr`, which is an alias to a std::shared_ptr. This may make a noticeable difference in performance, of course I don't have evidence, as I haven't benchmarked this difference. anax returns a reference to the component; although this may change in future versions (due to #23)
- In anax there are no ["managers"](https://github.com/alecthomas/entityx#manager-tying-it-all-together) - as I personally didn't think this was an entity system specific feature (which is also true for built-in events)

Also, I have examples (not full game examples), within the repository; I'm not sure if there are any concrete game examples for entityx.

I'm not going to tell you what library to use. Use whatever one you want to. If you don't like something about my library (anax), comment about it, as I am interested to know what I could improve.

# How do I serialize my entities?

Serialisation is yet to come. In the mean time, you can try to serialise on your own, using libraries, such as:

- [cereal](http://uscilab.github.io/cereal/index.html)
- [Boost.Serialization](http://www.boost.org/doc/libs/1_54_0/libs/serialization/doc/index.html)

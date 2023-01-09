There are two motivations for making Bones ECS:

### 1. Rollback Networking Support ( Snapshot/Restore & Determinism )

For Bones games we've decided to go with a rollback networking solution, currently powered by [GGRS]. There are two major features you need to make rollback networking work: **snapshot/restore** and **deterministic gameplay**. Both of these features present challenges in Bevy.

[GGRS]: https://github.com/gschup/ggrs

#### Snapshot/Restore

Snapshot/Restore in bevy can work, but it is also impossible to snapshot several different aspects of Bevy. You must individually register all of the resources and components that you want to be able to snapshot, and you must also avoid anything that uses local system state, such as event readers.

#### Determinism

The Bevy ECS is primarily designed for performance, not determinism, though this may improve over time. Currently the major cause of non-determinism is the query iteration order.

Getting deterministic query iteration requires making a query, collecting the result into a `Vec` and sorting the result by some component in this query. This greatly reduces ergonomics and is also easy to forget to do.

Every time we miss a potential determinism issue, it creates a networking sync bug that can be extremely difficult to find the root cause of, and results in searching the code and guessing where the non-determinism might have been introduced. As the codebase grows, this becomes harder and harder to do.

This also makes things more difficult for new contributors. It's actually already happened that new contributors have added features that work totally fine in local play, but either depended on features that don't support snapshot/restore in Bevy or somehow added non-determinism which was only discovered after merge.

## 2. Modding/Scripting Support

### Previous Attempt: `bevy_mod_js_scripting`

Scripting in Bevy is quite difficult. One of the most flexible solutions, which we have made extensive contributions to is [`bevy_mod_js_scripting`].

It leverages Bevy's reflect functionality, and allows creating bindings into the JS scripting environment to perform arbitrary actions on the Bevy world through JS. When it's complete it will probably be one of the most usable and powerful scripting interfaces to Bevy, but it is still tricky to figure out how to make JS interact with the Bevy world, and when there isn't already a way to do something you need, you have to manually craft new bindings Rust functions on the Bevy world. This is not the fault of `bevy_mod_js_scripting`. It is simply a fact that Bevy's API is difficult to create a complete scripting API for.

We also ran into performance issues.

While the scripting speed was totally sufficient for local play, when running in rollback networking mode, we may need to run up to 8 frames in a 16ms time period. The script bindings were too slow to be able to do everything we needed in that short period of time.

[`bevy_mod_js_scripting`]: https://github.com/jakobhellermann/bevy_mod_js_scripting

### How Bones ECS Helps

Bones ECS is designed to be extremely simple in it's API. This dramatically reduces the complication in creating a scripting API. The plan is to create a simple C API to Bones ECS that can be used to bind practically any scripting language to.

While this won't allow scripts to modify anything in Bevy, it will allow them to change anything that our core game logic can change. So if the game does it, a mod can do it to.
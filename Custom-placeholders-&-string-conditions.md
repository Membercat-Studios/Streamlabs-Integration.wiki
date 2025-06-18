After a while of using the plugin, your config will get quite complex and hard to maintain. To help you organize it better, the plugin provides a few small features that can save you a lot of time when used correctly.

## String conditions
When using conditions, you might want to create some quite complex logic using [nested condition groups](https://github.com/Membercat-Studios/Streamlabs-Integration/wiki/Conditions#nesting-conditions). This can rather quickly result in longer config sections, which is why you can use **string conditions** to write complex expressions in one line. Let's take this example:
```yaml
conditions:
  - "{amount}>100"
  - mode: OR
    conditions:
      - "{message}.>creeper"
      - "{message}.>aw man"
```
Using string conditions, we can "compress" it into only two lines:
```yaml
conditions:
  - "[{amount}>100|({message}.>creeper|{message}.>aw man)]"
```
The brackets seen above are called **condition groups**. You can imagine them like the `conditions:` property in the first example. A condition group can have two different modes, either `AND` or `OR`, determining how conditions will be checked. You can create an `AND` group by using the `[]` brackets, and an `OR` group by using the `()` brackets.

Conditions inside groups can be separated using `|`, and condition groups can contain other condition groups, which allows our example from above to be recreated in a string condition.

## Custom placeholders
Conditions are essential to limit execution on an action, but there are certain scenarios where you might want to have the same or similar logic on multiple actions. Let's say that we have a few actions, spawning mobs that viewers can specify in their donations:
```yaml
spawn_zombie:
  enabled: true
  action: twitch_bits
  conditions:
    - '{message}.>zombie'
  steps:
    - message: '[title]<red>Spawning zombie...'
    - command: 'execute at {player} run summon zombie ~ ~1 ~'

spawn_skeleton:
  enabled: true
  action: twitch_bits
  conditions:
    - '{message}.>skeleton'
  steps:
    - message: '[title]<red>Spawning skeleton...'
    - command: 'execute at {player} run summon skeleton ~ ~1 ~'

spawn_wither:
  enabled: true
  action: twitch_bits
  conditions:
    - '{message}.>wither'
  steps:
    - message: '[title]<red>Spawning wither...'
    - command: 'execute at {player} run summon wither ~ ~1 ~'
```
You can see that we have to repeat a lot, which is going to make it harder to change things like the message displayed, or the position the mob will spawn at. The idea behind **custom placeholders** is that you can create your own placeholders that change based on conditions. Using a custom placeholder, we can simplify all of this to one action:
```yaml
actions:
  spawn_mob:
    enabled: true
    action: twitch_bits
    steps:
      - message: '[title]<red>Spawning {!mob_from_message}...'
      - command: 'execute at {player} run summon {!mob_from_message} ~ ~1 ~'

custom_placeholders:
  mob_from_message:
    default_value: 'zombie'
    skeleton:
      conditions:
        - '{message}.>skeleton'
    wither:
      value: 'wither'
      conditions:
        - '{message}.>wither'
```
You can see that our custom placeholder `mob_from_message` is defined in the `custom_placeholders` property. Custom placeholders can have different **state-based values**, which are all of the values your placeholder can have. A value works just like a [condition group](https://github.com/Membercat-Studios/Streamlabs-Integration/wiki/Conditions#changing-modes), meaning it can have conditions, donation conditions and different modes determining if it should be used. If all conditions of a value match, the placeholder will return the name of that value.

If you want to return a string containing characters that you can't use in a yaml property name (like `:`), you can use the `value` property of the to override the return value (example in the `wither` value above). A custom placeholder can also have a default value, which is used if none of the state-based values have matching conditions. A good thing to keep in mind as well is that the values are processed from top to bottom, meaning if the `skeleton` and the `wither` conditions in our example are both true, `skeleton` will be used. The default value will always be used last, regardless of where it is placed.

Custom placeholders act just like any other placeholder, but look slightly different: `{!my_placeholder}` (the exclamation mark differentiates them from normal placeholders). You can also use custom placeholders in the result or conditions of another custom placeholder, allowing for more complex structures.
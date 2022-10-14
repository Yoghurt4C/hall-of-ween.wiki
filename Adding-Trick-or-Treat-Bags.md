In order to create a fully functional Trick-or-Treat Bag, you will need 2 things: a bag definition JSON and a loot table.

#### Bag JSON
Here's what the default Trick-or-Treat Bag definition looks like:
```json
{
  "tooltips": ["text.trick_or_treat_bag.trick_a_tree"],
  "bagColor": "0xE38A1D",
  "magicColor": "0x9F3C9F",
  "injection_predicates": [
    {
      "starts_with": "entities",
      "max_amount": 3,
      "chance": 0.15
    }
  ]
}
```
There's not a lot, and most of it should be obvious, so I'll keep explanations short.

`"tooltips"` is an Array of Strings, meaning you can put several custom tooltips on a Bag. Each separate String is its own line. They're always Translatable, so you can use a lang file to provide translations.

`bagColor` & `magicColor` are responsible for applying colour to Bags dynamically to make them visually distinct from each other (custom textures are not supported yet). Can be hexadecimal Strings (`"0xFFFFFF"`) or decimal integers (`16777215`).

`injection_predicates` is responsible for the drop rates of the bags themselves. Currently, this only applies to drops from entities, and the predicates are tested against the identifiers of their respective loot tables. 

In case you're not familiar with identifiers, every identifier starts with a namespace (like `minecraft`) and ends with a path (like `entities/sheep/lime_sheep`). These are separated by a colon, but that's not relevant here.

Here's a list of every available predicate:

* `namespace`: The identifier's namespace of the target entity's loot table has to be **equal** to the specified string.
* `contains`: The identifier's path of the target entity's loot table has to **contain** the specified string at any point.
* `negate_contains`: Opposite of the condition above.
* `starts_with`: The identifier's path of the target entity's loot table has to **start with** the specified string.
* `negate_starts_with`: Opposite of the condition above.
* `ends_with`: The identifier's path of the target entity's loot table has to **end with** the specified string.
* `negate_ends_with`: Take a guess.
* `min_amount`: The guaranteed amount of Bags that can drop from a source. Does not affect matching.
* `max_amount`: The maximum amount of Bags that can drop from a source. The total amount is calculated using the Uniform algorithm Mojang uses in loot tables. Also does not affect matching.
* `chance`: The base chance to drop. Calculated using the algorithm Mojang uses in loot tables. Does not affect matching.

"How do I actually use these?", you may ask. Here's how. The `injection_predicates` is an Array of Objects, and every separate object is treated as an OR condition. Every Object can take multiple predicates, which are treated as AND conditions. For example:
```json
    {
      "namespace": "othermod",
      "ends_with": "skeleton"
    },
    {
      "ends_with": "skeleton",
      "chance": 0.01
    }
```
This will result in your Bag being a guaranteed drop from all `skeleton`s from `othermod`, **or** a pretty rare drop from every other `skeleton`.

```json
    {
      "starts_with": "entities/sheep",
      "negate_ends_with": "lime_sheep"
    }
```
This will result in your Bag dropping from every dyed `sheep` **except** for the `lime sheep`. I hope that this is robust enough for you to fine tune your Bags drop sources, should you choose to. However, if it's still not enough, I suggest using something like KubeJS to directly modify the necessary loot tables. You still need to register the bags with this same JSON if you want them to have colors, though.

#### Loot Tables
Prease refer to [this page](https://breezewiki.com/minecraft/wiki/Loot_table) because I'm NOT going to walk you through this mess. I suggest using the `minecraft:barter` type because you get access to the same context, which is basically just the entity (player) trying to open the Trick-or-Treat Bag.
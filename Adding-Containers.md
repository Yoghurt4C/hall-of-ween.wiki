In order to create a fully functional Container, you will need 3 things: a Container definition JSON, a model and a loot table.

#### Container JSON
Here's what one of the default Container definitions looks like:
```json
{
  "name": "text.container.personalized_trick_or_treat_bag",
  "model": "hallofween:personalized_trick_or_treat_bag",
  "tooltips": ["text.personalized_tot_bag.trick_a_tree"],
  "injection_predicates": [
    {
      "starts_with": "entities",
      "max_amount": 3,
      "chance": 0.15
    }
  ]
}
```
There's not a lot, and most of it should be obvious, so I'll keep explanations short. All of these are technically optional, but issues may arise if some are not specified.

`name` is the unmodified name of your Container. If you don't specify this, your container will be called "Empty Container".

`model` is the model your Container uses. ***These have to be placed under `modid/assets/models/item/container`***, otherwise the game will not load your model and you'll get [this](https://github.com/Yoghurt4C/hall-of-ween/blob/master/src/main/resources/assets/hallofween/textures/item/container/missingno.png). Do not specify the full path, just your `modid` and the name of your model JSON: If you're adding more folders (like `models/item/container/somefolder/model.json`), you'll want to type in `"model": "modid:somefolder/model"`. In **1.1.3 onwards** this is optional, and the model path defaults to `modid:name_of_your_container_json`. 

`tooltips` is an Array of Strings, meaning you can put several custom tooltips on a Container. Each separate String is its own line. They're always Translatable, so you can use a lang file to provide translations.

`bagColor` & `overlayColor` are responsible for applying colour to Containers dynamically to make them visually distinct from each other when you are too lazy to supply distinct textures for every single one. Can be hexadecimal Strings (`"0xFFFFFF"`) or decimal integers (`16777215`).

`injection_predicates` lets you add your Container to *any loot table in the game*, based on Identifier predicates specified here. It's also where you define their drop rates. In case you're not familiar with identifiers, every identifier starts with a namespace (like `minecraft`) and ends with a path (like `entities/sheep/lime_sheep`). These are separated by a colon, but that's not relevant here.

Here's a list of every available predicate:

* `namespace`: The identifier's namespace of the target loot table has to be **equal** to the specified string.
* `contains`: The identifier's path of the target loot table has to **contain** the specified string at any point.
* `negate_contains`: Opposite of the condition above.
* `starts_with`: The identifier's path of the target loot table has to **start with** the specified string.
* `negate_starts_with`: Opposite of the condition above.
* `ends_with`: The identifier's path of the target loot table has to **end with** the specified string.
* `negate_ends_with`: Take a guess.
* `min_amount`: The guaranteed amount of Containers that can drop from a source. Does not affect matching.
* `max_amount`: The maximum amount of Containers that can drop from a source. The total amount is calculated using the Uniform algorithm Mojang uses in loot tables. Also does not affect matching.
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
This will result in your Container being a guaranteed drop from all `skeleton`s from `othermod`, **or** a pretty rare drop from every other `skeleton`.

```json
    {
      "starts_with": "entities/sheep",
      "negate_ends_with": "lime_sheep"
    }
```
This will result in your Container dropping from every dyed `sheep` **except** for the `lime sheep`. I hope that this is robust enough for you to fine tune the drop sources for your Containers, should you choose to. However, if it's still not enough, I suggest using something like KubeJS to directly modify the necessary loot tables. You still need to register the bags with this same JSON if you want them to have names and models, though.

### New in 1.1.2
```json
{
   "starts_with":"blocks\\",
   "ends_with":"_log",
   "pools":[
      {
         "rolls":1,
         "entries":[
            {
               "type":"minecraft:item",
               "functions":[
                  {
                     "function":"set_nbt",
                     "tag":"{bagId: hidden_trove}"
                  }
               ],
               "conditions":[
                  {
                     "condition":"match_tool",
                     "predicate":{
                        "tag":"fabric:axes"
                     }
                  },
                  {
                     "condition":"random_chance",
                     "chance":0.0018
                  },
                  {
                     "condition":"entity_properties",
                     "entity":"this",
                     "predicate":{
                        "type":"minecraft:player"
                     }
                  }
               ],
               "name":"hallofween:container"
            }
         ]
      }
   ]
}
```
You can now specify fully featured Loot Pools that will be injected into the target loot tables! However - at least for the time being - you will also have to specify *everything* inside manually. Amount and chance-based predicates don't do anything when the `pools` JsonArray is present and successfully loaded. 

#### Item Models
If you just want a "2D" model resembling almost every item in the game, copy paste one of their JSONs (or one from this mod) and change the path for your texture. If you need something fancy, however, I recommend using [Blockbench](https://www.blockbench.net/) because it lets you make models faster than you can say Eyjafjallajökull.

#### Loot Tables
Prease refer to [this page](https://breezewiki.com/minecraft/wiki/Loot_table) because I'm NOT going to walk you through this mess. I suggest using the `minecraft:barter` type because you get access to the same context, which is basically just the entity (player) trying to open the Trick-or-Treat Bag.
In order to lock a Recipe behind an Advancement, all you'll need is... Those two things, in JSON form.
First, you make any Advancement you want (or even take an existing one):
```json
{
    "parent": "hallofween:discovery/root",
    "rewards": {
        "recipes": [
            "hallofween:candied_apple"
        ]
    },
    "criteria": {
        "has_the_recipe": {
            "trigger": "minecraft:consume_item",
            "conditions": {
                "item": {
                    "items": [
                        "hallofween:recipe_sheet"
                    ],
                    "nbt": "{targetItem: \"hallofween:candied_apple\"}"
                }
            }
        }
    },
    "requirements": [
        [
            "has_the_recipe"
        ]
    ]
}
```

The above advancement will award itself to the Player *only* when the Player consumes a Recipe Sheet tied to a specific Item.

Now that you have your Advancement, just make any **Shaped** or **Shapeless** Crafting Recipe:
```json
{
    "type": "minecraft:crafting_shaped",
    "pattern": [
        "CCC",
        "CGC",
        "WEW"
    ],
    "key": {
        "W": {
            "item": "minecraft:wheat"
        },
        "E": {
            "item": "minecraft:egg"
        },
        "C": {
            "item": "hallofween:candy_corn"
        },
        "G": {
            "item": "hallofween:candy_corn_glaze"
        }
    },
    "result": {
        "item": "hallofween:candy_corn_cake_slice",
        "count": 3
    },
    "advancement": "hallofween:discovery/candy_corn/candy_corn_cake_slice"
}
```
There is no custom Recipe type, all you need to do is add the `advancement` element at any valid point in the JSON object, and point it at your advancement.

When you try to craft your item ingame, you'll notice how the recipe does not output anything. All you need to do is get the relevant Advancement, and your item will become craftable for as long as the Player still has the relevant advancement. Also, every Recipe with an `advancement` field automatically generates a new Recipe Sheet in the relevant creative tab, which can be used for testing, to reward the player with new Recipes in a modpack or just to avoid having to type in Advancement granting commands by hand on a server.
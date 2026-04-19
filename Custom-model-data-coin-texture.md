# Minecraft 1.21.4 and up

The process is almost the same as before 1.21.4, which can be found down this page. The only thing that is different, is the content and location of gold_nugget.json. Create this at `assets/minecraft/items/gold_nugget.json` with the following:

```json
{
  "model": {
    "type": "range_dispatch",
    "property": "minecraft:custom_model_data",
    "fallback": {
      "type": "model",
      "model": "item/gold_nugget"
    },
    "entries": [
      {
        "threshold": 1237777.0,
        "model": {
          "type": "model",
          "model": "minecraft:item/coin"
        }
      }
    ]
  }
}
```

Follow all the other steps of the next paragraph, except for the creation of gold_nugget.json.

# Before Minecraft 1.21.4

<img width="330" height="229" alt="image" src="https://github.com/user-attachments/assets/22acaab5-c146-45f2-9da8-1e271ae34ed8" />

If you have a resource pack already, go to `\assets\minecraft\textures\item` and put your coin.png image in there. Make the file path if it doesn't have the folders. Make a `coin.json`. Go to `\assets\minecraft\models\item` and make a new JSON document. Name it coin.json (*NOTE: Must be .json, not .txt*). Copy and paste the following and save:

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/coin"
  }
}
```

In the same place, make a new JSON document and call it gold_nugget.json. Copy and paste (the number 1237777 can be any number):
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/gold_nugget"
  },
  "overrides": [
    {
      "predicate": {
        "custom_model_data": 1237777
      },
      "model": "minecraft:item/coin"
    }
  ]
}
```

Go to the Coins plugin folder and open the config.yml. Should be \plugins\Coins\config.yml. Change `coin-item: 'sunflower'` to `coin-item: 'gold_nugget'`. Change `custom-model-data: 0` to `custom-model-data: 1237777`. Then save!
```yaml
custom-model-data: 1237777
```

In-game, run `/coins reload`. Load the resource pack, and you will see the custom textures.

### Notes
- Everywhere where it says "coin", it must match with whatever you name your file. Like if you're dropping rubies or skulls etc. "sunflower" should be about to be replaced with anything.
- This website and YouTube video are super helpful:
  - https://misode.github.io/assets/model/?version=1.20.2
  - https://youtu.be/x2QwKFE0aQg?si=4iICan-huSFnc-VR
- If you want make your coin object smaller, then use something like Photoshop and increase the canvas size of the image. For me, my coin is 32x32 but I set my canvas size to 100x100 and was perfect for me.


Thanks to [OasisAvatar](https://www.spigotmc.org/members/oasisavatar.1903622/) and [ApoCalipsiS](https://www.spigotmc.org/members/apocalipsis.715316/).
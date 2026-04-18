It is possible to make a Villager trade withdrawn coins using the `/summon` command, as can be seen in the figure below. To withdraw this coin, `/withdraw 10` was used.

<img width="589" height="388" alt="image" src="https://github.com/user-attachments/assets/dc17149a-1874-46a5-a34c-6f0afb94eedb" />

The most important part in the Villager's JSON is:
```
"minecraft:custom_data":{
  PublicBukkitValues:{
    "coins:coins-type":2,
    "coins:coins-worth":10.0d
  }
}
```
This comes from the plugin, where `"coins:coins-type":2` means that it's a withdrawn coin. You can set what the withdrawn coin's value should be at `"coins:coins-worth":10.0d`. In this example, it is '10.00 Coins'.

Make sure that the following components also match what's in your config.yml:
- `id:"minecraft:sunflower"`
- `{italic:0b,underlined:0b,bold:0b,color:"yellow",obfuscated:0b,strikethrough:0b,text:"10.00 "}`
- `{italic:0b,text:"Coins",color:"gold"}`

Here is the command to summon the villager:
```
/summon minecraft:villager ~ ~ ~ {
  VillagerData:{profession:"minecraft:cleric",level:5,type:"minecraft:plains"},
  Offers:{
    Recipes:[
      {
        buy:{
          id:"minecraft:sunflower",
          count:1,
          components:{
            "minecraft:custom_name":{
              text:"",
              extra:[
                {italic:0b,underlined:0b,bold:0b,color:"yellow",obfuscated:0b,strikethrough:0b,text:"10.00 "},
                {italic:0b,text:"Coins",color:"gold"}
              ]
            },
            "minecraft:custom_data":{
              PublicBukkitValues:{
                "coins:coins-type":2,
                "coins:coins-worth":10.0d
              }
            }
          }
        },
        sell:{id:"minecraft:diamond",count:1},
        maxUses:999999
      }
    ]
  }
}
```
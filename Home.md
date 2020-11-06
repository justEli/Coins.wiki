# Welcome to the wiki of Coins

## Support
You can get support by replying to the Discussion post of the resource on Spigot, or by joining [this Discord server](https://discord.gg/fVwCETj).

## Default config
The default config, split into sections:
```yml
# # # # # # # # # # # # # # # # # # # # # # # # # #
#    █████████            ███                     #   ████████
#   ███░░░░░███          ░░░                      #  ███░░░░███
#  ███     ░░░   ██████  ████  ████████    █████  # ░░░    ░███
# ░███          ███░░███░░███░ ░███░░███  ███░░   #    ███████
# ░███         ░███ ░███ ░███  ░███ ░███░ ░█████  #   ███░░░░
# ░░███     ███░███ ░███ ░███  ░███ ░███  ░░░░███ #  ███      █
#  ░░█████████ ░░██████  █████ ████ █████ ██████  # ░██████████
#   ░░░░░░░░░   ░░░░░░  ░░░░░░ ░░░ ░░░░░░ ░░░░░   # ░░░░░░░░░░
# # # # # # # # # # # # # # # # # # # # # # # # # #
```

The main language used in-game. Included: English, Dutch, German, French, Spanish, Swedish, Chinese, Italian, Hungarian
```yml
language: English
```

Naming of the currency and coins.
```yml
naming:
  symbol: $       # currency symbol
  single: Coin    # single name of a coin item
  plural: Coins   # plural name of a coin item
  color: ffaa00   # the color of the display name
```

Define any kind of coin that you ever dreamt of. Check out [Defining coins](https://github.com/JustEli/Coins/wiki/defining-coins) for explanation.
```yml
coins:
  Block:
    item: gold block
    worth: [10.0, 15.0]
    glow: true
  Ingot:
    item: gold ingot
    worth: [5.0, 9.0]
  Nugget:
    item: gold nugget
    worth: [1.0, 4.0]
    stack: true
```

The way currency and action bars are shown. Check out [Display settings](https://github.com/JustEli/Coins/wiki/display-settings) for explanation.

```yml
display:
  currency: "${naming.currency}${_amount}"
  deposit: "&2+ &a${display.currency}"
  withdraw: "&4- &c${display.currency}"
```
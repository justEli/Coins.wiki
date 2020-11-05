This page is about the `display` section in the config.yml. There are currently three sections in `display`: 

* `currency`, 
* `deposit` and 
* `withdraw`. 

Now, it is important to note that values from around the config can be used for setting an option. For example: `${naming.currency}` means that it will get the `String` value in the config from: 
```yml
naming:
  currency: HERE
```
That means it will also do so for `${display.currency}`. Values starting with a dash like `${_amount}` will be replaced with values from in-game. For `${_amount}` that would be the amount of coins.

| Option      | Default                          | Description |
|-------------|----------------------------------|-------------|
| `currency:` | `"${naming.currency}${_amount}"` |  The way to format currency, with currency symbol and amount by default.           |
| `deposit:`  | `"&2+ &a${display.currency}"`    |  Actionbar to show when depositing coins.           |
| `withdraw:` | `"&4- &c${display.currency}"`    |  Actionbar to show when withdrawing coins.           |
It is possible to set a custom texture for the coin to drop, as a player head. This can be done at the config option `skull-texture`. Setting this config option will ignore the material set at `coin-item`.

You can find different textures on websites like https://minecraft-heads.com/, for example:
- https://minecraft-heads.com/custom-heads/decoration/3005-money-bag

To use this texture, you need to scroll down to `For Developers:` and copy the value from either `Value`, or `Minecraft URL`. Then you need to paste the value at `skull-texture` in the config.yml. Examples of correct values are:
- `skull-texture: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmY3NWQxYjc4NWQxOGQ0N2IzZWE4ZjBhN2UwZmQ0YTFmYWU5ZTdkMzIzY2YzYjEzOGM4Yzc4Y2ZlMjRlZTU5In19fQ=='`
- `skull-texture: 'http://textures.minecraft.net/texture/bf75d1b785d18d47b3ea8f0a7e0fd4a1fae9e7d323cf3b138c8c78cfe24ee59'`
- `skull-texture: 'bf75d1b785d18d47b3ea8f0a7e0fd4a1fae9e7d323cf3b138c8c78cfe24ee59'`

And here is the result after doing `/coins reload` and `/coins drop <player> 20 3`.

<img width="611" height="369" alt="image" src="https://github.com/user-attachments/assets/66b05a61-aa1c-40f0-b485-6f9188052a83" />

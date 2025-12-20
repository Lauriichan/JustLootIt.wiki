This page will explain every setting in every config and how said config is used.

* [`main`](#main)
* [`worlds/*`](#worlds)
<br>

## General concepts

This wiki will note down paths within the config as `path.segment`.<br>
In the config this path would look like this: <br>
```json
{
    "path": {
        "segment": ""
    }
}
```
<br>

## main

In this section you will find all main configs.<br>
These can be found in `plugins/JustLootIt`.

* [`plugin.json`](#pluginjson)
* [`config.json`](#configjson)
* [`message.json`](#messagejson)
* [`refresh_groups.json`](#refresh_groupsjson)
<br>

### plugin.json

The **plugin.json** contains just "debug" settings.

| Path | Description | Default value | Valid values |
| ---- | ----------- | ------------- | ------------ |
| `debug.conversion` | Setting this value to `true` will make it so JustLootIt doesn't delete the `conversion.properties` file after a conversion process is done. <br> This means that next time the server is started, it will start the conversion process again. <br> This will continue until the file is deleted. | `false` | `true`<br>`false`
| `logger.state` | The logger state determines how much debug information JustLootIt should print o the console. `NORMAL` will not print any, while `DEBUG` will print the most important. `EVERYTHING` is used for precise tracking of actions but isn't really used in JustLootIt. | `NORMAL` | `NORMAL`<br>`DEBUG`<br>`EVERYTHING`
<br>

### config.json

The **config.json** contains general settings.
<br><br>

**Path explanations**

| Path | Description |
| ---- | ----------- |
| `cache.player` | This section defines options for the per-player inventory cache. This cache is used to store opened container inventories.<br><br>Whenever a player opens a container inventory which they haven't opened before it will be put inside that cache. If the cache is full the inventory at the bottom of said cache is being deleted, meaning that container can not be accessed again until it refreshes. If it never refreshes it will never be accessible to that player again. The cache has a fixed size for each player and is saved within the main world of the server.<br><br> However if a player opens a container they haven't opened before it will be pushed to the top of the cache. Meaning the inventory will be the last to be deleted.<br><br>Lastly the cache also serves to speed up repeated opening of the same container by keeping inventories in RAM for some time before freeing that memory and saving the inventory to disk. |
| `cache.level` | This section defines options for the per-world container cache. This cache serves to speed up repeated opening of the same container by keeping it in RAM for some time before freeing that memory and saving pending changes to disk. |
| `container` | This section defines options for container behaviour. |
<br>

**Values**

| Path | Description | Default value | Valid values |
| ---- | ----------- | ------------- | ------------ |
| `cache.player.size` | Sets the player inventory cache size. | `20` | Min: `1`<br>Max: `240`<br> <sup>(`48` in 2.13.1 and below)<sup> |
| `cache.player.timeout-inventory-days` | The amount of days a inventory should be kept in the inventory cache without being accessed. | `7` |  Min: `1`<br>Max: `2147483647` |
| `cache.player.keep-in-memory` | The amount of seconds a cached inventory should be kept in RAM before it is being freed. | `120` | Min: `15`<br>Max: `3600` |
| `cache.level.keep-file-open` | The amount of seconds a file should be kept open without access. (This is currently not being used for some reason and set to `180 seconds`, I think it was used before but it isn't at the time of writing this config) | `9000` | Min: `-2147483647`<br>Max: `2147483647` |
| `cache.level.keep-in-memory` | The amount of seconds a container should be kept in RAM before it is being freed. | `600` | Min: `15`<br>Max: `3600` |
<br>

### message.json

This config contains all messages JustLootIt uses.<br>
This section will just describe the syntax instead of which messages exist.<br><br>

**Color codes**
All normal minecraft color codes work including some custom ones
| Code | Description | Color (in Hex) |
| ---- | ----------- | ----- |
| `&0` | A color code for the color black. | `#000000` |
| `&1` | A color code for the color dark blue. | `#0000AA` |
| `&2` | A color code for the color dark green. | `#00AA00` |
| `&3` | A color code for the color dark aqua. | `#00AAAA` |
| `&4` | A color code for the color dark red. | `#AA0000` |
| `&5` | A color code for the color dark purple. | `#AA00AA` |
| `&6` | A color code for the color gold. | `#FFAA00` |
| `&7` | A color code for the color gray. | `#AAAAAA` |
| `&8` | A color code for the color dark gray. | `#555555` |
| `&9` | A color code for the color blue. | `#5555FF` |
| `&a` | A color code for the color green. | `#55FF55` |
| `&b` | A color code for the color aqua. | `#55FFFF` |
| `&c` | A color code for the color red. | `#FF5555` |
| `&d` | A color code for the color light purple. | `#FF55FF` |
| `&e` | A color code for the color yellow. | `#FFFF55` |
| `&f` | A color code for the color white. | `#FFFFFF` |
| `&l` | A color code for making text bold. ||
| `&m` | A color code to strike through text. ||
| `&n` | A color code to underline text. ||
| `&o` | A color code to make text italic. ||
| `&r` | A color code to remove all previous formatting. ||

In addition to minecrafts' normal color codes JustLootIt also supports hex color codes and gradients.<br>
The syntax of which is the following:
| Syntax | Example | Description |
| ------ | ------- | ----------- |
| `&HEX_CODE` | `&#000000` | A normal hex color code. |
| `&[HEX_CODE_1-HEX_CODE_2]` | `&[#000000-#FFFFFF]` | A gradient hex color code. It interpolates between the first color up to the second color. |
| `&[HEX_CODE_1-HEX_CODE_2/COLOR_AMOUNT]` | `&[#000000-#000000/5]` | A gradient hex color code with a defined amount of colors. It interpolates between the first color up to the second color and only uses a defined amount of colors. |

Lastly JustLootIt also has support for placeholders and message references.
| Syntax | Description |
| ------ | ----------- |
| `$placeholder`<br>`$place.holder;` | This is a placeholder. It is replaced by JustLootIt with values. JustLootIt does not support Placeholder API or something similar at the moment. |
| `$#message.name`<br>`$#message.name;` | This is a message reference. It references a known message of JustLootIt. It is used a lot within the translation config to reference the plugins' name or prefix. |
<br>

### refresh_groups.json
<b>COMING SOON</b>
<br>

## worlds

In this section you will find configs which are per-world.<br>
You can find them in `plugins/JustLootIt/worlds/<world>`.<br>

* [`settings.json`](#settingsjson)
<br>

### settings.json
<b>COMING SOON</b>
<br>


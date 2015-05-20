The config is what is used to define the achievements. It is located at `.minecraft/config/achievements.json`. They are loaded every time the world is loaded and sent to the client every time it connects. It is a json array of objects with the objects having the following properties:

Name | Type | Description | Default
---- | ---- | ----------- | -------
id | String | The unique id of this achievement.
name | String | The name of this achievement.
desc | String | The description of this achievement. Is displayed in the hover tooltips.
item | String or Object | What item or block is displayed. If no namespace is given, defaults to minecraft. Using an object can specify meta with properties `id`:String being the item name and `meta`:int being the meta value | minecraft:apple
parent | String | The id of the parent. These two achievements will connect to each other in the achievement page. Optional
color | String | The color that this achievement should be colored. Should match according to the technical name on the [wiki](http://minecraft.gamepedia.com/Formatting_codes#Color_codes). Optional | gray
special | Boolean | Whether to make this achievement special (has spikes). Optional | false
stat | String | The stat id that this achievement should test on.
count | Integer | The value the stat should be at for this achievement to be awarded.
xPos | Integer | The X position of this achievement on the achievement page.
yPos | Integer | The Y position of this achievement on the achievement page.

An example version of this format can be found [here](https://github.com/killjoy1221/Achievement-Get/blob/master/src/main/resources/achievements.json)
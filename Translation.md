In this help, you will find everything you need to use the translation system offered by this plugin.
This innovative translation system allows messages displayed in-game to match the language in which the player is playing.

The languages currently supported by the plugin are [English](https://github.com/DailyCraft/AdvancedSpyInventory/blob/2.2.1/main/src/main/resources/lang/en_us.json) and [French](https://github.com/DailyCraft/AdvancedSpyInventory/blob/2.2.1/main/src/main/resources/lang/fr_fr.json).

If you want to add another language for your server, it's possible! You just need to create a file with the name of the in-game locale code (found [here](https://minecraft.fandom.com/wiki/Language#Languages)) of the desired language. The file extension must be `.json` otherwise it will not be detected by the plugin. You can now copy the entire content of [this file (the one allowing the translation into English)](https://github.com/DailyCraft/AdvancedSpyInventory/blob/2.2.1/main/src/main/resources/lang/en_us.json) and put it in yours, all you have to do is translate.

When translating, please translate only when the text is after `:`, what is in front is a key allowing the plugin to be identified, so it is imperative not to translate them.

You may find that there is a `§` character in places, this allows you to add color to the text using the [standard Minecraft color system](https://minecraft.fandom.com/wiki/Formatting_codes), the `&` character is also possible if you don't have the other on your keyboard. You can totally change the color to customize your server as you wish.

At times the plugin needs to enter values dynamically (for example the player's nickname) that's why you will find in the code the character `%` followed by a letter. You can also customize this dynamic value when it is a number for example and as it is necessary when there is this `%.2f`, the comma makes it possible to arrange the digits in groups of three and `.2` limits the number of decimal places to two.
<br>the different dynamic values used by the plugin are: strings (`%s`), decimal numbers (`%f`) and non-decimal numbers (`%d`).

For some translations there may be two or more dynamic values, but for some languages they may not be displayed in the same order. If you just inverted the two, there will be a problem because the plugin will not know it, that's why it is necessary, between `%` and the letter, to add `1$`, the `1` being at the end callsign, you have to replace it with the position in which it appears in English, after that you just have to reverse the two in your language.
<br>For example:
<br>English translation: `%s text in english %d`
<br>Your language translation: `%2$d text in your language %1$s`
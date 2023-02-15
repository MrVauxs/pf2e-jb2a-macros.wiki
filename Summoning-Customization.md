### Filtering Creatures
You can customize what creatures you can summon by using arguments to filter the creature list when using the Summon Anything macro. This allows you to modify existing animations to be more or less restrictive, as well as create summon animations for homebrew summoning spells or abilities.

This is all the possible arguments you can put into the "Send Args" box in Automated Animations, separated by commas.

![image](https://user-images.githubusercontent.com/32039708/212222843-667781f9-03cf-46d9-99fa-7f6b74c06092.png)


| Argument | Definition | Example |
| -------- | ---------- | ------- |
| traits-or | Filters the creatures by traits (including size and alignment). A creature can adhere to just ONE of the listed traits. | `traits-or-undead-beast` |
| traits-and | Filters the creatures by traits (including size and alignment). A creature MUST adhere to all of the listed traits. | `traits-and-lawful` |
| uncommon | Allows for uncommon, rare, and unique selections, which by default are not allowed. _You can also enable this in module settings for all summoning menus._ | `uncommon` | 
| summon-spell | Limits the level of the creature according to the level of the summoning spell, using the usual "[Summon Animal](https://pf2etools.com/spells.html#summon%20animal_crb)" upcasting. | `summon-spell` |
| exact-level | Filters the creatures by an exact level. | `exact-level-5` |
| level | Filters the creatures by a level range. First value filters for creatures of the same level or higher (`>=`), and the second value filters for creatures of the same level or lower (`<=`). Can act the same as exact-level. | `level-1-5`, `level--1--1` |
| has-image | Filters the creatures by whether they have an image or not. Useful if you have the [Pathfinder Token Pack: Bestiaries](https://foundryvtt.com/packages/pf2e-tokens-bestiaries) module. _You can also enable this in module settings for all summoning menus._ | `has-image` |
| source | Filters the creatures by the compendium packs they originate from. Multiple sources can be separated by `\|`. | `source-pathfinder-bestiary-3\|pathfinder-bestiary-2` |
| name | Filters the creatures by name. Multiple names can be separated by `\|`. | `name-Raven\|Spiritual Guardian\|Dire Wolf` |
| random-creature | Randomly determines what will be summoned, selecting randomly from the filtered list by other arguments. Removes the option for the player to pick what they are going to summon.`*` The GM will still know what will get summoned in the Summoning Request notification. | `random-creature` |
| random-amount | Randomly determines the amount of creatures that will be summoned. Removes the option for the player to pick how many things they are going to summon.`*` The GM will still know how many things will get summoned in the Summoning Request notification. | `random-amount-1-9` |
| unique | An in-house solution to some more complicated summoning filters. You shouldn't worry about these. | `unique-lesser-servitor` |

`*` If both `random-creature` and `random-amount` are added, the player only gets to choose where they are going to spawn the creature. The menu to choose what creature and/or how many of a creature they are spawning no longer appears. The player will be able to tell what will get summoned when selecting the location.

### Customizing Animations
The below video is a good example of how you can customize your summoning animations. You must be able to summon with the action you are trying to change the summoning animation of.

> https://files.catbox.moe/ont60g.mp4

**Please note that removing the Opacity 1 macro will cause the token to never become visible. Either replace it or don't remove it.**

In the end, all the steps can be read in the **Summoning Animation Template** downtime Action found in _PF2e Animations Actions_ compendium.

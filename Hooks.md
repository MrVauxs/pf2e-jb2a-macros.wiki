## Hooks Table
Starting with v2.9.0, PF2e Animations is adding new hooks to make creating mechanically complex animations easier. Below is a table of such hooks you can use.

 **All of them start with `pf2eAnimations.`, so ex. `pf2eAnimations.equipOrInvestItem`**

| Hook | Args | Info |
|------|------|--------|
| `equipOrInvestItem` | string\|boolean, object | Returns "invested", "equipped", or `false` and the item data itself. |

## Ok, but how do I use them?

How Hooks work in detail are best described [here](https://foundryvtt.wiki/en/development/guides/Hooks_Listening_Calling), but to give a quick introduction, hooks allow you to create functions that are ran everytime something happens.

As such, you can create for example: Sequencer animations that run whenever an item is equipped, or a token takes damage.
Here I will provide an example on how to do the former. You can copy paste this into a macro and then run it, to see that equipping any item will 

```js

function equipItem() {

}

Hooks.on("pf2eAnimations.equipOrInvestItem", equipItem)
// To disable the hook, replace the above "on" with "off" so it's "Hooks.off"
```
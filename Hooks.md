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
// "status" tells us in what state the item is in, such as "equipped", "invested", or simply false, which means neither.
// "data" is the item data, letting us find the actor it belongs to, it's name, it's properties, etc.
async function equipItem(status, data) {
    
    // Change this to 
    const name = "Chain Mail"

    // Checking if:
    // 1. the item is equipped
    // 2. the item is the same name as written above
    if (status === "equipped" && data.name === name) {

        // Checking if a token exists that we can put the animation on. If there is no token available, we will exit early.
        const token = data.actor.getActiveTokens()[0]
        if (!token) return;

        // The Animation Sequence
        new Sequence()
            .effect()
                .file("jb2a.shield.01.complete.01.blue")
                .attachTo(token)
                .persist()
                .scaleToObject(2)
                .origin("shield")
            .play()
    } else {
        // If the item is not equipped or invested, we will end the animation.
        await Sequencer.EffectManager.endEffects({ origin: `shield`, object: token })
    }
}

Hooks.on("pf2eAnimations.equipOrInvestItem", equipItem)
// To disable the hook, replace the above "on" with "off" so it's "Hooks.off"
```
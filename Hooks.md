Starting with v2.9.0, PF2e Animations is adding new hooks to make creating mechanically complex animations easier. Below is a table of such hooks you can use.

### **All of them start with `pf2eAnimations.`, so ex. `pf2eAnimations.equipOrInvestItem`**
| Hook | Args | Info |
|------|------|--------|
| `equipOrInvestItem` | string\|boolean, object | Returns "invested", "equipped", or `false` and the item data itself. |
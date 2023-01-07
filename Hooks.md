Introduced in 2.9.0, PF2e Animations now provides hooks for ease of automating certain types of animations, particularly those when an item is equipped or invested.

Below is a table of such hooks and what macros are currently attached to them.

| Hook | Args | Macros |
|------|------|--------|
| `pf2eAnimations-equipOrInvestItem` | `String` \|\| `Boolean` ("invested", "equipped", or false), `Object` (item data) | Aeon Stone |

You can disable the above animations using the "Disable Animation Hooks" setting. This still allows you to use the hook for your own macros!  
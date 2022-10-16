The basics of installing and enabling modules overall can be found [here](https://foundryvtt.com/article/modules/). 

## Automatic
You can install and update the modules animations by going to PF2e Animation Macros settings and clicking "Update Menu" 
![image](https://user-images.githubusercontent.com/32039708/196046239-0b69810f-b0f4-462d-b547-b7fc1392d8ee.png)

The resulting pop-up will tell you the effects that are going to be added, updated, or ignored.

## Manual

You can manually install the animations by downloading the autorecognition file for [Automated Animations](https://github.com/otigon/automated-jb2a-animations), by going to the [latest release](https://github.com/MrVauxs/pf2e-jb2a-macros/releases/latest) and downloading the [autorec.json](https://github.com/MrVauxs/pf2e-jb2a-macros/releases/latest/download/autorec.json) file.

Once downloaded, head over to the Automated Animations settings and Configure Automatic Recognition.
![image](https://user-images.githubusercontent.com/32039708/196046321-13ee81c4-05d5-4a52-a1da-a1f33d43b25b.png)

At the bottom of the menu, you have the **Menu Manager**, and upon clicking it, **Overwrite / Merge Menu**. This is where you input the file.
![image](https://user-images.githubusercontent.com/32039708/196046333-cd7dcff8-29f9-426b-bb2f-6d9753a38f06.png)

![image](https://user-images.githubusercontent.com/32039708/196046370-595ca871-c3b9-40f0-ac25-2ecdccde08b0.png)

If you haven't created any effects of your own, I recommend Overwriting. If you have made your own animations, note that Overriding is going to delete those entries, so instead use Merge. The How-To on updating _existing_ entries can be found below.

### Updating the Autorecognition Settings while keeping your custom effects.
If you want to keep your own custom effects, you can update your existing settings without losing your custom ones by doing the following:
1. **Export** your existing menu to a separate file
2. **Override** the menu in Foundry with the new PF2e x JB2A autorec file
3. **Merge** the newly overriden menu with your exported file

***Note that this still overrides any changes you made to the pre-existing animations!!!***
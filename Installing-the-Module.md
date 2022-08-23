The basics of installing and enabling modules overall can be found [here](https://foundryvtt.com/article/modules/). 

Beyond that, this module is created to accompany the **PF2e Community Complete Autorec** file for [Automated Animations](https://github.com/otigon/automated-jb2a-animations), which can be downloaded by going to the [latest release](https://github.com/MrVauxs/pf2e-jb2a-macros/releases/latest) and downloading the [autorec.json](https://github.com/MrVauxs/pf2e-jb2a-macros/releases/latest/download/autorec.json) file.

Once downloaded, head over to the Automated Animations settings and Configure Automatic Recognition.
![image](https://user-images.githubusercontent.com/32039708/174436836-fab72b76-525e-40b9-8be2-d23c3b6d8ab8.png)

At the bottom of the menu, you have **Overwrite / Merge Menu**. This is where you input the file.

If you haven't created any effects of your own, I recommend Overwriting. If you have made your own animations, note that Overriding is going to delete those entries, so instead use Merge. The How-To on updating _existing_ entries can be found below in [Updating the Autorecognition Settings](https://github.com/MrVauxs/pf2e-jb2a-macros/blob/main/README.md#updating-the-autorecognition-settings).

![image](https://user-images.githubusercontent.com/32039708/174436900-f1e9b74a-7261-404a-b738-ce0a34622592.png)

And that's it!

Hopefully in the future automatic merging / overwriting of AA's autorec settings will be possible, but currently it is manual.

### Updating the Autorecognition Settings
If you want to keep your own custom effects, you can update your existing settings without losing your custom ones by doing the following:
1. **Export** your existing menu to a separate file
2. **Override** the menu in Foundry with the new PF2e x JB2A autorec file
3. **Merge** the newly overriden menu with your exported file

**Note that this still overrides any changes you made to the pre-existing animations!**
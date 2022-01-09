_Links to the CrossOver website on this page are affiliate links. If you choose to purchase a copy through them the Legendary author will receive a little kickback ❤️_

## 0. Install CrossOver

If you haven't already head over to the [CrossOver website](https://www.codeweavers.com/crossover/download?ad=892) and obtain a copy. The Free Trial is fully functional, and allows for you to run and test any application you want.

Note that since Legendary uses CrossOver's wine directly you're bound by the expiry date of the bottle, not the GUI. This is 15 days after the bottle has first been used to launch an application.
The trial and bottle expiry resets for every version, so if you want to try something again in the future you can do so without worrying about having already tried CrossOver.

<!-- Technically an expired bottle can be reset by removing the `.eval` file from its root folder. For obvious reasons, this isn't documented. -->

CodeWeavers also provide a simple step-by-step tutorials for (un-)installing CrossOver on your Mac:  
[How to install CrossOver Mac](https://www.codeweavers.com/support/wiki/mac/mactutorial/install?ad=892)  
[How to remove Crossover from your Mac](https://www.codeweavers.com/support/wiki/mac/mactutorial/uninstall?ad=892)

Finally, if you do want to purchase a copy of CrossOver you can save a bit _and_ support Legendary development by purchasing it through my [affiliate link](https://www.codeweavers.com/?ad=892) and use the coupon code `LEGENDARY15` on the [CodeWeavers Store](https://www.codeweavers.com/store?ad=892&dealcode=LEGENDARY15#cxmac) (clicking this link should apply the code automatically).

## 1. Create Bottle
First, select Bottle -> New Bottle in the menu bar or click the "plus" in the lower left corner:

<img width="600" alt="Create new Bottle" src="https://user-images.githubusercontent.com/3123295/147656199-5b3c4428-ab69-4875-8dce-b6fbb87a78c0.png">

In the following dialog, select a name for the Bottle ("Legendary" is recommended for the easiest setup) and set the type to "Windows 7 64-bit".

<img width="600" alt="Bottle Configuration" src="https://user-images.githubusercontent.com/3123295/147656380-5426a005-b95b-45d7-8e7e-ba7c6df4db39.png">

**Note:** Other types may work, but for the best compatibility you should try Windows 7 x64 first. You can configure legendary to use different bottles per app via the config or interactive setup.

## 2. Enable DXVK

To enable DXVK right-click (or control-click) the bottle on the left hand side and find the option in the right click menu:

<img width="600" alt="Enable DXVK" src="https://user-images.githubusercontent.com/3123295/147656196-209004a2-9257-4b9c-80c9-c3f0efb5fe47.png">

Alternatively you can also access this menu from the menu bar after the bottle has been selected on the left.

## 3. Use Bottle in Legendary

If the bottle is named "Legendary" it will be used automatically when using `legendary launch <App Name>` for a non-native application. For many titles that is all you need to do!

For more options when launching a game you can use the interactive setup using `legendary launch <App Name> --crossover` to choose a bottle and optionally save it to the config file.

Alternatively you can run `legendary crossover [App Name]` to set up a an app, or set the global defaults without also launching a game.

Finally you can use the `--crossover-bottle <Name>` parameter or `crossover_bottle` config option directly to set the bottle you want to use on launch.

## Experimental automatic Bottle setup

Once CrossOver is installed, skip from Step 0 to here. Run `legendary crossover --download`, this will guide you through a mostly automated download and setup of a new bottle preconfigured for Legendary. 

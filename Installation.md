On your ILIAS Server:

**Note:** it is assumed that you are already in ILIAS web root directory

* `mkdir -p Customizing/global/plugins/Services/Repository/RepositoryObject`
* `cd Customizing/global/plugins/Services/Repository/RepositoryObject`
* `git clone https://github.com/Minervis-GmbH/BigBlueButton-Ilias-Plugin.git BigBlueButton/`
* `cd BigBlueButton`
* log in to ILIAS as `administrator` and go to the `administration` page
* select `Plugins` in the menu on the right (for ILIAS6.x go to `Administration>Extending ILIAS>Plugins`)
* look for `BigBlueButton` from the table of plugins and click a drop down button
* Select install from menu and then select `activate`
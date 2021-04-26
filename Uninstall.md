- log in to ILIAS as `administrator` and go to the administration page
- select `Plugins` in the menu on the right (for ILIAS6.x go to `Administration>Extending ILIAS>Plugins`)
- Look for `BigBlueButton` from the table of plugins and click a drop down button
- Select deactivate(if activated) and then select uninstall from the drop down menu.
- After uninstall, we need to remove the plugin from the `Customising` directory of Ilias installation(to remove it from plugin list of Ilias).
	- Go to ILIAS web root directory
	- Then execute `cd Customizing/global/plugins/Services/Repository/RepositoryObject`
	- Inside `RepositoryObject` run `rm -r BigBlueButton` command to delete the plugin from ilias
 

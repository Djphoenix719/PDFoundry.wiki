You have 2 options.

1. Completely uninstall v0.1.0 by following the 0.1.0 guide in reverse, then follow the 0.2.0 guide.
2. Make the following changes

***

1. Delete the CSS reference from your `system.json` (this is done via injection now so there is less to worry about)
2. Add the new data type to your `template.json` (see the 0.2.0 guide)
3. Change the call to `ui.Foundry.register` to `ui.Foundry.registerSystem('system name')` and change the hook from `ready` to `setup`
Changing the admin URL will cause the extension to create new "vanilla" versions of any existing grid that was displayed under the previous admin URL, because their _module name_ can not be matched anymore.
Follow these steps to convert the old grids so that they will be used again by the extension :

1. Make sure that no other user is connected to the admin while you convert the grids (otherwise they could interfere with the cleanup process).
2. Go to **System** > **Custom Grids** > **List**, and search the custom grids that are using the new admin module name (field: **Module name**). Delete all of those grids*.
3. In your Magento database, apply this query (adapted to your values) : `UPDATE customgrid_grid SET module_name = "[your_new_admin_module_name]" WHERE module_name = "[your_old_admin_module_name]"`.
4. The extension should start using the old grids again. Should this not be the case, do not hesitate to [post an issue](https://github.com/mage-eag/mage-enhanced-admin-grids/issues).

_* You will lose any customization made after having changed the admin URL. If you would like to keep some of the new grids, delete their old equivalent instead before **step 3** (they should share the same block type, same block ID and same controller name)._
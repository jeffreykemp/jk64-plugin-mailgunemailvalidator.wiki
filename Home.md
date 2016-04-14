Welcome to the jk64-plugin-mailgunemailvalidator wiki!

* [Plugin Attributes](https://github.com/jeffreykemp/jk64-plugin-mailgunemailvalidator/wiki/Plugin-Attributes-Reference)
* [Plugin Events](https://github.com/jeffreykemp/jk64-plugin-mailgunemailvalidator/wiki/Plugin-Events-Reference)
* [CSS Classes](https://github.com/jeffreykemp/jk64-plugin-mailgunemailvalidator/wiki/CSS-Classes)

## Tips & Best Practices

### Multiple email items on a page

When you add the plugin to a page, the default **Affected Elements - Selection Type** is "Item(s)" but this forces you to enumerate the IDs of all email address items on the page.

Instead, it is recommended to use a class instead:

1. Set **Affected Elements** - **Selection Type** to "jQuery Selector"
2. Set **jQuery Selector** to a class selector, e.g. `.validateemail` (note the leading dot (.)).
3. Add this class to each email address item on your page - edit each item, set **Advanced** - **CSS Classes** to `validateemail` (note: no leading dot!).

This way, you can apply this behaviour to any item on the page as required, and you don't need to maintain a list of item IDs in the dynamic action.

### Running the validator manually

To programmatically trigger the validator, run this javascript:

`$("#P1_ITEM").focusout();`
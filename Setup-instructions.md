## Configuration

After installing the FoxyCart module, visit the settings page to configure your site's Foxy.io integration: Administration > FoxyCart > Settings.

## Blocks

There are two blocks supplied by the FoxyCart module which display the cart status to the user. These blocks can be added to your page(s) via Layouts: Administration > Structure > Layouts. These blocks can also be themed by overriding the `foxycart-full-cart-block.tpl.php` and `foxycart-summary-cart-block.tpl.php` templates.

## Creating Product Pages

Now you can start creating links for your products so they can be added to the user's cart. Details for creating product links/forms can be found in the <a href="https://wiki.foxycart.com/v/2.0/products#creating_a_product">Foxy.io wiki</a>. These links and form inputs can be added directly to a Backdrop content page using the "Full HTML" input format.

## Validation

To prevent tampering with your add-to-cart code (e.g. users changing prices, etc.), you can enable validation of your links/forms by calling `foxycart_add_validation()` and passing it your link/form HTML code. For example:

```php
$form = '<form action="https://MYDOMAIN.foxycart.com/cart" method="post" accept-charset="utf-8">';
$form .= '<input type="hidden" name="name" value="PRODUCT_NAME">';
...
$form = foxycart_add_validation($form);
```

Make sure you enable validation in your Foxy.io admin settings too (see below).

## Foxy.io Admin Settings

The following settings can be configured on the Foxy.io dashboard's [Advanced Settings](https://admin.foxycart.com/admin.php?ThisAction=EditAdvancedFeatures) page...

### Datafeed:

To enable Foxy.io logging to Backdrop's DB log, check the "Would you like to enable your store datafeed?" box, then provide the "Datafeed URL" as: `[YOUR-DOMAIN]/foxycart/datafeed`. Once enabled, you can view the logged datafeed transactions in your Backdrop site: Administration > Reports > Recent log messages.

### Single Sign-On:

To allow your site's users to checkout with their Backdrop login, check the "Enable Single Sign On" box, then provide the "Single Sign On URL" as: `[YOUR-DOMAIN]/foxycart/sso`.

### Validation:

To enable link/form validation and prevent tampering, check the "Would you like to enable cart validation?" box.
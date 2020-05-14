**Introduction**

This manual is for the installation, configuration and the use of the payment module for osCommerce v2.x and UniversalPay. Before installing ensure you have the required details for setup. You will need:

- UniversalPay Merchant ID
- UniversalPay password
- UniversalPay payment plugin
- osCommerce administrator login details.

## System requirements:

osCommerce version 2.x

## Installation

1. Upload the contents of the folder (including `admin`,`ext`,`images`,`includes`) to the<root> folder of your osCommerce installation
2. Make sure the Web User have write permissions to the following file `<admin>/orders.php`, because it will be extended to allow managing order transactions
3. Log into the osCommerce's back office, Navigate to Modules > Payment , and click `Install Module` button. Select `UniversalPay` module and click `Install Module` button. Then you will see the module installed successfully like below:

![](https://github.com/learyeoin/media/blob/master/monetainstall.PNG)

## Configuration

1. Next click `Edit` button on the module, you will see the configuration panel:

![](https://github.com/learyeoin/media/blob/master/monetaconfig.PNG)

1. Fill in the merchant ID, password and the Brand ID, select the payment mode and payment action, enable the module, then click on the `save` button at the bottom.

## Capture

For authorized transactions you can create capture directly to IPG back office from osCommerce. To do this open an order and scroll down to the bottom of the page, you will see the Capture button shown like the screenshot below:

![](https://github.com/learyeoin/media/blob/master/moneta%20auth.PNG)

## Void

For authorized transactions you can void directly to IPG back office from osCommerce. To do this open an order and scroll down to the bottom of the page, you will see the Void button shown like the screenshot below:

![](https://github.com/learyeoin/media/blob/master/moneta%20auth.PNG)

##


## Refunds

For paid transactions you can create refunds and send them automatically to IPG back office from osCommerce. To do this open an order and scroll down to the bottom of the page, you will see the Refund button shown like the screenshot below:

![](https://github.com/learyeoin/media/blob/master/moneta%20refund.PNG)

## Security

Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:

- It&#39;s more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
- Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.

What if I don't want to set up SSL/TLS yet?

- You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
- To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.

## Add new Currency

Navigate to Localization > Currencies , add a new Currency as Euro like below:

![](https://github.com/learyeoin/media/blob/master/oscommerce%20currency.png)
If that does not work then you can change the Currency in the english.php file which can be found at: `catalog` >`includes` > `languages` and change to
define('LANGUAGE_CURRENCY', 'CZK'); if you wish to change to CZK. 
Then ensure to have set "Switch To Default Language Currency" set to `True` as below:
![](https://github.com/learyeoin/media/blob/master/currency%20switch.PNG)

# BotAlert/BotBlock MediaWiki Plugin.
**We're sorry, but BotAlert/BotBlock is no longer available.**

## BotAlert/BotBlock MediaWiki Plugin

This plugin provides MediaWiki with an invisible CAPTCHA replacement. 

It requires a BotAlert and/or BotBlock account at [http://pramana.com].
Get your BotAlert/BotBlock keys (aka. CustID and AuthToken) by creating an account at [http://www.pramana.com/account], then add your domain and click on “Service URLs” link for your domain on the My Account page.

The plugin should work with MediaWiki versions 1.10.x and up.
It has been tested with MediaWiki versions:
  * 1.10.1
  * 1.13.1
  * 1.15.3
  * 1.15.4

More information on this extension can be found here: [http://www.mediawiki.org/wiki/Extension:BotAlert]

##  Details
Add this to your LocalSettings.php:
```
$wgBotAlertConfigCustID = "replace-me";   # your custid (see below)
$wgBotAlertConfigAuthToken = "replace-me"; # your auth-token (see below)
$wgBotAlertConfigHaveBotBlock = true;
$wgBotAlertConfigNeutralScoreIsAcceptable = false; # should neutral score be accepted or denied
$wgBotAlertNoScriptAction = true;  # if true, do not allow noscript/JS disabled browsers to pass
require_once( "$IP/extensions/BotAlert/BotAlert.php" );
$wgBotAlertTriggers['edit']          = true; # enable protection on page edits
$wgBotAlertTriggers['createaccount'] = true;  # enable protection on new account creation
$wgBotAlertTriggers['login']      = true;  # enable protection on user login
```
_(To get your CustID and AuthToken, login to your BotAlert/BotBlock account at pramana.com, go to Domain Management, then "View service URLs". Your service URL looks something like this: `http://<server>/AUTH?custid=<your custid>&auth=<your auth-token>`
)_

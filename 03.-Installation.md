The plugin can be installed via [Command-Line Interface][CLI]. Its also published on [PhoneGap Build][PGB] and Cordova's [Plugin Registry][CPR].

## Local Environment
Requires setup and maintenance of your mobile development environment and different toolchains for each platform provider. This pre-installation is necessary regardless of whether you do the majority of your work in the SDK or use the CLI for your build cycle.

Use the following command to always use the latest version of the plugin:
```
cordova plugin add https://github.com/katzer/cordova-plugin-local-notifications
```
or to use an specific version:
```bash
# Plugin Registry
cordova plugin add de.appplant.cordova.plugin.local-notification@0.8.0
# Github
cordova plugin add https://github.com/katzer/cordova-plugin-local-notifications#0.8.0
```
or to install a custom version use the optional _--searchpath_ flag:
```
cordova plugin add de.appplant.cordova.plugin.local-notification --searchpath path
```

## PhoneGap Build
Local development involves installing and maintaining multiple native SDKs as well as the Cordova/PhoneGap SDK. PhoneGap Build takes this headache away! Its a cloud service for compiling PhoneGap applications.

Add the following xml to your config.xml to always use the latest version of this plugin:
```xml
<gap:plugin name="de.appplant.cordova.plugin.local-notification" />
```
or to use an specific version:
```xml
<gap:plugin name="de.appplant.cordova.plugin.local-notification" version="0.8.0" />
```
More information can be found [here][PGB_plugin].

## Removing the Plugin
Use the following command to remove the plugin from your project:
```
cordova plugin rm de.appplant.cordova.plugin.local-notification
```

## Dependencies
- [org.apache.cordova.device][device_plugin] *(since v0.6.0)*

Cordova does care about them if they are missing.


[CLI]: http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-line%20Interface
[PGB]: http://docs.build.phonegap.com/en_US/index.html
[CPR]: http://plugins.cordova.io/
[PGB_plugin]: http://docs.build.phonegap.com/en_US/configuring_plugins.md.html#Plugins
[device_plugin]: https://github.com/apache/cordova-plugin-device
Sometimes the README might not be clear on how to use the plugin. This page provides some community driven examples to help you along your way.

## Installing
Navigate to your Cordova project and paste this
cordova plugin add https://github.com/katzer/cordova-plugin-local-notifications.git && cordova prepare

## Adding a notification
    function onDeviceReady() {
    // Now safe to use the Cordova API
    window.plugin.notification.local.add({
        id: id, //Can be number or string
        date: date, //Scheduled time for notification to trigger
        title: title, //Title 
        message: message, //message
        badge: 1,
        repeat: repeatFrequency, 
        json: JSON.stringify(json)
        }, function () { //Callback
            console.log("Added:");
            _alertOnTrigger(); 
        });
    }


    document.addEventListener("deviceready", onDeviceReady, false);

Notice that the callback passed to the local.add is fired when the notification is __**added**__. The callback does not get fired when the notification occurs.

## Reacting to a local notification.
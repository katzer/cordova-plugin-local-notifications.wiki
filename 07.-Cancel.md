Cancelation of notifications is possible as long as they haven't been triggered or if they have a repeating interval. Cancel a triggered notification is equivalent to clear them.

## Semantic
If you cancel a scheduled local notification, it will ...
- not be triggered anymore
- be cleared out from the notification center

## Interface
The plugin provides `cancel()` to cancel a single or multiple notifications and `cancelAll()` to cancel all scheduled or triggered notifications.

The _cancel_ interface requires a single notification ID or an array of IDs and optionally a callback function and a scope as second and third argument. The default scope does point to the _window_ object.

The _cancelAll_ interface requires no argument or optionally a callback function and a scope as arguments. The default scope does point to the _window_ object.

#### Single notification
```javascript
cordova.plugins.notification.local.cancel(1, function() {
    alert("done");
});
```

#### Multiple notifications
```javascript
cordova.plugins.notification.local.cancel([1, 2], function() {
    alert("done");
});
```

#### All notifications
```javascript
cordova.plugins.notification.local.cancelAll(function() {
    alert("done");
}, this);
```

## Events
There are two event types to get informed when a notification has been canceled. The `cancel` event will be fired for each notification if you call _cancel()_. The `cancelall` event behaves analog to the _cancelAll()_ interface.

#### _cancel_ Event
```javascript
cordova.plugins.notification.local.on("cancel", function(notification) {
    alert("canceled: " + notification.id);
});
```

#### _cancelall_ Event
```javascript
cordova.plugins.notification.local.on("cancelall", function() {
    alert("canceled all");
}, this);
```

## Further Informations
Use `getIds()` to find out which notifications have been already triggered or are scheduled and are available for canceling from the notification manager.

The following example is equivalent to _cancelAll()_:
```javascript
cordova.plugins.notification.local.getIds(function(ids) {
    notification.local.cancel(ids);
}, cordova.plugins);
```

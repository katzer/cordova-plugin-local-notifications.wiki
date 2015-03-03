Clearing notifications is possible when they are triggered and present in the notification center. Clearing a not yet triggered notification takes no effect.

## Semantic
If you clear a scheduled local notification, it will be cleared out from the notification center. But will trigger in future if not yet triggered or repeating.

## Interface
The plugin provides `clear()` to clear a single or multiple notifications and `clearAll()` to clear all triggered notifications.

The _clear_ interface requires a single notification ID or an array of IDs and optionally a callback function and a scope as second and third argument. The default scope does point to the _window_ object.

The _clearAll_ interface requires no argument or optionally a callback function and a scope as arguments. The default scope does point to the _window_ object.

#### Single notification
```javascript
cordova.plugins.notification.local.clear(1, function() {
    alert("done");
});
```

#### Multiple notifications
```javascript
cordova.plugins.notification.local.clear([1, 2], function() {
    alert("done");
});
```

#### All notifications
```javascript
cordova.plugins.notification.local.clearAll(function() {
    alert("done");
}, this);
```

## Events
There are two event types to get informed when a notification has been cleared. The `clear` event will be fired for each notification if you call _clear()_. The `clearall` event behaves analog to the _clearAll()_ interface.

#### _clear_ Event
```javascript
cordova.plugins.notification.local.on("clear", function(notification) {
    alert("cleared: " + notification.id);
});
```

#### _clearall_ Event
```javascript
cordova.plugins.notification.local.on("clearall", function() {
    alert("cleared all");
}, this);
```

## Further Informations
Use `getTriggeredIds()` to find out which notifications have been triggered and are available from clearing out from the notification center.

The following example is equivalent to _clearAll()_:
```javascript
cordova.plugins.notification.local.getTriggeredIds(function(ids) {
    notification.local.clear(ids);
}, cordova.plugins);
```
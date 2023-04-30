The subflow is designed so that you can pre-define values that you want to send out as a notification. However, let's say that you want some of those values to be dynamic.

For instance, you may want to send an alert when the temperature/humidity in a room reaches a certain point. Getting a static alert may be fine, but you may also want to know what the temperature/humidity value IS. Other examples are a vacuum cleaner waste capacity level, or a low battery warning. 

Overriding values also help reduce the number of notification nodes you have to build and maintain. Motion detection on your cameras could trigger an alert, but instead of configuring a separate notification for each camera that would display its camera.entity - just pass that entity value in dynamically.

To override values in an iOS Actionable Notification node, drop a function node before it and copy in the following code:

```
// set msg overrides
msg.notificationOverride = {};
msg.notificationOverride.title = "dynamic title!";
msg.notificationOverride.subtitle = "dynamic subtitle";
msg.notificationOverride.message = "Battery is at " + msg.payload.attributes.battery + "%!! Replace it soon!";
msg.notificationOverride.url = "/hacs";
msg.notificationOverride.services = "my_phone, partners_phone, kids_phone"; //could override this depending on who is "home".
msg.notificationOverride.cameraEntity = "camera.my_back_yard";
msg.notificationOverride.interruptionLevel = "time-sensitive";
msg.notificationOverride.tag = "xyzTag" // could be that you want to send the same message, but have it appear multiple times on the device rather than overwritten.
msg.notificationOverride.action1title = "New action Title for action 1!";

return msg;
```
Feed this IN to an iOS Actionable Notification node, and it will override whatever corresponding values you have hard-coded in that iOS Actionable Notification node.

For example:

![image](https://user-images.githubusercontent.com/1392597/160261475-7da6167d-6292-4922-8c68-4c281a1298eb.png)

For our Z-wave lock, we can identify which code # is used to unlock the door. Each # corresponds to a different person (user). Depending on which code # is used, I use a change node to set the msg.payload with the person's name.

![image](https://user-images.githubusercontent.com/1392597/160261512-1eb44a31-8ced-40c1-a917-e0172de38d05.png)

Then in the "Set Message" function, I have the following code:

```
// set msg overrides
msg.notificationOverride = {};
msg.notificationOverride.message = msg.payload + ' just unlocked the front door.';
return msg;
```

Which is then passed along to the iOS Actionable Notification node, which in this screenshot is titled "Door Unlocked". This is a dead-simple notification, all that is populated is the "Title".
![image](https://user-images.githubusercontent.com/1392597/160261556-cba3a036-76a8-43cf-8783-c98d4cca2ffb.png)

The message comes from the function node. I'm also using a "Who to send messages to?" subflow to set the msg.notificationOverride.services values dynamically depending on who is home, who I want to notify and at what time of day, etc.

For the action1Title override functionality, this override will ONLY occur if that action is fully defined in the config. i.e., it must have a default title in the node's config for it to even consider overriding the title with the value from
```
msg.notificationOverride.action1title = "New action Title for action 1!";
```

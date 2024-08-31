The subflow is designed so that you can pre-define values that you want to send out as a notification. However, let's say that you want some of those values to be dynamic.

For instance, you may want to send an alert when the temperature/humidity in a room reaches a certain point. Getting a static alert may be fine, but you may also want to know what the temperature/humidity value IS. Other examples are a vacuum cleaner waste capacity level, or a low battery warning. 

Overriding values also help reduce the number of notification nodes you have to build and maintain. Motion detection on your cameras could trigger an alert, but instead of configuring a separate notification for each camera that would display its camera.entity - just pass that entity value in dynamically.

When using the iOS Actionable Notification node, you can dynamically override various properties by setting the `msg.notificationOverride` object. Below is a complete sample that demonstrates how to override each possible value, including the newly added properties.

#### **Sample Code for Overrides**

```javascript
// Set msg overrides
### Documentation Sample for Override Properties
msg.notificationOverride = {};

// Basic Notification Information
msg.notificationOverride.title = "Dynamic Title!";
msg.notificationOverride.subtitle = "Dynamic Subtitle";
msg.notificationOverride.message = "Battery is at " + msg.payload.attributes.battery + "%!! Replace it soon!";
msg.notificationOverride.url = "/hacs";
msg.notificationOverride.services = "my_phone, partners_phone, kids_phone"; // Define which devices to send the notification to.
msg.notificationOverride.cameraEntity = "camera.my_back_yard"; // must be a camera entity.
msg.notificationOverride.interruptionLevel = "time-sensitive"; //must be one of the following: passive, active, time-sensitive or critical
msg.notificationOverride.customSound = "custom_sound.wav"; // Custom sound for notification
msg.notificationOverride.group = "family_notifications"; // Group notifications for easy management on the device

// Tag Override (for de-duplication or grouping)
msg.notificationOverride.tag = "xyzTag"; // Use the same tag to overwrite the previous notification or a new tag to send it as a new one.

// Action Properties Overrides - ...repeat as necessary for actions 2 through 10, changing the number in the action's property.
msg.notificationOverride.action1Title = "New Action Title for Action 1!";
msg.notificationOverride.action1ActivationMode = "foreground"; // Options: "foreground", "background"
msg.notificationOverride.action1Uri = "https://www.google.com"; // URI for the action, can also be relative to HA such as /lovelace/myDashboard
msg.notificationOverride.action1TextInputButtonTitle = "Reply"; // may not work with later versions of iOS
msg.notificationOverride.action1TextInputPlaceholder = "Type your response here..."; // may not work with later versions of iOS
msg.notificationOverride.action1AuthenticationRequired = true; // Requires authentication before performing the action
msg.notificationOverride.action1Destructive = true; // Indicates a destructive action (will show option in Red)
msg.notificationOverride.action1Behavior = "default"; // Behavior of the action (e.g., "default", "textInput")
msg.notificationOverride.action1Icon = "sfsymbols:bell.slash"; // Icon associated with the action - check companion documentation for available icons.

// Map Information Overrides
msg.notificationOverride.latitudeFirst = "40.712776";
msg.notificationOverride.longitudeFirst = "-74.005974";
msg.notificationOverride.latitudeSecond = "34.052235";
msg.notificationOverride.longitudeSecond = "-118.243683";
msg.notificationOverride.showLineBetweenPoints = true; // Show a line between the two points on the map
msg.notificationOverride.showCompass = true; // Show compass on the map
msg.notificationOverride.showPointsOfInterest = false; // Show points of interest on the map
msg.notificationOverride.showScale = true; // Show scale on the map
msg.notificationOverride.showTraffic = false; // Show traffic information on the map
msg.notificationOverride.showUserLocation = true; // Show user location on the map

// Media Information Overrides
msg.notificationOverride.contentUrl = "https://example.com/image.jpg"; // URL for the content (image, video, etc.)
msg.notificationOverride.imagePath = "/local/images/picture.jpg"; // Local path for image
msg.notificationOverride.videoPath = "/local/videos/video.mp4"; // Local path for video
msg.notificationOverride.audioPath = "/local/audio/alert.mp3"; // Local path for audio
msg.notificationOverride.lazyLoading = true; // Enable lazy loading for the media content
msg.notificationOverride.hideThumbnail = true; // Hide the thumbnail for the attachment

return msg;
```

### **Explanation of Override Properties**

- **Basic Notification Information**:
  - `title`: Override the title of the notification.
  - `subtitle`: Override the subtitle of the notification.
  - `message`: Override the main message body.
  - `url`: Override the URL that opens when the notification is clicked.
  - `services`: Specify which devices should receive the notification.
  - `cameraEntity`: The camera entity to display in the notification.
  - `interruptionLevel`: Define the interruption level, e.g., "time-sensitive".
  - `customSound`: Custom sound file to play when the notification is received. You need to load in custom sounds into the app. See [Companion documentation](https://companion.home-assistant.io/docs/notifications/notification-sounds#importing-sounds-from-ios) for more information.
  - `group`: Group notifications under a specific group tag. Groups like messages in notification center.

- **Tag Override**:
  - `tag`: Use this to control whether the notification overwrites a previously sent notification with the same tag or appears as a new notification.

- **Action Properties**:
  - `action1Title`: Title for the first action button.
  - `action1ActivationMode`: Mode for the action (foreground or background).
  - `action1Uri`: URI to open when the action is triggered.
  - `action1TextInputButtonTitle`: Title for the text input button.
  - `action1TextInputPlaceholder`: Placeholder text for the text input.
  - `action1AuthenticationRequired`: Boolean to require authentication before the action.
  - `action1Destructive`: Boolean to mark the action as destructive.
  - `action1Behavior`: Behavior of the action, such as default or text input.
  - `action1Icon`: Icon for the action.

...repeat as necessary for actions 2 through 10.

- **Map Information**:
  - `latitudeFirst`, `longitudeFirst`: Coordinates for the first point on the map.
  - `latitudeSecond`, `longitudeSecond`: Coordinates for the second point on the map.
  - `showLineBetweenPoints`: Boolean to show a line between the two points.
  - `showCompass`: Boolean to show the compass.
  - `showPointsOfInterest`: Boolean to show points of interest on the map.
  - `showScale`: Boolean to show the map scale.
  - `showTraffic`: Boolean to show traffic information.
  - `showUserLocation`: Boolean to show the user's location.

- **Media Information**:
  - `contentUrl`: URL for the content to be displayed in the notification.
  - `imagePath`: Local path for an image to be displayed.
  - `videoPath`: Local path for a video to be displayed.
  - `audioPath`: Local path for audio to be played.
  - `lazyLoading`: Boolean to enable lazy loading for the media content.
  - `hideThumbnail`: Boolean to hide the thumbnail for the attachment.

### **How to Use the Overrides**
Place a function node before the iOS Actionable Notification node, and copy the above code into the function node. This will allow you to dynamically set or override notification properties based on your specific requirements at runtime.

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

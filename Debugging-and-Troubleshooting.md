As of v0.0.2, there is a new "Debug Mode?" Boolean to the flow. It's all the way at the bottom of the config for the node. 

When submitting an issue/bug, please do the following steps:

1. Switch "Debug Mode?" to "checked" / true, and then open your [debug side bar](https://nodered.org/docs/user-guide/editor/sidebar/debug) in node red.
2. Call the notification node as normal, to trigger the notification to your device.
3. It should output several Debug messages when calling the iOS node. There will be up to 4 of them, depending if you click an action / clear the message. They should all start with "iOS Notify".

Example:

<img width="703" alt="image" src="https://user-images.githubusercontent.com/1392597/235319207-62dccf5a-0028-4e07-b663-5b82ab1d30c2.png">

4. Click on the "Copy value" button to the right of the msg : Object. Hover your mouse over the message object (as in the screenshot above) and a clipboard icon should appear.
5. Copy these values and add them to your issue. Optionally scrub any personal data and/or provide a fully expanded scrubbed screenshot instead.

Once the issue is resolved, don't forget to uncheck the "Debug Mode?" option in the node's configuration.
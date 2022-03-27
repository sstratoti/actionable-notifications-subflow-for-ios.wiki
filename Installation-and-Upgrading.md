# Prerequisites

This guide assumes that you have the following set up: 
* Home Assistant 
* Node Red 
* [node-red-contrib-home-assistant-websocket](https://zachowj.github.io/node-red-contrib-home-assistant-websocket/guide/#prerequisites) palette installed and configured/connected to HA

# Installation Steps
1. Download [actionable-notifications-subflow-for-ios.json](https://github.com/sstratoti/actionable-notifications-subflow-for-ios/blob/master/actionable-notifications-subflow-for-ios.json) from this repository.
2. Log in to Node Red.
3. Click on the "hamburger" icon in the top right hand corner (three lines).
4. Select "Import".
5. Click 'select a file to import', and find the json file you downloaded in step 1.
6. At the bottom left of the window, you should see a field called 'Import to'. Select 'New Flow'.
7. Click the 'Import' button.
8. You should now see an 'iOS Actionable Notification' node in your pallete underneath the 'home assistant' section.

![image](https://user-images.githubusercontent.com/1392597/160260510-813324b6-c2d5-4592-9a33-d461719de6c0.png)

# Upgrade Steps
1. Review the release notes to ensure that you are aware of any breaking changes. You may need to adjust your nodes after the new version is imported.
2. _**It is highly recommended that you create a backup of all of your flows before you upgrade.**_ Nothing is worse than having a problem in the middle of an upgrade, and your home automation system not functioning correctly. Open Node red - click on the hamburger menu at the top right (three lines).
3. Select Export
4. Select "All Flows" at the top.
5. Click the "Download" button. Save the file to a safe place.
6. Follow steps 1 through 7 of the **Installation Steps** above.
7. After you click "Import" you will see a pop-up in the middle of your window:
![image](https://user-images.githubusercontent.com/1392597/160260561-19e0e0ca-98de-494f-95a9-4617e0bf07c9.png)

8. Click on 'View Nodes'
9. Select the check box to the **LEFT** of iOS Actionable Notification.
10. Select the check box to the **RIGHT** of iOS Actionable Notification - the one with the value 'replace'.
![image](https://user-images.githubusercontent.com/1392597/160260694-c9ba43a8-95ff-4530-ab0f-ce8e480d2a36.png)

11. Click 'Import Selected'.
12. You should see something like the following.
![image](https://user-images.githubusercontent.com/1392597/160260708-b4541477-1581-4e28-92fc-d519980c9590.png)

13. Double click the subflow in your palette to open it.
14. You will see a warning symbol on your node-red-contrib-home-assistant-websocket nodes in the subflow. Example:
![image](https://user-images.githubusercontent.com/1392597/160261933-0dc07142-5a74-45c0-b0df-50600440e0fe.png)

15. Double click each of the blue node-red-contrib-home-assistant-websocket nodes with the red triangle. When you open up the properties of these nodes, it *should* default to your node-red-contrib-home-assistant-websocket default server connection. If it does NOT do this, then click on the "server" drop down, and select the correct server config. If you see more than one server config, then this may be due to a previous import of the JSON flow that wasn't properly scrubbed. 
16. Test some notifications. If needed, make any adjustments for breaking changes.
17. If you need to restore from backup, follow steps 6 through 13, except instead of uploading the newer JSON file, choose the backup file you downloaded and import that - and replace everything. This should restore your previous node red setup, including the previous version of the subflow.
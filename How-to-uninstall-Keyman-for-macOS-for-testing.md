When removing a copy of Keyman from a Mac for testing purposes, it may be important to reset Keyman's privacy settings to ensure that the new version of the application you want to test has a clean install. For some types of functionality, leaving the old privacy settings in place may interfere with your test.

## Uninstalling Privacy Settings

To get to the Privacy Settings, Open the System Preferences application or go to the Apple Menu and Choose 'System Preferences...'
￼

![image](https://user-images.githubusercontent.com/89134789/203267269-d6f1beb8-84d4-448c-98ec-5217f9f24c00.png)

Note that with macOS Ventura (version 13), System Preferences has been renamed System Settings.

With the System Preferences window open, click on Security & Privacy.


![image](https://user-images.githubusercontent.com/89134789/203491133-7c5d247e-0194-4422-8be0-532ec46ede3b.png)


Then click on the Privacy tab. On the left is a list of services available and on the right a list of applications that may be granted access to each service. The only applications listed are those that have requested or tried to make use of the cooresponding service. 

<img width="780" alt="image" src="https://user-images.githubusercontent.com/89134789/203491654-c9e15aca-8c3c-49b3-83e7-95795cb1f1a9.png">

Select Accessibility, and you should see Keyman listed on the right with a check mark.

![image](https://user-images.githubusercontent.com/89134789/203491775-d49f3ff4-31df-47e2-90ba-d9060f62ed30.png)

Click the lock icon at the bottom of the window and enter your password to unlock the settings and make changes.

![image](https://user-images.githubusercontent.com/89134789/203492214-38899920-c355-4e74-af6a-aa85d51edd8a.png)

Then click on Keyman on the right. Do not merely uncheck Keyman, but select it so it is highlighted.

![image](https://user-images.githubusercontent.com/89134789/203492387-67c6c0c2-fd06-41e3-aeec-e1fc07a27899.png)

After selecting Keyman, click on the minus sign (-) control to remove its access to the Accessibility service.

![image](https://user-images.githubusercontent.com/89134789/203492528-e1678e1b-880e-4896-a888-c0dd9138caf7.png)

This step should be completed for as many as three services:

- Accessibility
- Input Monitoring
- Files and Folders

Keyman will usually not be listed for all three of these services. The version of Keyman and macOS and how it was used will influence which services Keyman has requested.

## Next: remove the app
After following these steps, remove the Keyman app as described in the Keyman Help page, [Uninstalling Keyman](https://help.keyman.com/products/mac/current-version/troubleshooting/uninstall-keyman).

### Adding Authenticators

Both authenticator apps require you to install the app on your mobile device. After activating Sentry and choosing/configuring the authenticator provider, the app will guide you through the setup. The setup process varies according to mobile OS and authenticator provider.

### Logging in with Google Authenticator

After successfully entering your user name and password, Google Authenticator requires a passcode. You may view the current code by running Google Authenticator on your mobile device and finding the six-digit number provided for your user name. This passcode changes every 30 seconds.

### Logging in with Duo Mobile

After successfully entering your user name and password, Duo Mobile will ask you to choose a device with which to authenticate. You may also select one of three options for authentication: push notification, phone call, or passcode. You must use Duo Mobile on your mobile device to complete authentication when using push notifications. For more information about the authentication methods available for Duo Mobile, visit the [Duo Security website](https://duo.com/docs).
 

### Resetting Authenticators
A user’s authenticator connection to the Magento site can be reset so that the user will be forced to reconnect using the method described in the "Adding authenticators" section.


#### Resetting a Google Authenticator

Use the following procedure to force users to reconnect their Google Authenticator:

* From the Magento administrator’s control panel, select System > Permissions > Users.
* Click on the user account you wish to reset.
* Select the Reset Google Authenticator check box.
* Click Save. The user will be forced to reconnect Google Authenticator upon login.


#### Resetting a Duo Mobile Authenticator

To disconnect a user's Duo Mobile authenticator from a Magento site, log in to the Duo Admin Panel and click Devices in the left sidebar. For more information, visit the Duo Security website.

### Disabling the Extension

Use the Magento administrator's control panel by selecting *System > Configuration > Sentry Two-Factor Authentication > Configuration > Provider Selection*.

Change the element in the extension's xml configuration file to false.

In the event of a misconfiguration, upload the `tfaoff.flag` file to the Magento installation root directory on the web server. When the extension detects this file, it will disable the extension, allowing normal access to the Magento administrator control panel. The user name and password will still be required.
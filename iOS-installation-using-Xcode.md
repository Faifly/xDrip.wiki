# iOS installation using Xcode

This is the recommended method for the advanced users that want to have access to more xDrip features.

Table of contents:

* [General information](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Xcode#general-information)
* [Requirements](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Xcode#requirements)
* [Prepare Xcode](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Xcode#prepare-xcode)
*

## General information

* To install any iOS application on a non-jailbroken iPhone or iPad, you would need your own development account.
* There are two types of accounts - paid and free. Free accounts last for only 7 days, while paid account lasts for 1 year, but costs $100.
* To avoid xDrip from stopping working, make sure to renew the certificate before it expires.
* Always use the same Apple developer account, otherwise you won't be able to update the application.
* Read this guide till the end, because it contains important information.

## Requirements

* Any macOS device is required to install and re-sign xDrip. If you don't own a Mac you can install a virtual environment. A virtual Mac environment can be installed under Windows and Linux effectively making this method work on all operating systems.
* xDrip needs to be re-signed before it expires. This can be done in about 1 minute by connecting your device to your PC using a USB cable and re-signing/re-installing xDrip.
* [Xcode](https://apps.apple.com/us/app/xcode/id497799835)

## Prepare Xcode

### Add Apple ID

First of all, you need to add your developer account to Xcode Account.
You need to go to Preferences -> Accounts and press plus (+) button at the bottom left corner.

<img src="files/XcodeAccountSetup1.png" width=600/>


Then select `Apple ID`.

<img src="files/XcodeAccountSetup2.png" width=600/>


After that input your developer account credentials.
In case if you don't have one yet, you can press `Create Apple ID` button and it will redirect you to the apple.com sign up web page.

<img src="files/XcodeAccountSetup3.png" width=600/>


After you've logged in you will see your account in the left column here.

<img src="files/XcodeAccountSetup4.png" width=600/>


Now you can go to the workspace.

### Xcode workspace setup
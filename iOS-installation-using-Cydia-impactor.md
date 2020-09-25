# iOS installation using Cydia impactor

This is the easiest method to install the iOS version of xDrip.

Table of contents:
* [General information](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#General-information).
* [Requirements](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#Requirements).
* [Common steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#Common-steps).
* [Windows steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#Windows-steps).
* [Linux steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#Linux-steps).
* [macOS steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#macOS-steps).
* [Cydia Impactor common steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#cydia-impactor-common-steps).

## General information

* To install any iOS application on a non-jailbroken iPhone or iPad, you would need your own development account.
* There are two types of accounts - paid and free. Certificates for free accounts last for only 7 days, while for paid account lasts for 1 year, but this accounts costs $100 per year.
* To avoid xDrip from stopping working, make sure to renew the certificate before it expires.
* Always use the same Apple developer account, otherwise you won't be able to update the application.
* Read this guide till the end, because it contains important information.

## Requirements
* Any macOS device, Windows PC or Linux machine.
* xDrip iOS `.ipa` file. You can download the latest version from [the release page](https://github.com/Faifly/xDrip/releases).
* Cydia impactor:
  * [Windows](https://cydia.saurik.com/api/latest/2).
  * [macOS](https://cydia.saurik.com/api/latest/1).
  * [Linux 64bit](https://cydia.saurik.com/api/latest/5).
  * [Linux 32bit](https://cydia.saurik.com/api/latest/4).

## Common steps

### Apple ID
Regardless of whether you will use the free approach or the paid approach, you will need an Apple ID. If you don't have it yet, please go [here](https://appleid.apple.com/account#!&page=create) and create an account.

### Free approach
You need to go [here](https://developer.apple.com/) and sign in into your Apple account.

If you are visiting this site for first time Apple asks you to submit their Developer Agreement.

<img src="files/DeveloperAccount1.png" width="600"/>


And that's all for free account. Now you can install Xcode and build xDrip app on your device.
If you want to have more features from xDrip app you can go to [paid approach](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#paid-approach) section and complete those steps.

### Paid approach
You need to complete all steps from [free approach](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#free-approach) section to go further.

If you want to experience all xDrip features you need to have paid Apple Developer account.

On [this](https://developer.apple.com/account/#/welcome) page you can find button that invite you to join Apple Developer Program.

<img src="files/DeveloperAccount2.png" width="600"/>


By pressing this button you will be redirected to [this](https://developer.apple.com/programs/) page.

You can learn here about all benefits you have if you join the program. 

To start your enrollment you need to press `Enroll` button at the top right corner.

<img src="files/DeveloperAccount3.png" width="600"/>


Then you will be redirected [here](https://developer.apple.com/programs/enroll/).

To start enrollment you need to scroll to the bottom and press `Start Your Enrollment` button.

<img src="files/DeveloperAccount4.png" width="600"/>


<img src="files/DeveloperAccount5.png" width="600"/>


Then you need to fill in few field to confirm your personal information.

<img src="files/DeveloperAccount6.png" width="600"/>


Then Apple asks you to select your entity type.

<img src="files/DeveloperAccount7.png" width="600"/>


Then you need to submit Apple Developer Program License Agreement.

<img src="files/DeveloperAccount8.png" width="600"/>


Then Apple propose you to complete your purchase.

<img src="files/DeveloperAccount9.png" width="600"/>


By clicking `Purchase` you will be redirected here.

<img src="files/DeveloperAccount10.png" width="600"/>


<img src="files/DeveloperAccount11.png" width="600"/>


On this page you need to fill in your payment information. After that you will get Apple Developer Program Membership.

And that's all for paid account. Now you can install Xcode and build xDrip app on your device.

### Next steps

After you finished setting up your development account, you can proceed to platform-specific steps below.

## Windows steps
(Windows 7 has been used for this guide. All steps should be very similar when using other Windows versions)

Go to the folder where you’ve downloaded Impactor. We’ll use the Downloads folder for this guide

You’ll find a zip file with a name beginning with “Impactor”.  Right-click on it and select Extract All.

<img src="files/ImpactorWindows01.jpg" width="400"/>


A small popup will now appear. Press the Extract button.

<img src="files/ImpactorWindows02.jpg" width="400"/>


Windows should automatically open the extracted Cydia Impactor’s folder but if not just double click the newly created folder next to the Cydia Impactor’s zip file you downloaded earlier. Once you’re inside the extracted Cydia Impactor’s folder, double click the application’s file to open it, the one with the wrench icon.

<img src="files/ImpactorWindows03.jpg" width="400"/>


In most cases, Windows will notify you that the publisher has not yet been verified. Just press the Run button.

<img src="files/ImpactorWindows04.jpg" width="400"/>


Now that Cydia Impactor is installed & running, you can proceed to [сommon steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#cydia-impactor-common-steps).

## Linux steps
(Ubuntu 18.04 has been used for this guide)

Go to the folder where you’ve downloaded Impactor. We’ll use the Downloads folder for this guide.

You’ll find a tgz file with a name beginning with “Impactor”.  Right click on it and select Extract Here.

<img src="files/ImpactorLinux1.png" width="400"/>


A new folder will be created next to the Cydia Impactor tgz file you just extracted. Open the folder.

<img src="files/ImpactorLinux2.png" width="400"/>


Inside you’ll find the Cydia Impactor’s executable file. Double click to open it.

<img src="files/ImpactorLinux3.png" width="400"/>


Now that Cydia Impactor is installed & running, you can proceed to [сommon steps](https://github.com/Faifly/xDrip/wiki/iOS-installation-using-Cydia-impactor#cydia-impactor-common-steps).

## macOS steps
After downloading all the requirements, go to your downloads folder and find `Cydia impactor` installation image:

<img src="files/impactor_installation_1.png" width="400"/>


Double click to open it. A pop-up will appear. Drag and drop `Impactor` into the `Application` folder. This will install `Cydia impactor` into your `Applications` folder.

<img src="files/impactor_installation_2.png" width="400"/>


You might see a couple of prompts, just accept them and `Cydia impactor` will open.

<img src="files/impactor_installation_3.png" width="400"/>


## Cydia Impactor common steps
Connect your device via a USB cable. In a couple of seconds it should be displayed in `Cydia impactor`:

<img src="files/impactor_installation_4.png" width="400"/>


Don't click `Start` button right away. At first, you need to drag & drop `xDrip.ipa` onto `Impactor`:

<img src="files/impactor_installation_12.gif" width="400"/>


The application will ask you your Apple ID account and password.

If you have enabled two-factor authentication for your account, you need to go to [Apple ID management page](https://appleid.apple.com/account/manage) and create an application specific password. To do that, click `Generate password...` button:

<img src="files/impactor_installation_6.png" width="400"/>


You will see a pop-up where you should input the name of your application:

<img src="files/impactor_installation_7.png" width="400"/>


Just type `Impactor` and click `Create`:

<img src="files/impactor_installation_8.png" width="400"/>


You will see another pop-up with the password:

<img src="files/impactor_installation_9.png" width="400"/>


Don't forget to copy it and save it somewhere, because you won't be able to see it again.

If you have done everything correctly, the application will be installed on your iOS device and you should now be able to use xDrip!
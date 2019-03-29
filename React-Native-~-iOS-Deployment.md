# Setting up your app
## Add Account
Open Xcode, select **Xcode\Preferences…** and choose **Accounts**.

Click **+** in the lower left, select **Apple ID**, and click **Continue**.

Enter your developer account credentials and click **Sign In**.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-22.png" width="48%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-23.png" width="48%" />
</div>
<br />

Entering your credentials this way allows Xcode to connect automatically to the Provisioning Portal on your behalf. It will also detect any connected devices and automatically register them with the Provisioning Portal if they aren’t there already.

Next you will see a screen that shows your information. At the bottom of the screen, you will see two buttons:
* **Download Manual Profiles** - downloads profiles that haven’t been added to Xcode yet.
* **Manage Certificates** - enables you to create additional certificates, similar to what you did via the Developer Portal in the previous part of this tutorial.

You can now close the preferences pane.

<br />


## Running Your App On Device
One of the things you did was open Project navigator, click on the project node of the tree, click **General**, and set **Deployment Target** at or below the iOS version on your device.

Deployment Target is a fancy way of saying “the minimum version of iOS that your code supports”. If, you set the Deployment Target to iOS 8.0 but use an API that is only available on iOS 9, your app will crash!

Make sure the **Bundle Identifier** is the same as the bundle identifier you used for the App ID you registered in the Provisioning Portal.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-24.png" width="70%" />
</div>
<br />

Next, you must point Xcode to the correct provisioning profiles. Click **Build Settings** and search for the word “signing”. In the search results list under the **Code Signing Identity** section, click the drop downs for the **Debug** and **Release** entries and choose the correct certificates. Then, under the Provisioning Profile section, choose the matching provisioning profiles from those presented by Xcode.

You should select your **Developer Certificate & Profile** for the Debug build, and your **Distribution Certificate & Profile** for the Release build:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-25.png" width="70%" />
</div>
<br />

Press **Command-B** to build the project. You may see a prompt saying “codesign wants to sign using key ‘privateKey’ in your keychain”. The Mac is letting you know Xcode wants to access your credentials. Enter your password and click **Always Allow**.

***
<br />







# iTunes Connect : Submitting your App to App Store
You can connect directly to iTunes Connect via the url: [https://itunesconnect.apple.com](https://itunesconnect.apple.com)

To submit an app, there are certain items you’ll need to get in order before you can go any further. Make sure you have the following ready:
* Your app’s name.
* The app’s description.
* Your app’s icon, sized 1024 by 1024 pixels.
* Screenshots for all supported devices (more details about sizes can be found [here](http://help.apple.com/itunes-connect/developer/#/devd274dd925)).

Once you’ve got all this assembled, click **My Apps** in **iTunes Connect**. Click **+**, then select **New App**.

It will lead to details screen. Now fill out the fields based on your app information and click **Save**.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-26.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-27.png" width="40%" />
</div>
<br />

***
<br />







# Submit An App With Xcode
Go to Xcode and choose **Generic iOS Device** in the scheme chooser:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-28.png" width="70%" />
</div>
<br />

Building an app for distribution in the App Store requires using the **Release scheme** in Xcode. To configure your app to be built using the Release scheme, go to **Product → Scheme → Edit Scheme**. Select the **Run** tab in the sidebar, then set the Build Configuration dropdown to **Release**.

Then choose **Product\Archive**:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-29.png" width="70%" />
</div>
<br />

If everything is okay with the build, Xcode will open the Organizer window with your app in the Archives tab. You don’t really need to click **Validate…** here because this will be done when you submit anyway, and Xcode should have already validated against most problems. So save yourself some time and click Upload to **App Store…**.

You will then be prompted with App Store distribution options. All checkboxes should be selected by default. Leave them like this and click **Next**:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-30.png" width="70%" />
</div>
<br />

The next screen asks you to select your distribution certificate and provisioning profiles. Select the ones you created earlier, and click **Next**. Finally, once Xcode is done doing some of its magic, you’ll be presented with a summary page of the app you’re about to submit. Click **Upload**.

Your app will start uploading to iTunes Connect. Various messages will be displayed as code is compiled, verified and code-signed. When the upload finishes, you should see the following message:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN-ios-deployment-31.png" width="70%" />
</div>
<br />

Now switch back to iTunes Connect, scroll down to the **Build** area you skipped earlier and click **Select a build before you submit your app**. Select the build Xcode just uploaded and click **Done**.

Click **Save** at the top right.

Finally, click **Submit for Review**.

All you have to do now is wait for Apple to approve your app! The review time for your apps will vary based on traffic, but in general it takes around 5-10 days for most people.


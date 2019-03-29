# Registering
### Registering as an Apple Developer
The first step on the path to the App Store is to register as an Apple developer. Becoming an Apple developer is free, but this won’t enable you to submit an app to the App Store — to do that you must pay the aforementioned US$99 fee.

If you don’t yet have an Apple developer account, go to the [Apple Developer](https://developer.apple.com/) site and create a new account.

Cool, you’re now an Apple developer! You have access to the libraries and tools, but you need to join the paid program to submit apps to the app store.

<br />

### Creating a paid developer account
Being a registered Apple developer gives you access to a lot of information, but to be able to send apps to the App Store (and to have access to certain associated portals) you need to enroll in **Apple’s Developer Program**.

Membership in the Apple Developer Program includes everything you need to develop, distribute, and manage your apps on the App Store. You’ll also gain access to beta software, advanced app capabilities, beta testing tools, and app analytics.

Once logged in Apple's [Developer Account](https://developer.apple.com/account/), click the Join the **Apple Developer Program** link on the lower center of the page. Then, click **Enroll**.

The following page describes enrolment as an **Individual** or as a **Company**.

There are two main benefits to enrolling as a **company**:
* You’ll be able to invite other people to join your developer account (great for groups of developers working together on the same app)
* The **Seller** field on the App Store will display your company name (and not your first and last name)

***

<br />







# Requesting a security certificate from Apple
* Browse to the _`Certificates, Identifiers & Profiles`_ section of the _Apple Developer Member Center_.
* Make sure the drop down in the upper left says _`iOS, tvOS, watchOS`_
* Under _`Certificates > Development`_, click the **"+"** button to create a new certificate.
* Under the _`Development`_ heading, select **iOS App Development**:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_1.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_2.png" width="49%" />
</div>
<br />

* Click **Continue**, and follow the instructions to create a _`Certificate Signing Request (CSR)`_ via _Keychain Access_:
* Launch _Keychain Access_ on a Mac and navigate to the main menu, and  select _`Certificate Assistant > Request a Certificate from a Certificate Authority...`_
* Fill in your information, and select the option to **Save to disk**
* The assistant creates a `Certificate Signing Request (CSR)` file.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_3.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_4.png" width="45%" />
</div>
<br />

* Once you have created the CSR as instructed, click **Continue**, and upload the CSR to the _Member Center_:
* Click **Generate** to create the certificate.
* Finally, **Download** the completed certificate and double-click on the file to install it. It will launch _Keychain Access_ and open the _My Certificates_ panel, showing the new certificate(s), and associated private key.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_5.png" width="32%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_6.png" width="32%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_7.png" width="32%" />
</div>
<br />

Now that you have your certificate for your development profiles, you need to create a certificate for your production or distribution profiles.
* Under the _`Production`_ heading, select **App Store and Ad Hoc** and go through the same process as before to submit the same certificate signing request you used for your development certificate:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_9.png" width="480" />
</div>

***

<br />







# Creating an App ID for your app
As with any other Provisioning Profile you create, an App ID is required to identify the App that you are distributing to the user's device. Follow the steps below to create one:
* In the [Apple Developer Center](https://developer.apple.com/account/overview.action) browse to the _Certificate, Identifiers and Profiles_ section. Under _`Identifiers > App IDs`_, click the **"+"** button to create a new certificate.
* Provide a **Name** which will identify it in the Portal.
* The App prefix should be already set as your Team ID, and cannot be changed. Select **Explicit App ID** and enter a _`Bundle ID`_ in a reverse DNS format like `com.bluebolt.corebrands.com`.
* Select any [App Services](https://docs.microsoft.com/en-gb/xamarin/ios/get-started/installation/device-provisioning/manual-provisioning#appservices) that the app requires.
* Click the **Continue** button and following the on screen instructions to create the new App ID.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_12.png" width="24%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_13.png" width="45%" />
</div>
<br />

***

<br />







# Registering Devices (only for debug build)
You must register a device (development device) using it's _`Unique Device Identifier (UDID)`_ to allow iOS to install and run the app. A provisioning profile needs a list of UDIDs so that it knows which devices the app is allowed to run on.

Follow the steps below to register a device:
* Under _`Devices > All`_, click the **"+"** button to create a new one.
* Enter a device name (which can be anything you want) and paste the _`UDID`_ of the device(s)

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_10.png" width="53%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/generating_certificate_step_11.png" width="44%" />
</div>

***

<br />







# Creating Your Provisioning Profile (selecting your UDID, Entitlements, App ID, Certificate, etc)
A provisioning profile brings together a _`Certificate`_, an _`App ID`_ and _`device identifiers`_. When you get back to **Xcode** (you’re almost there), you’ll use the provisioning profile you created to bring everything together.

Once you have the required components needed for creating a Distribution Profile, follow the steps below to create it:

* Return to the Apple Provisioning Portal and select _`Provisioning > Distribution`_:
* Click the **"+"**" button and select the type of Distribution Profile that you want to create as **App Store**:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_01.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_02.png" width="45%" />
</div>
<br />

* Click the **Continue** button and select _`App ID`_ from the dropdown list that you want to create a Distribution Profile for:
* Click the **Continue** button and select the certificate required to sign the application:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_03.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_04.png" width="45%" />
</div>
<br />

* Click the **Continue** button and select the iOS devices that the _`.iOS`_ application will be allowed to run on:
* Click the **Continue** button and enter a **Name** for the new Distribution Profile:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_05.png" width="45%" />
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ios_distribute_profile_06.png" width="45%" />
</div>
<br />

* Click the **Generate** button to create the new profile and finalize the process.

Now that you have your Distribution Profile, you need to generate the Development Profile. The steps are the same as for the Distribution Profile.

<br />



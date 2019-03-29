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
<br />

<br />




## Creating an App ID for your app
The first step on the path to the App Store is to register as an Apple developer. Becoming an Apple developer is free, but this won’t enable you to submit an app to the App Store — to do that you must pay the aforementioned US$99 fee.

<br />




## Adding UDID of your test and development iOS devices
The first step on the path to the App Store is to register as an Apple developer. Becoming an Apple developer is free, but this won’t enable you to submit an app to the App Store — to do that you must pay the aforementioned US$99 fee.

<br />




## Creating Your Provisioning Profile (selecting your UDID, Entitlements, App ID, Certificate, etc)
The first step on the path to the App Store is to register as an Apple developer. Becoming an Apple developer is free, but this won’t enable you to submit an app to the App Store — to do that you must pay the aforementioned US$99 fee.

<br />
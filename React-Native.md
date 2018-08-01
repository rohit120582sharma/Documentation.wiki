# Introduction
Building a mobile app for iOS and Android can be challenging, because of different programming languages these platforms use. And after you build two different versions of your app you will have to keep them in sync when you add new features.

If you want to build only one version of you app in one programming language which would work on both platforms. That’s when **`React Native`** comes into play.

It's a framework based on **`React`** library developed by Facebook for building Native mobile apps in **`JavaScript`**. React introduced some amazing concepts to build UI, and these concepts can be applied not only to web browser, but also to mobile. They include better state management techniques, a unidirectional data flow in applications, component-based UI construction, and much more.

React Native application does not depend on HTML or CSS and is written in JavaScript, but this JavaScript is compiled to platform-specific **`Native code`** using the **`React Native bridge`**. It happens all the time, but it's optimised in a way that the application will run smoothly in 60 fps, so its performance is much better than so-called hybrid apps. These apps are written in JavaScript, HTML, and CSS and are executed in **`WebView`** (a browser embedded inside an app).

In terms of lay-outing your application, **`layout engines`** for iOS and Android Native apps are different. React Native unites it under one way to layout your application using a modern web technique called **`flexbox`**.

React Native currently supports iOS and Android and there are plans to expand to other platforms.

### References
* [https://facebook.github.io/react-native/docs/getting-started.html](https://facebook.github.io/react-native/docs/getting-started.html)
* [https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/](https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/)

##### Mobile features
* [https://onesignal.com/what-are-push-notifications](https://onesignal.com/what-are-push-notifications)
* [https://github.com/rebeccahughes/react-native-device-info](https://github.com/rebeccahughes/react-native-device-info)

##### UI
* [https://github.com/crazycodeboy/react-native-splash-screen](https://github.com/crazycodeboy/react-native-splash-screen)
* [https://react-native-training.github.io/react-native-elements/](https://react-native-training.github.io/react-native-elements/)
* [https://github.com/react-native-community/react-native-modal](https://github.com/react-native-community/react-native-modal)

##### Navigation
* [https://wix.github.io/react-native-navigation](https://wix.github.io/react-native-navigation)

##### Trouble Shooting
* [https://www.bugsnag.com/](https://www.bugsnag.com/)
* [https://facebook.github.io/react-native/docs/troubleshooting](https://facebook.github.io/react-native/docs/troubleshooting)

***
<br />







# Architecture
<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/2b34794bb9c7e5fbfc2e243980f522b5da1d2a9b/images/react_native_architecture.png" />
</div>

### Native
It is the layer that is closest to the device itself. When an event is executed on the `Native` layer--it can be a touch, timer, or network request--basically, any event involving device Native modules. Its data is collected and is sent to the `Bridge` as a serialized message. The `Bridge` passes this message to the `JavaScript` layer.

### Bridge
The Bridge is the layer that connects `JavaScript` and `Native` modules and is basically a transport layer that transports asynchronous serialized batched response messages from `JavaScript` to `Native` modules.

### JavaScript
The `JavaScript` layer is an event loop. Once the `Bridge` passes `Serialized payload` to `JavaScript`, `Event` is processed and your application logic comes into play.

If you update the state, triggering your UI to rerender, for example, React Native will batch `Update UI` and send it to the `Bridge`. `Bridge` will pass this `Serialized batched response` to the `Native` layer, which will process all commands that it can distinguish from a serialized batched response and will `Update UI` accordingly.

***
<br />







# Threading model
It's important to know that everything is done on three main threads:
* UI (the application's main thread)
* Native modules
* JavaScript runtime

The UI thread is the main Native thread where native-level rendering occurs. It is here, where your platform of choice, iOS or Android, does measuring, layouting, and drawing.

If your application accesses any Native APIs, it's done on a separate Native modules thread. For example, if you want to access the camera, geo location, photos, and any other Native API, planning and gestures in general are also done on this thread.

The JavaScript runtime thread is the thread where all your JavaScript application code will run. It's slower than the UI thread since it's based on a JavaScript event loop.


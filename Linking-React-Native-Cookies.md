# Installation
```Console
npm install react-native-cookies --save
```

#### References
* [https://www.npmjs.com/package/react-native-cookies](https://www.npmjs.com/package/react-native-cookies)

***
<br />







# Linking
## Automatic

```Console
react-native link react-native-cookies
```

<br />


## iOS Manually
* Open your project in Xcode, right click on `Libraries` and click `Add Files to "Your Project Name"` Look under `node_modules/react-native-cookies/ios` and add `RNCookieManagerIOS.xcodeproj`

* Add `libRNCookieManagerIOS.a` to `Build Phases` -> `Link Binary With Libraries`

* Clean and rebuild your project

<br />


## Android Manually
* `android/settings.gradle`

    ```
    include ':react-native-cookies'
    project(':react-native-cookies').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-cookies/android')
    ```

* `android/app/build.gradle`

	```
	dependencies {
		...
		compile project(':react-native-cookies')
	}
	```

* `MainApplication.java`

	```
	import com.psykar.cookiemanager.CookieManagerPackage;

	@Override
	protected List<ReactPackage> getPackages() {
		return Arrays.asList(
			new MainReactPackage(),
			new CookieManagerPackage()
		);
	}
	```

***
<br />


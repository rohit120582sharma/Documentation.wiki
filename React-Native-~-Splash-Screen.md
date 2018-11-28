## References
* [App Icons and Launch Screens to React Native Apps](https://medium.com/@scottianstewart/react-native-add-app-icons-and-launch-screens-onto-ios-and-android-apps-3bfbc20b7d4c)

***

<br />







## iOS
### Create & Add App icons
1. Go ahead and download [Icon Set Creator](https://itunes.apple.com/us/app/icon-set-creator/id939343785?mt=12). Alternatively you can use [Ape Tools - Image Gorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla).
1. Drag a **1024x1024** version of your icon onto the application and hit go.
1. Find **AppIcon** in **Images.xcassets** folder in the main project folder and start dragging and dropping the icons on the appropriate placeholders (tiles).

<br />

### Create & Add Splash Screen in RNN
1. Use [Ape Tools - Image Gorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla) link to generate  splash screen

1. Open your Xcode project in `/ios/{you-project-name}.xcodeproj`.

	At your project folder, create a new Launch Image in `Images.xcassets`.

	Add your assets to this Launch Image.

	<div>
	<img width="80%" src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rnn_splash_screen_ios_1.png" />
	</div>

1. Remove the default React Native Launch Screen by removing the key-value pairs `UILaunchStoryboardName` in `Info.plist`

1. Apply the Launch Image at `Tab General > App Icons and Launch Images `

	Change `Launch Images Source` to the newly created `LaunchImage`

	<div>
	<img width="80%" src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rnn_splash_screen_ios_2.png" />
	</div>

***

<br />







## Android
### Create & Add App icons
1. Hop on over to [Android Asset Studio](http://romannurik.github.io/AndroidAssetStudio/icons-launcher.html#foreground.type=image&foreground.space.trim=1&foreground.space.pad=0.25&foreColor=rgba(96%2C%20125%2C%20139%2C%200)&backColor=rgb(255%2C%20255%2C%20255)&crop=0&backgroundShape=square&effects=none&name=ic_launcher) to make all of your Android Icons. Alternatively you can use [Ape Tools - Image Gorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla).
1. Drag the same icon file you used for the iOS icons (**1024x1024**) and edit away, and hit the download button in the upper right hand corner.
1. Open up **android->app->src->main->res**. You should see a bunch of folders in here called **mipmap-hdpi**, **mipmap-mdpi** etc. The folder you downloaded from Android Asset Studio will have those same folders. Just replace those files and you’ll be all set for Android icons.

<br />

### Create & Add Android Splash Screen in RNN
1. Use [Ape Tools - Image Gorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla) link to generate  splash screen

1. Copy and overwrite your own assets to `/android/app/src/main/res/`

1. Create a new layout file `android/app/src/main/res/drawable/launch_screen_bitmap.xml` with the below content.

	Replace `@mipmap/launch_screen` with your assets name.

	```
	<layer-list xmlns:android="http://schemas.android.com/apk/res/android" android:opacity="opaque">
		<item android:drawable="@color/splashBackground"/>
		<item>
			<bitmap
				android:src="@mipmap/launch_screen"
				android:gravity="center"/>
		</item>
	</layer-list>
	```

1. Create/modify `android/app/src/main/res/values/colors.xml` file with your splash screen background color

	```
	<?xml version="1.0" encoding="utf-8"?>
	<resources>
		<item name="splashBackground" type="color">#FFFFFF</item>
	</resources>
	```

1. Create/modify `android/app/src/main/res/values/styles.xml` file

	```
	<resources>
		<!-- Base application theme. -->
		<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">
			<!-- Customize your theme here. -->
			<item name="android:windowBackground">@color/splashBackground</item>
		</style>
	</resources>
	```

1. Modify the `android/app/src/main/java/com/example/MainActivity.java` by overriding the createSplashLayout method provided by RNN

	```
	package com.example;
	import android.graphics.drawable.Drawable;
	import android.support.v4.content.ContextCompat;
	import android.widget.LinearLayout;
	import com.reactnativenavigation.controllers.SplashActivity;
	
	public class MainActivity extends SplashActivity {
		@Override
		public LinearLayout createSplashLayout() {
			LinearLayout splash = new LinearLayout(this);
			Drawable launch_screen_bitmap = ContextCompat.getDrawable(getApplicationContext(),R.drawable.launch_screen_bitmap);
			splash.setBackground(launch_screen_bitmap);

			return splash;
		}
	}
	```

***

<br />



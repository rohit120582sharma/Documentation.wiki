# Implement Splash Screen for Android in RNN
1. Use [https://apetools.webprofusion.com/app/#/tools/imagegorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla) link to generate launcher icons and splash screen for different platforms

1. Copy and overwrite your own assets to `/android/app/src/main/res/`

1. Create a new layout file `android/app/src/main/res/drawable/launch_screen_bitmap.xml` with the below content.

	Replace `@drawable/launch_screen` with your assets name.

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

<br />

***

<br />







# Implement Splash Screen for iOS in RNN
1. Use [https://apetools.webprofusion.com/app/#/tools/imagegorilla](https://apetools.webprofusion.com/app/#/tools/imagegorilla) link to generate launcher icons and splash screen for different platforms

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



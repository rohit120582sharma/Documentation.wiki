# Manually
#### Open your project in Xcode and make a fonts folder

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_linking_custom_fonts_1.png" />
</div>
<br />

You will drag and drop your font files into this newly created folder. When dropping the files into the folder you’ll be prompted with this pop-up window. Make sure you select your project name as the added target.


#### Confirm that each font has the correct Target Membership
<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_linking_custom_fonts_2.png" />
</div>
<br />


#### Check that your fonts are included in your bundled resources within the Build Phases section

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_linking_custom_fonts_3.png" />
</div>
<br />


#### Add your fonts to the Info.plist

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_linking_custom_fonts_4.png" />
</div>
<br />

Within your project folder navigate to the Info.plist file where you will want to add your fonts. Hover on the last line in the list and click on the plus sign to add a new line. Select the option “Fonts provided by application.” Now you will add all your fonts and make sure the string is EXACTLY THE SAME as the font file (.otf, .ttf) name.


#### Use your new custom font/fonts!
```JavaScript
title: {
	fontFamily: 'MarkPro-Bold',
}
```

***
<br />







# Automatically
Now we’ll do the same thing of linking the fonts for both iOS and Android at the same time with `react-native link`.

In your package.json specify where the custom fonts are located

```JSON
"rnpm": {
	"assets": [
		"./src/assets/fonts/"
	]
}
```

Next run the below command.

```Console
react-native link
```

You will see that both the iOS and Android projects were linked. Also you will see a warning that a Resources folder was built. This `Resources` folder replaces the `fonts` folder that we had to make manually above.

Also you will see that the font references were created in your `Info.plist` file and in your editor you will see your fonts were copied over into your `android/app/src/main/assets/fonts` file path.
# Installation
```Console
npm install react-native-vector-icons --save
```

### References
* [https://github.com/oblador/react-native-vector-icons](https://github.com/oblador/react-native-vector-icons)

***
<br />







# iOS
If you want to use any of the bundled icons, you need to add the icon fonts to your Xcode project. Just follow these steps:
* Browse to `node_modules/react-native-vector-icons` and drag the folder `Fonts` (or just the ones you want) to your project in Xcode. Make sure your app is checked under "Add to targets" and that "Create groups" is checked if you add the whole folder.
* Edit `Info.plist` and add a property called Fonts provided by application
<br />
<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_info_plist.png" />
</div>

***
<br />







# Icon Component
You can either use one of the bundled icons above or roll your own custom font.

```JavaScript
import Icon from 'react-native-vector-icons/FontAwesome';
const myIcon = (<Icon name="rocket" size={30} color="#900" />)
```
***
<br />







# Icon.Button Component
A convenience component for creating buttons with an icon on the left side.
```JavaScript
import Icon from 'react-native-vector-icons/FontAwesome';
const myButton = (
	<Icon.Button name="facebook" backgroundColor="#3b5998" onPress={this.loginWithFacebook}>
		Login with Facebook
	</Icon.Button>
);
```
***
<br />







# Usage as PNG image/source object
Convenient way to plug this in into other components that rely on bitmap images rather than scalable vector icons. Takes the arguments name, size and color as described above.
```JavaScript
Icon.getImageSource('user', 20, 'red').then((source) => this.setState({ userIcon: source }));
```


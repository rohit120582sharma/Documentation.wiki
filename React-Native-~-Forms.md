Forms in React Native are just a collection of inputs. Let's looks at some of the inputs we have available.

<br />





## TextInput
The [TextInput](https://reactnative.dev/docs/textinput) is probably the most common and frequently in React Native. It is actually incredibly powerful and has a many important features.

Here we have 4 examples of what you can do with TextInput:

### Basic text input
The first input is a basic TextInput with no embellishments. We use 4 props:
* **style** - adding some style for the input to be better visible on the screen. The Text Input has no default styles
* **value** - the current value
* **onChangeText** - gets called with the new value whenever the user changes the content of the input
* **placeholder** - some placeholder text to be displayed when the input is empty


### Number input
Here we use an additional prop called [keyboardType](https://reactnative.dev/docs/textinput#keyboardtype). You can use this prop to define what type of input this is.


### Password input
For password inputs we don't want to show what the user has types. For this we can use the [secureTextEntry](https://reactnative.dev/docs/textinput#securetextentry) prop and set it to true (default is false). This ensures the input displays *** instead of the actual content.


### Multiline input
For a multiline input, we use **multiline={true}**. This will allow the input to grow infinitely. If we'd like to cap the height of the input on the page, we can also set it to a specific number of lines, e.g. 4 with **numberOfLines={4}**.

<br />





## Picker
The [Picker](https://reactnative.dev/docs/picker) component is an interesting one, because it's looks very different across platforms.

<br />





## Switch
A [Switch](https://reactnative.dev/docs/switch) is essentially a toggle button. Some styling nuances aside, it looks quite similar across platforms.

<br />





## Other components
There are loads of community components you can install separately and use. A lot of them are under the [react native community](https://github.com/react-native-community) GitHub org,

<br />


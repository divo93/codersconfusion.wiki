Installations

`react-native init <APP_NAME>`

`react-native start`

`react-native run-android`

# Navigations 

## Stack Navigation

> Navigate between screens

### Installations

`npx react-native-cli react-navigation react-native-gesture-handler react-native-reanimated --save`

# Icons

## Android

### Installations
`npm install --save react-native-vector-icons`

`react-native link react-native-vector-icons`

### Usage
`import Icon from 'react-native-vector-icons/FontAwesome';`

`<Icon name="rocket" size={30} color="#900" />;`

# Fonts

> Download the desired fonts and add project\assets\fonts

> react-native link

> react-native run-android

> Apply the following component in place of text

`export default props => 

  <Text {...props} style={[{fontFamily: 'Roboto'}, props.style]}>{props.children}

</Text>`

### Installations
`npm install --save react-native-vector-icons`

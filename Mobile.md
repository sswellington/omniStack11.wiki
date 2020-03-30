# Mobile 
## React Native

### Emulador 
* Direto no celular: instalar o app `expo` no android
* Emulador online: snack.expo.io 

### Expo
~~~bash 
sudo npm install -g expo-cli
~~~

~~~bash
expo init mobile
# template: blank 
cd mobile
npm start
npm start --reset-cache
~~~

~~~bash
expo install expo-constants
~~~

~~~bash
expo install expo-mail-composer
~~~

#### Correção de erros :hammer:
##### internal/fs/watchers.js:177
~~~bash
internal/fs/watchers.js:177
    throw error;
~~~

[Solução](https://stackoverflow.com/questions/22475849/node-js-what-is-enospc-error-and-how-to-solve)
~~~bash
sudo echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
~~~

### [React Navigation](https://reactnavigation.org/docs/getting-started)
~~~bash
npm install @react-navigation/native

expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view

npm install @react-navigation/stack
~~~

### Cliente  HTTP
~~~bash 
cd mobile
npm install axios
~~~

### Intl
~~~bash
npm install intl
~~~
#### Open Atom
`atom .`

#### Auto generate Files

See [https://ionicframework.com/docs/cli/generate/](https://ionicframework.com/docs/cli/generate/)

`e.g. ionic generate pages quests`

#### Debug on computer

`ionic lab`

#### Debug app on phone

`ionic cordova run android --device`

#### Debug app on phone with live reload

`ionic cordova run android --device --livereload`

#### Create APK

See [http://ionicframework.com/docs/v1/guide/publishing.html](http://ionicframework.com/docs/v1/guide/publishing.html)

Another link [https://ionicframework.com/docs/intro/deploying/](https://ionicframework.com/docs/intro/deploying/)

At the project folder

`ionic cordova build --release android`

At the platforms/android/build/outputs/apk folder

`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore android-release-unsigned.apk alias_name`

`zipalign -v 4 android-release-unsigned.apk HelloWorld2.apk  `
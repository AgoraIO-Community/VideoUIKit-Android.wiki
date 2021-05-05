Create an Android application with Android Studio, then open your root `build.gradle` and add jitpack to the end of repositories:

```css
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
```

Then add the Agora UIKit for Android dependency:

```css
dependencies {
  implementation 'com.github.AgoraIO-Community:Android-UIKit:v2.0.0'
}
```

Sync your gradle files, then the module should be installed and ready to use.

After adding the UIKit to your project, add all the relevant permissions to your `AndroidManifest.xml` file.

```xml
<manifest>
    ...
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <!-- The Agora SDK requires Bluetooth permissions in case users are using Bluetooth devices.-->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    ...
</manifest>
```
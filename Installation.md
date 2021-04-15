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
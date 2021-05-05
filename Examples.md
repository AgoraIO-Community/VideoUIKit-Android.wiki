## Adding Video Streaming to your App

In this module, the main class type is AgoraVideoViewer. To create a basic instance of this class you only need your Agora App ID ready.

```kotlin
val agView = AgoraVideoViewer(
  this, AgoraConnectionData("app-id-here")
)
```

From here, place the view in your Activity. In this example it is going to fill the entire screen:

```kotlin
this.addContentView(
  agView,
  FrameLayout.LayoutParams(
    FrameLayout.LayoutParams.MATCH_PARENT,
    FrameLayout.LayoutParams.MATCH_PARENT
  )
)
```

Then finally, join a channel, and let AgoraVideoViewer figure everything else out:

```kotlin
agView.join("test")
```

# Setting Custom Properties

This is an example of a few properties being assigned, and then applied to Agora UIKit:

```kotlin
var agSettings = AgoraSettings()
// Change the colour of the mic flag to red
agoraSettings.colors.micFlag = Color.RED
// Change the default builtin buttons to mic, then camera toggles
agSettings.enabledButtons = mutableSetOf(
  AgoraSettings.BuiltinButton.MIC, AgoraSettings.BuiltinButton.CAMERA
)
// Set the token server URL, for automatic fetching of tokens
agSettings.tokenURL = "https://example.com/agoraToken"

val agoraView = AgoraVideoViewer(
  this,
  AgoraConnectionData("app-id-here"), 
  agSettings
)
```

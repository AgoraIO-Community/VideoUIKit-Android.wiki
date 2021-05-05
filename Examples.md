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
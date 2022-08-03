# Adding Video Streaming to your App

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

# Using Android UIKit with Java

To use the Android UIKit with Java make sure that you're using the latest version of the Agora Android UIKit. 

```java
    private AgoraVideoViewer agView = null;
    private AgoraSettings agSettings = new AgoraSettings();

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        agSettings.setTokenURL("https://my-token-server.com");

        try {
            agView = new AgoraVideoViewer(this,
                    new AgoraConnectionData("my-app-id"),
                    AgoraVideoViewer.Style.FLOATING,
                    agSettings);
        } catch (Exception e) {
            e.printStackTrace();
        }

        FrameLayout.LayoutParams set;
        set = new FrameLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.MATCH_PARENT);

        this.addContentView(agView, set);

        if ( requestPermission(AgoraVideoViewer.Companion, this) ) {
            agView.join("test", true, Constants.CLIENT_ROLE_BROADCASTER);
        } else {
            Button button = new Button(this);
            button.setText("Allow Camera and Microphone, then click here");
            button.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    // When the button is clicked, check permissions again and join channel
                    // if permissions are granted.
                    if ( requestPermission(AgoraVideoViewer.Companion, view.getContext() ) ) {
                        button.setVisibility(View.INVISIBLE);
                        agView.join("test", true, Constants.CLIENT_ROLE_BROADCASTER);
                    }
                }
            });

            this.addContentView(
                    button,
                    new FrameLayout.LayoutParams(FrameLayout.LayoutParams.MATCH_PARENT, 300)
            );
        }
    }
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

# Choosing the Button Set

By default, all the buttons are added (enable/disable camera, switch camera, mute/unmute microphone). The set of buttons is created using the parameter `enabledButtons`. enabledButtons is an OptionSet, a type that is explained by NSHipster here.

If you want to show only the button to enable and disable the camera, you could set enabledButtons like this:

```kotlin
val agoraSettings = AgoraSettings()
agoraSettings.enabledButtons = mutableSetOf(AgoraSettings.BuiltinButton.CAMERA)
```

Or if you want to show the camera, microphone, and switch camera button

```kotlin
val agoraSettings = AgoraSettings()
agoraSettings.enabledButtons = mutableSetOf(
  AgoraSettings.BuiltinButton.CAMERA,
  AgoraSettings.BuiltinButton.MIC,
  AgoraSettings.BuiltinButton.FLIP
)
```

Then apply these settings using the AgoraVideoViewer initialiser:

```kotlin
agView = AgoraVideoViewer(
  this, AgoraConnectionData("app-id"),
  agoraSettings=this.settingsWithEnabledButtons()
)
  
val set = FrameLayout.LayoutParams(FrameLayout.LayoutParams.MATCH_PARENT, FrameLayout.LayoutParams.MATCH_PARENT)
this.addContentView(agView, set)

agView!!.join("test")
```

# Adding More Buttons with AgoraVideoViewerDelegate

You may want to add your own buttons to the [enabledButtons](https://agoraio-community.github.io/Android-UIKit/agorauikit_android/io.agora.agorauikit_android/-agora-settings/index.html#1954282610%2FProperties%2F1925666028). You can use the delegate method extraButtons for that. To use extraButtons, you must set a delegate to the AgoraVideoViewer. Thereis a parameter for this in the AgoraVideoViewer initialiser.

An example implementation of extraButtons might look like this:

```kotlin
val agoraSettings = AgoraSettings()

val extraButton = AgoraButton(this)
extraButton.setImageResource(android.R.drawable.star_off)

agoraSettings.extraButtons = mutableListOf(extraButton)
```


<p align="center">
  <img src="https://raw.githubusercontent.com/Meherdeep/Agora-Android-UiKit-Toolkit/main/button-layout.png?token=AHKSCQOTPGBEXBFTHYTMEWTATPB7U" alt="Agora Android UIKit Button Layout"/>
</p>

This code adds a button with an image of Star `android.R.drawable.star_off`. It is added to the end of the button collection, adopting the same style as the other buttons in the collection.

You can add a bit of functionality to the button in the exact same way you would any other button, by using clickAction:

```kotlin
val agoraSettings = AgoraSettings()

val extraButton = AgoraButton(this)
extraButton.clickAction = {
  it.isSelected = !it.isSelected
  extraButton.setImageResource(if (it.isSelected) android.R.drawable.star_on else android.R.drawable.star_off)
  it.background.setTint(if (it.isSelected) Color.GREEN else Color.GRAY)
}
extraButton.setImageResource(android.R.drawable.star_off)

agoraSettings.extraButtons = mutableListOf(extraButton)

return agoraSettings
```

<p align="center">
  <img src="https://raw.githubusercontent.com/Meherdeep/Agora-Android-UiKit-Toolkit/main/extra-button.gif?token=AHKSCQJBQ3ZLDH2O5MQLD7TATPB4G" alt="Click Action on a Button"/>
</p>


Since the buttons are being added to a set of existing buttons,I advise not to try to customise these buttons too much, to avoid the risk of the design falling apart. If you wish to add completely custom buttons, the best way is to add them on top of the AgoraVideoViewer object and set the enabledButtons setting to an empty set.

# Selecting a Default Layout

You may want to style your video view in a form of Grid or Floating. You can use the Style method for that. To use a Grid layout, you must set a style to the AgoraVideoViewer class. 

```kotlin
agView = AgoraVideoViewer(
  this, AgoraConnectionData("my-app-id")
)
agView!!.style = AgoraVideoViewer.Style.GRID
```

You can similarly create a Floating view like this: 

```kotlin
agView = AgoraVideoViewer(
  this, AgoraConnectionData("my-app-id")
)
agView!!.style = AgoraVideoViewer.Style.FLOATING
```

# AgoraSingleVideoView

As well as displaying all the video views together, you may want to place and organise them independently, this is possible with AgoraSingleVideoView.

This is the same way that AgoraVideoViewer displays the boxes, but if you were to create the views yourself for a remote user, you can do so like this:

```kotlin
override fun onJoinChannelSuccess(channel: String?, uid: Int, elapsed: Int) {
  super.onJoinChannelSuccess(channel, uid, elapsed)
  val vidView = AgoraSingleVideoView(this.context, 0, Color.BLUE)
  // agoraEngine is a reference to your active RtcEngine
  agoraEngine.setupLocalVideo(vidView.canvas)
  // position the vidView in your scene...
}
```

The documentation for AgoraSingleVideoView can be found [here](https://agoraio-community.github.io/Android-UIKit/agorauikit_android/io.agora.agorauikit_android/-agora-single-video-view/index.html)

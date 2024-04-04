Receiving and sending commands is very important when integrating an application with the Living Tomorrow API. It allows the host to remotely monitor and control your application during a demonstration. It also allows our server to synchronize the state of the application on multiple devices.

## Creating a TimelineManager
For every 'SceneConfig' we must create a script that derives from a class called 'TimelineManagerBase'. In the case of this tutorial, we only have one scene (SampleScene), so only one 'SceneConfig'. Create a subfolder in 'Assets/LivingTomorrow/Scripts/' called 'Timeline'. In this folder we will create a script file called 'TimelineManagerSampleScene'.

> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    protected override void Start()
    {
        base.Start();
    }
}
```

Currently, this script doesn't contain much code, but we will be expanding it later.

Now create an empty 'GameObject' called 'TimelineManagerSampleScene' in your scene and attach the 'TimelineManagerSampleScene' script to it as a component. You may notice an error message appearing in the inspector. This is because the TimelineManager requires a 'SceneConfig' asset. To resolve this, attach the 'SampleScene' asset to the 'Scene Config' field.

![Screenshot 2024-04-04 101856](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/556b043e-c5fa-4985-a155-3bc742dc7e98)



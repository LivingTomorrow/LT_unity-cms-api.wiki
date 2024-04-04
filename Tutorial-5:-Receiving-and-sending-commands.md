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

This TimelineManager is now ready to use. Please note that there should be only one script deriving from 'TimelineManagerBase' running in a scene at the same time. If you have multiple scenes with a 'SceneConfig' asset, you must repeat this process for each scene.

## Sending a status update

To send a status update to the API, you can use the 'SendSequenceStatus' method of the 'TimelineManagerBase' class. This method has multiple overloads, but we will be using the overload with a single string argument for now. This argument is called 'sequenceName'. This refers to the 'Sequence Name' of a 'SequenceConfig' asset. We want tell the API that the 'SampleScene' has arrived at its first sequence. The first 'SequenceConfig' for SampleScene is 'Loading'.

![Screenshot 2024-04-04 105011](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/81d3ad7c-7df8-4ee3-84ab-9b0f3486e249)

In this case the 'Sequence Name' is simply called 'Loading'. So if we want to tell the API that the application is in the 'Loading' state we simply do this:
```C#
SendSequenceStatus("Loading");
```

You can also use another overload that takes a single int argument. This refers to the index of the 'SequenceConfig' inside of its 'SceneConfig'.

![Screenshot 2024-04-04 105956](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/2c402910-307a-4039-8588-2303ca2ba999)

'Loading' has an index of '0'. This means we can do this:
```C#
SendSequenceStatus(0);
```
## Loading procedure
Because the 'LT_CMS' will be sending status updates during the loading procedure, we must wait for the loading procedure to be done before we can send our first status update. We will modify the 'TimelineManagerSampleScene' script:

> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    protected override void Start()
    {
        base.Start();
        LivingTomorrowGameManager.OnLoadingDone?.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig config)
    {
        SendSequenceStatus("Loading");
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        LivingTomorrowGameManager.OnLoadingDone?.RemoveListener(HandleLoadingDone);
    }
}

```
In this script we wait for the loading procedure to be finished so we can send the first status update: 'Loading'. We will add an IEnumerator method 'LoadSceneObjects' to simulate loading something into the scene. In this method we will run a 'WaitForSeconds' to simulate something being loaded. After this we send the next status update: 'WaitForStart'.

> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;
using System.Collections;
using UnityEngine;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    protected override void Start()
    {
        base.Start();
        LivingTomorrowGameManager.OnLoadingDone?.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig config)
    {
        SendSequenceStatus("Loading");
        StartCoroutine(LoadSceneObjects());
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        LivingTomorrowGameManager.OnLoadingDone?.RemoveListener(HandleLoadingDone);
    }

    private IEnumerator LoadSceneObjects()
    {
        yield return new WaitForSeconds(3);
        SendSequenceStatus("WaitForStart");
    }
}
```

## Handling a 'Play' command
If we send a status update with sequence with a status of 'Idle' or 'ForceIdle' we tell the API that we are expecting a 'Play' command. In our current TimelineManager script we set the sequence to 'WaitForStart' at one point. Let's have a look at the 'SequenceConfig' asset for 'WaitForStart':

![Screenshot 2024-04-04 112627](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/db174d54-424e-45be-ad65-c2feb1d719c5)

Make sure that the 'Status' field is set to 'Force Idle'. We choose 'Force Idle' because we want a manual play command at the start of our application, not an automatic one.
It is important to have at least one 'Force Idle' status in your application so there can be a predefined starting point. 

To handle a 'Play' command, we override the 'PlayCommand' method in our 'TimelineManagerSampleScene' script:
> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;
using System.Collections;
using UnityEngine;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    protected override void Start()
    {
        base.Start();
        LivingTomorrowGameManager.OnLoadingDone?.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig config)
    {
        SendSequenceStatus("Loading");
        StartCoroutine(LoadSceneObjects());
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        LivingTomorrowGameManager.OnLoadingDone?.RemoveListener(HandleLoadingDone);
    }

    private IEnumerator LoadSceneObjects()
    {
        yield return new WaitForSeconds(3);
        SendSequenceStatus("WaitForStart");
    }

    protected override void PlayCommand()
    {
        base.PlayCommand();
        if(_sequenceStatus?.sequenceName == "WaitForStart")
        {
            SendSequenceStatus("Playing");
        }
    }
}

```
In the 'PlayCommand' method we check if the current 'sequenceName' is 'WaitForStart'. Then we send a status update to tell the API that the application has entered the 'Playing' state.

## Sending status update with progress

The 'SendSequenceStatus' has overloads that allow us to send minor state updates within a sequence. For this we can use the 'progress' and 'maxProgress' arguments.

For example: If we want to tell the API that there are 10 steps in the "Playing" sequence and the application is on step 3 we can do this:
```
SendSequenceStatus("Playing",3,10);
```

We will add a new IEnumerator method to the 'TimelineManagerSampleScene' script so we can simulte that something is playing during the 'Playing' sequence.

> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;
using System.Collections;
using UnityEngine;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    protected override void Start()
    {
        base.Start();
        LivingTomorrowGameManager.OnLoadingDone?.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig config)
    {
        SendSequenceStatus("Loading");
        StartCoroutine(LoadSceneObjects());
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        LivingTomorrowGameManager.OnLoadingDone?.RemoveListener(HandleLoadingDone);
    }

    private IEnumerator LoadSceneObjects()
    {
        yield return new WaitForSeconds(3);
        SendSequenceStatus("WaitForStart");
    }

    protected override void PlayCommand()
    {
        base.PlayCommand();
        var sequenceName = _sequenceStatus?.sequenceName;
        switch (sequenceName)
        {
            case "WaitForStart":
                SendSequenceStatus("Playing");
                StartCoroutine(PlayAnimation());
                break;
            case "WaitForEnd":
                SendSequenceStatus("Ended");
                break;
            default:
                break;
        }
    }

    private IEnumerator PlayAnimation()
    {
        int progress = 0;
        int maxProgress = 10;
        while (progress >= maxProgress)
        {
            SendSequenceStatus("Playing",progress,maxProgress);
            progress++;
            yield return new WaitForSeconds(0.25f);
        }
        SendSequenceStatus("WaitForEnd");
    }
}
```
We have also added a status update after 'Playing' has finished: 'WaitForEnd'. Because 'WaitForEnd' has a status of 'Idle' we must also add this to the 'PlayCommand' method. We have replaced the if statement with a switch statement to be able to handle multiple sequence names.


   



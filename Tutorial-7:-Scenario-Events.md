The API makes it possible to make 'something' happen in the demonstration zone where your application is being shown. This could be something like opening a window, dimming lights, starting a video on a nearby screen or even turning on a vibration motor. That's why 'Scenario Events' were introduced to our Unity projects. 'Scenario Events' allow your application to send an event to the API to trigger an action in the demonstration zone.

## Adding Scenario Events
To make use of 'Scenario Events', we must add them to the configuration of our application. Open the 'Game Config' asset found in 'Assets/LivingTomorrow/Config'. In the inspector, look for 'Scenario Events' and add two elements to the list by clicking the plus icon. Add these two 'Scenario Events':
- PlayWaitingMusic
- PlayBackgroundMusic

![Screenshot 2024-04-05 101554](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/0df6d298-bcc8-4031-a1e3-bfde7a0168fc)

We could use these events to play a some music in the background using the speakers of the demonstration zone while our application is running.

## Triggering Scenario Events

We can trigger scenario events inside any 'TimelineManagerBase' derived script. For this we can use the 'PublishScenarioEvent' method. This method takes a single string argument: the scenario event name. An example:
```C#
PublishScenarioEvent("SomeEvent");
```

Let's modify the 'TimelineManagerSampleScene' script to make use of the 'PlayWaitingMusic' and 'PlayBackgroundMusic' events we created earlier:
> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

public class TimelineManagerSampleScene : TimelineManagerBase
{
    private string language = "en";
    protected override void Start()
    {
        base.Start();
        LivingTomorrowGameManager.OnLoadingDone?.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig config)
    {
        SendSequenceStatus("Loading");
        var languageParameter = LivingTomorrowGameManager.Instance?.Language;
        if (languageParameter != null)
        {
            language = languageParameter;
            Debug.Log($"Language: {language}");
        }
        PublishScenarioEvent("PlayWaitingMusic");
        LoadSceneObjects();
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        LivingTomorrowGameManager.OnLoadingDone?.RemoveListener(HandleLoadingDone);
    }

    private void LoadSceneObjects()
    {
        var shapeName = GetStringParam("shape");
        if (shapeName != null)
        {
            GameObject shape = null;

            switch (shapeName)
            {
                case "cube":
                    shape = GameObject.CreatePrimitive(PrimitiveType.Cube);
                    break;
                case "sphere":
                    shape = GameObject.CreatePrimitive(PrimitiveType.Sphere);
                    break;
                case "cylinder":
                    shape = GameObject.CreatePrimitive(PrimitiveType.Cylinder);
                    break;
                default:
                    Debug.LogError("Invalid shape name: " + shapeName);
                    break;
            }

            if (shape != null)
            {
                shape.transform.position = Vector3.zero; // Set the position to the scene origin
            }
        }
        else
        {
            Debug.LogError("Shape parameter is not provided!");
        }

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
                PublishScenarioEvent("PlayBackgroundMusic");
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
        while (progress <= maxProgress)
        {
            SendSequenceStatus("Playing",progress,maxProgress);
            progress++;
            yield return new WaitForSeconds(0.25f);
        }
        SendSequenceStatus("WaitForEnd");
    }

    protected override void ResetGame()
    {
        base.ResetGame();
        Scene scene = SceneManager.GetActiveScene();
        SceneManager.LoadScene(scene.name);
    }

    protected override void NextCommand()
    {
        base.NextCommand();
        Debug.Log("Next Command detected");
    }

    protected override void PreviousCommand()
    {
        base.PreviousCommand();
        Debug.Log("Previous Command detected");
    }
}
```

Let's run the application. After the loading procedure has finished, you will see the following log in the console:

![Screenshot 2024-04-05 110108](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/f8556081-ab2e-4926-a4ac-757941924220)

Next, we can press the 'Play/Continue' button of the 'Web Socket Simulator'. Let's have a look at the console again:

![Screenshot 2024-04-05 110318](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/d43feecc-2f54-4b30-ad32-7e28c640e05b)

This confirms that our 'Scenario Events' work. The implementation of these events will have to be done by 'Living Tomorrow'.

## Conclusion
'Scenario Events' are quite simple to create and use. They allow your application to interact with the demonstration zones in countless ways.
This concludes the tutorial. 

We hope you found it useful ☺️. 

If you have questions or suggestions you can visit the [discussion page](https://github.com/LivingTomorrow/LT_unity-cms-api/discussions/categories).

If you want to report a problem feel free create an [issue](https://github.com/LivingTomorrow/LT_unity-cms-api/issues).
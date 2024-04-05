You may have noticed that we have ignored 'Parameters' when creating the 'Config' assets. 'Parameters' allow your application to be customized by Living Tomorrow.

## Global and scene specific parameters.
Parameters can be configured on 'Game Config' assets and on 'Scene Config' assets. 

Parameters of a 'Game Config' can be accessed using the 'LivingTomorrowGameManager' class throughout the whole application. That's why they are called 'Global Parameters'.

Parameters of a 'Scene Config' can only be accessed when attaching a 'Scene Config' asset to a 'TimelineManagerBase' derived class. These parameters are only relevant for a specific scene.

## Adding Global Parameters
Open the 'GameConfig' asset (found in 'Assets/LivingTomorrow/Config') in the inspector. Find the 'Global Int Parameters' field and expand it by clicking the arrow. Let's add an element to the list by clicking the plus icon. We will create a parameter that will allow for audio volume to be changed. Fill in all of the fields like so:

![Screenshot 2024-04-04 161009](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/99524238-6f34-413b-8c06-c9f2c397634a)

We have set the 'Id' to 'volume'. We will use this 'Id' later to retrieve the value of the parameter. We have a default value of 30 and a min 0 and a max 100 value. The 'Advanced' field can be left as is. If 'Advanced' is checked, you communicate to Living Tomorrow employees that changing the parameter value may cause unexpected results.

## Getting a Global Parameter value

To test the 'volume' parameter, we will add an 'Audio Source' to the scene. We will also create a simple script to change the 'Volume' of the 'Audio Source'.
We will call this script 'VolumeHandler'. Place it in 'Assets/LivingTomorrow/Scripts'.

> VolumeHandler.cs | C#
```C#
using LivingTomorrow.CMSApi;
using UnityEngine;

public class VolumeHandler : MonoBehaviour
{
    public AudioSource AudioSource;
    void Start()
    {
        LivingTomorrowGameManager.OnLoadingDone.AddListener(HandleLoadingDone);
    }

    private void HandleLoadingDone(XRConfig xrConfig)
    {
        var volume = LivingTomorrowGameManager.Instance?.GetIntParam("volume");
        if(volume == null || AudioSource == null)
        {
            return;
        }

        AudioSource.volume = (float)volume / 100f;
    }

    private void OnDestroy()
    {
        LivingTomorrowGameManager.OnLoadingDone.RemoveListener(HandleLoadingDone);
    }
}
```
In this script, we first wait for the loading procedure to be done, because the configuration needs to be loaded in first. We then retrieve the value of the 'volume' parameter using the 'GetIntParam' method of the 'LivingTomorrowGameManager'. Finally, we set the volume of the 'AudioSource'.

Let's attach this script to the 'AudioSource' in our scene as a script component. Set the 'Audio Source' field of the 'Volume Handler' script component to the 'Audio Source' component.

![Screenshot 2024-04-04 163426](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/09d2424c-4797-46a4-bbc0-979d9e9c5f35)

Run the application. You will see that the 'Volume' has changed to 0.3 after the loading procedure has finished.

## Adding a scene parameter

Find the 'SampleScene' asset in 'Assets/LivingTomorrow/Config/Scenes' and open it in the inspector. We will create a parameter to allow a chosen 3D shape to be loaded into the scene. To do this, we will add an element to 'String Parameters'. Fill in the fields:

![afbeelding](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/25b81e00-f02a-40b2-836b-7d7efb07b10d)

We have provided the option to choose between a cube, sphere and triangle with a default value of 'cube'.
For a 'String Parameter' it is important to understand that the 'Options' field refers to the options of a drop down menu. This dropdown menu can be used by employees at Living Tomorrow on a specialized dashboard used to edit configurations.

## Getting a scene parameter value

We can test the 'shape' scene parameter by modifying the 'TimelineManagerSampleScene' script. To retrieve the parameter, use the 'GetStringParam' method. After getting the value of the 'shape' parameter, we can use a switch statement to determine which shape needs to be created. The modified script:

> TimelineManagerSampleScene.cs | C#
```C#
using LivingTomorrow.CMSApi;
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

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

Run the application again. You will see that a cube appears in the scene. You can try changing the 'Value' of the 'shape' parameter to get another shape.

![Screenshot 2024-04-04 172309](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/486056e8-69ac-4db4-8098-9c22c5b11ba4)

## When to increase the version number

A 'Game Config' asset has a 'Version' field. This tells the API the version the configuration in the Living Tomorrow database.
If you make changes to your configuration assets (anything connected to Game Config), you must increase the version number when working with the real API. If you do not do this, the configuration will not be changed in the database. When working in 'Stand Alone Mode' you will not notice any problems, because the application doesn't download a real configuration from the database, but uses the configuration assets instead.

## Localization
The Living Tomorrow API supports localization by using a built in parameter. The language of the application can be set to the preferred language of the visitor group during a tour at Living Tomorrow. To retrieve this language, you can use 'Language' property of the 'LivingTomorrowGameManager'. This property returns a [language code](https://en.wikipedia.org/wiki/Language_code). Let's make a modification to the 'TimelineManagerSampleScene' script:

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

In this script, we fetch the language parameter after the loading procedure is complete and log it to the console.

The language parameter is a global parameter is built into every configuration. If your application already supports localization, we suggest that you use this instead of a language selection menu.

The current supported language codes are:
- en (English)
- nl (Dutch)
- de (German)
- fr (French)

> These are the supported languages at the time of writing this tutorial.

## Conclusion
Using configuration parameters is a great tool to allow customization in your application. While not every application can benefit from this, we offer this feature as an option for those who want to use it. However, we strongly recommend that you implement the 'Language' parameter if your application already supports localization.

[Next tutorial](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki/Tutorial-7:-Scenario-Events)
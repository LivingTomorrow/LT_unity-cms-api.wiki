You may have noticed that we have ignored 'Parameters' when creating the 'Config' assets. These parameters allow your application to be customized by Living Tomorrow.

## Global and scene specific parameters.
Parameters can be configured on 'Game Config' assets and on 'Scene Config' assest. 

Parameters of a 'Game Config' can be accessed using the 'LivingTomorrowGameManager' class throughout the whole application. That's why they are called 'Global'.

Parameters of a 'Scene Config' can only be accessed when attaching a 'Scene Config' asset to a 'TimelineManagerBase' derived class. These parameters are only relevant for a specific scene.

## Adding Global Parameters
Open the 'GameConfig' asset (found in 'Assets/LivingTomorrow/Config') in the inspector. Find the 'Global Int Parameters' field and expand it by clicking the arrow. Let's add an element to the list by clicking the plus icon. We will create a parameter that will allow for the audio volume to be changed. Fill in all of the fields like so:

![Screenshot 2024-04-04 161009](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/99524238-6f34-413b-8c06-c9f2c397634a)

We have set the 'Id' to 'volume'. We will use this 'Id' later to retrieve the value of this parameter. We also have a default value of 30 and a min and a max value. The 'Advanced' field can be left as is. If 'Advanced' is checked you communicate to Living Tomorrow employees that changing the parameter value may cause problems.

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
In this script we first wait for the loading procedure to be done, because the configuration needs to be loaded in first. We then retrieve the value of the parameter using the 'GetIntParam' method of the 'LivingTomorrowGameManager'. Finally, we set the volume of the 'AudioSource'.

Let's attach this script to the 'AudioSource' in our scene. Set the 'Audio Source' field of the 'Volume Handler' script component to the 'Audio Source' component.

![Screenshot 2024-04-04 163426](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/09d2424c-4797-46a4-bbc0-979d9e9c5f35)

Run the application. You will see that the 'Volume' has changed to 0.3 after the loading procedure has finished.

## Adding a scene parameter





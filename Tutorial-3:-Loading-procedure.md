Before we can start sending and receiving commands to and from the API, we need to make sure all of the data has been loaded and the socket connection has been established. 'LT_CMS' will retrieve data about the client, download a customized configuration and connect to a WebSocket server. For this tutorial we have enabled 'Stand Alone Mode' in the 'DemoSettings' asset. This means that no real connection to the API is used, but that it is simulated instead. This is useful if the project is still in an early stage of development.

## Loading procedure visualization
The 'LivingTomorrowGameManager' script of the 'LT_CMS' object will invoke events for when the loading procedure has progressed or for when it has completed. To visualize the progress, we will create a simple UI using a [canvas](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UICanvas.html).
The canvas contains a 'TextMeshPro' text with a placeholder text "Loading..." and a Panel for a background.

![Screenshot 2024-04-03 121102](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/e9b4e7c8-2297-4815-94c8-f2aa671210fe)

We will also create a new script to handle some events so that the loading progress can be shown on the canvas. Find the 'LivingTomorrow' folder in the project window and create a subfolder called 'Scripts'. Inside the 'Scripts' folder, create a C# script called 'LoadingUIHandler'. Please have a look at the script below.

> LoadingUIHandler.cs | C#
```C#
using LivingTomorrow.CMSApi;
using TMPro;
using UnityEngine;

public class LoadingUIHandler : MonoBehaviour
{
    public TextMeshProUGUI loadingText;

    void Start()
    {
        LivingTomorrowGameManager.OnLoadProgressUpdateEvent.AddListener(OnGameManagerLoadProgressUpdate);
    }

    private void OnGameManagerLoadProgressUpdate(string msg, int progress, int maxProgress)
    {
        loadingText.SetText($"{msg} {progress}/{maxProgress})");
    }

    private void OnDestroy()
    {
        LivingTomorrowGameManager.OnLoadProgressUpdateEvent.RemoveListener(OnGameManagerLoadProgressUpdate);
    }
}
```
In this tutorial we make use of 'Canvas' and 'TextMeshPro'. It's fine if your project uses a different solution for UI, but you will have to modify the below script to suit the needs of your project. 
In this script we subscribe to the 'OnGameManagerLoadProgressUpdate' event and handle it using the 'HandleGameManagerLoadProgressUpdate' method. In this method we set the text to an interpolated string using the arguments received from the event.

Find the Canvas in the hierarchy window and open it in the inspector. Add a new component to it for the newly created 'LoadingUIHandler' script. Set the 'Loading Text' field to the text the canvas.

![Screenshot 2024-04-03 124747](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/efc377d4-94eb-4383-81be-e1aa3d5b5859)

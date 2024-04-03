After you have installed the Living Tomorrow CMS API package into your Unity project using the Unity Package Manager, you can start setting up your project to work with the Living Tomorrow API. If you have not installed this package yet, please follow the [installation guide](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki#installation). In this tutorial we will use a new Unity project created using the '3D Core' template. We use the 2021.3.14f1 editor. However, if you're working with an existing project or a different Unity editor version, you should still be able to follow along without any issues.

## 'LivingTomorrow' Folder
To start the setup, we recommend that you create a dedicated 'LivingTomorrow' folder inside the 'Assets' folder where you can place Living Tomorrow related assets. This tutorial assumes that you have made the 'LivingTomorrow' folder because you wish to follow along, but this is not required.

## Creating 'Demo Settings' asset
Inside the 'LivingTomorrow' folder we will create a 'Demo Settings' asset. While in the 'LivingTomorrow' folder, right click in in the project window. Notice the context menu called 'LivingTomorrow' under 'Create'.

![Screenshot 2024-04-02 162032](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/647cc32a-b6bd-433f-be75-1ea549509352)

Click 'Create > LivingTomorrow > Demo Settings'. Choose a name for the asset, or leave the default name. For this tutorial we will use the default name: 'DemoSettings'. Now open the asset in the inspector.

You will notice that there are some error messages in the inspector window. This is because some required fields are not set. These fields are required to if you wish to test your application using the a real API.  If Living Tomorrow has provided you with the required API URLs and a demo id, you can fill these in now. For this tutorial we will not be using a real API, so we will be leaving these fields blank. We will also check 'Stand Alone Mode' so we can test without having to use the real API. Set 'Current Auth Type' to 'Client'.

![Screenshot 2024-04-02 163428](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/953b7307-f239-4ce1-9160-9d548b69bb51)

## Creating a 'GameConfig' asset
The 'GameConfig' asset contains data for the application that can be customized and read by Living Tomorrow. To proceed, create a subfolder inside 'LivingTomorrow' called 'Config'. Here we will put all of the configuration assets. Right click while in the 'Config' folder and click 'Create > LivingTomorrow > GameConfig'. Type a name for the asset, or leave the default name. For this tutorial we will use the default name: 'GameConfig'. Now open the asset in the inspector.
![Screenshot 2024-04-02 165502](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/99e40450-4cc1-4ee3-afac-bdf30b7d5f76)


## Creating 'SceneConfig' assets
Notice the error message: 'Scene Config missing...'. This is because we still need to add 'SceneConfig' assets. 'SceneConfig' assets represent a major view change for the user. In most cases this is the same as the 'scenes' used in the Unity project. For this tutorial we will be creating one 'SceneConfig' to keep it simple. Create a 'Scenes' subfolder inside 'Config'. Now right click and click 'Create > LivingTomorrow > SceneConfig'. Choose a name for the asset. For this tutorial we will use the name 'SampleScene'. Open the asset in the inspector.

![Screenshot 2024-04-02 170631](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/8427be17-13e3-4f71-9725-711db9f486f9)

Choose a name and a display name. The name will be used as an identifier to retrieve data for the scene. The display name will be seen by hosts at Living Tomorrow while the visitor sees the scene.

You may notice an error message: 'Sequences missing...'. We will ignore this message for now. Find the 'GameConfig' asset we created earlier and open it in the inspector. Add an entry to the 'Scene Configs' field by clicking the plus icon. Now assign a 'SceneConfig' asset. For the tutorial, we will be assigning the 'SampleScene' asset. If you have created multiple 'SceneConfig' assets, you can add more entries and assign them. Please note that the order of the elements matters. This means that the order of the 'SceneConfig' assets should be the same as the order in which the corresponding scenes appear in your application.

![Screenshot 2024-04-02 171643](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/7864d0f3-f9df-4a0f-9139-363c3ddaabfb)
You will notice that the error message has gone.

## Creating 'SequenceConfig' assets
A 'SequenceConfig' represents a major state change inside a scene. For this tutorial we will have 5 states belonging to 'SampleScene':
- Loading
- WaitForStart
- Playing
- WaitForEnd
- Ended
To keep things organized we will create a folder for each 'SceneConfig' asset we have created and move the corresponding 'SceneConfig' asset inside them. For this tutorial, we only have a 'SampleScene' folder. Inside this folder create a subfolder called 'Sequences'. Inside 'Sequences' right click and select 'Create > LivingTomorrow > SequenceConfig'. Give the asset a name associated with a specific state. Now open the asset in the inspector and set the sequence name, display name and status. The 'sequence name' is used as an identifier to retrieve data for the 'SequenceConfig'. The 'display name' will be visible to a host at Living Tomorrow when the visitor is using the application while in a specific state. The 'status' field is important to get right. This will tell the API which commands it needs to send to the application. In the case of 'Loading' we will set it to **'Busy'**, because the application is busy loading something and does not expect any commands from the API.

![Screenshot 2024-04-02 174104](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/5b9b676e-be21-4311-9503-351509d489f2)

Repeat this process for each state associated with each scene. For this tutorial we have set the 'WaitingForStart' status to 'ForceIdle', because the application expects a manual play command from the host at Living Tomorrow. The status for 'Playing' is set to 'Busy', because the application is busy playing something and does not require a command from the API. For 'WaitForEnd' we have chosen the 'Idle' status, because the application is waiting for an automatic play command. This automatic play command will be sent to the application when all visitors that are using the application are in the same 'Idle' state. Finally, we have set the 'Ended' status to 'Ended' to indicate the end of the flow for the entire application, because we only have one scene in our case.

After you have created and configured all of the 'SequenceConfig' assets, find the 'SceneConfig' asset(s) and assign the 'SequenceConfig' assets to the 'Sequences' field.

![Screenshot 2024-04-02 180622](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/a614f8e9-541b-48ca-ab4e-231a642ef80b)

Please note that the order of the 'Sequences' is important. This should correspond with the order of the states of your application.

## Conclusion
In this tutorial, you learned how to set up a Unity project to integrate with the Living Tomorrow CMS API. You learned the process of creating essential assets such as 'Demo Settings', 'GameConfig', 'SceneConfig', and 'SequenceConfig', and how to configure them for communication with the API.

[Next tutorial](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki/Tutorial-2:-Adding-LT_CMS-to-a-scene.)


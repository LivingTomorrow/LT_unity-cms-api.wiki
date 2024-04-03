In this tutorial we will add the LT_CMS GameObject to a scene. This GameObject contains all of the essential scripts for communication with the API. This GameObject makes use of [DontDestroyOnLoad](https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html) which causes LT_CMS to be preserved between scene loads.

## Choosing a scene
You only need to add this object to one scene, because it will remain between scene loads. In most cases you should choose the first scene that is loaded during the flow of your application. You can also create a new scene just to load in Living Tomorrow data and load the rest of the scenes afterwards. For this tutorial we will be using the SampleScene that came with the 3D Core template.

## Creating an instance
To create an instance of LT_CMS, go to the hierarchy window of your scene. Click the plus icon or right click to open a context menu. Make sure you have selected the root of the scene hierarchy. You can now click on 'LivingTomorrow > LT_CMS'
 
![Screenshot 2024-04-03 102206](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/c87a2816-b3ba-46e3-940c-96d9d24f12b0)

Notice that a new object called 'LT_CMS(Clone)' has been added to the scene.

![Screenshot 2024-04-03 103000](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/42014c69-a135-44aa-bb30-1a3a2c11c550)

## Configuration

Click the arrow next to 'LT_CMS(Clone)' to reveal the object children. Find an object called 'GameManager'. Click on it to view it in the inspector. Find a script component called 'Living Tomorrow Game Manager'. You may notice that there are two error messages. These errors appear because we need to assign objects to the 'Game Config' and 'Demo Settings' fields. For this we can use the objects we created in the previous tutorial. After you have assigned these objects, the error messages should disappear.

![Screenshot 2024-04-03 104655](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/373071d2-d48d-4b8b-8120-fe2ce966a40b)

## Conclusion

Now the project configuration has been completed. After having added the 'LT_CMS' to a scene, we can start interacting with the API.

[Next tutorial](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki/Tutorial-3:-Loading-procedure)

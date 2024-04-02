# Getting Started

After you have installed the Living Tomorrow CMS API package into your Unity project using the Unity Package Manager, you can start setting up your project to work with the Living Tomorrow API. If you have not installed this package yet, please follow the [installation guide](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki#installation).

## Folder
To start the setup, we recommend that you create a dedicated 'LivingTomorrow' folder inside the 'Assets' folder for creating Living Tomorrow related assets. This tutorial assumes that you made the 'LivingTomorrow' folder, but you may also choose to use your own folder structure convention.


## Demo settings
Inside the 'LivingTomorrow' folder we will create a 'Demo Settings' asset. While in the 'LivingTomorrow' folder, right click in in the project window.

![Screenshot 2024-04-02 162032](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/647cc32a-b6bd-433f-be75-1ea549509352)

Click 'Create > LivingTomorrow > Demo Settings'. Type a name for the asset, or leave the default name. For this tutorial we will use the default name: 'DemoSettings'. Now open the asset in with the inspector.

You will notice that there are some error messages because some required fields are not set. These fields are required to be set if you wish to test your application using the real API.  If Living Tomorrow has provided you with the required API urls and demo id, you can fill these in. For this tutorial we will be leaving these fields blank. We will also check 'Stand Alone Mode' so we can test without having to use the real API. Set 'Current Auth Type' to 'Client'.

![Screenshot 2024-04-02 163428](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/953b7307-f239-4ce1-9160-9d548b69bb51)




 
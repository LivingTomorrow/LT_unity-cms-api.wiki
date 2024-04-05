The 'app launcher' feature allows Living Tomorrow to remotely start your application. This feature is built into the package. You do not need two write any code to enable this feature, but there are a few things that need to be configured to make sure that app lauching works with your application. We support app launching on Windows, Android and iOS platforms.

## Application identifier

The app launcher feature makes use of [Application.identifier](https://docs.unity3d.com/ScriptReference/Application-identifier.html). By default, this identifier is constructed this way:

`com.{Company Name}.{Product Name}`

You can find the 'Company Name' and 'Product Name' in the 'Player Settings' of your project. Make sure that these fields are set correctly.

![Screenshot 2024-04-05 131458](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/b19dd2ee-61b8-4898-bff8-e8bf6fbf8076)

If you want to know what the identifier looks like for your application, look for a 'Bundle identifier' field or a 'Package Name' field in the 'Player Settings' of your build platform. The exact location of this field will depend on your editor version and build platform. You can also manually override the field.

Android example:

![Screenshot 2024-04-05 131700](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/3d455cc0-d4a4-4cbe-b40a-c5351e5e2601)

## iOS Support
If your application needs to run on iOS devices, you must configure a 'URL scheme'. You will find this in the iOS 'Player Settings'. Look for 'Supported URL schemes'. Set the 'Size' to 1 or increase the number if your application already has a url scheme. Then add a url scheme. You can use the same naming convention as the application identifier.

![Screenshot 2024-04-05 131943](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/966aaf5e-a161-4c1d-a9b4-3cdff106bb6a)

## Conclusion
In most cases you won't have to do any work to be able to support the app launcher feature. If you are ready to deploy your application at Living Tomorrow, you may provide us with your application identifiers so we can launch your application.

## The End
This concludes the tutorial. We hope you found it useful ☺️. 

If you have any questions or suggestions, you can visit the [discussion page](https://github.com/LivingTomorrow/LT_unity-cms-api/discussions/categories).

If you wish to report a problem, feel free create an [issue](https://github.com/LivingTomorrow/LT_unity-cms-api/issues).

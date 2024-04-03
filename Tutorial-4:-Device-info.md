At Living Tomorrow, all devices that are used during tours are labeled with a number or a name. During a tour, the host should be able to see which devices are connected during a demonstration by seeing their device names. That's why it's important to configure the correct device name using the 'DeviceInfo' class.

![heasets](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/31c6e995-592d-4f34-be91-eabd8608d356)

## Simulating OnRequireNameInputEvent
When using 'Stand Alone Mode', the 'Get Device Info' procedure will always succeed by default. An event of the 'DeviceInfo' class called 'OnRequireNameInputEvent' is triggered when a device name needs to be posted to the API. When using the real API, the 'OnRequireNameInputEvent' will be triggered if a device name for the current device can't be found in the Living Tomorrow database. It is possible to simulate this behavior. First, find the 'LT_CMS(Clone)' object in the hierachy and reveal its children. Then, click on the 'DeviceInfo' object to open it in the inspector. Finally, check the 'Simulate Empty Name' checkbox.

![Screenshot 2024-04-03 160024](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/8625a87d-0e88-41b0-b3d4-b656a9920dee)

You can now run the application.

![Screenshot 2024-04-03 160419](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/465b0138-eb47-43c9-8598-2cab066bc228)

Now the loading procedure will not progress past the first step. To be able to proceed, your application must post a device name.



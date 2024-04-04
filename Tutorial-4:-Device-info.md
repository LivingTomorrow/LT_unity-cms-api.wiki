At Living Tomorrow, all devices that are used during tours are labeled with a number or a name. During a tour, the host should be able to see which devices are connected during a demonstration by seeing their device names. That's why it's important to configure the correct device name using the 'DeviceInfo' class.

![heasets](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/31c6e995-592d-4f34-be91-eabd8608d356)

## Simulating OnRequireNameInputEvent
When using 'Stand Alone Mode', the 'Get Device Info' procedure will always succeed by default. An event of the 'DeviceInfo' class called 'OnRequireNameInputEvent' is triggered when a device name needs to be posted to the API. When using the real API, the 'OnRequireNameInputEvent' will be triggered if a device name for the current device can't be found in the Living Tomorrow database. It is possible to simulate this behavior. First, find the 'LT_CMS(Clone)' object in the hierachy and reveal its children. Then, click on the 'DeviceInfo' object to open it in the inspector. Finally, check the 'Simulate Empty Name' checkbox.

![Screenshot 2024-04-03 160024](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/8625a87d-0e88-41b0-b3d4-b656a9920dee)

You can now run the application.

![Screenshot 2024-04-03 160419](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/465b0138-eb47-43c9-8598-2cab066bc228)

Now the loading procedure will not progress past the first step. To be able to proceed, your application must post a device name.

## Posting a device name

We will create a new script to post the device name to the API. Name this script "DeviceNameHandler" and place it in "Assets/LivingTomorrow/Scripts".

> DeviceNameHandler.cs | C#
```C#
using LivingTomorrow.CMSApi;
using UnityEngine;

public class DeviceNameHandler : MonoBehaviour
{
    public string DeviceName = "DPC";
    private void Start()
    {
        {
            DeviceInfo.Instance.OnRequireNameInputEvent.AddListener(HandleRequireNameInputEvent);
        }
        
    }

    private void HandleRequireNameInputEvent()
    {
        DeviceInfo.Instance.SetDeviceNameInGame(DeviceName);
    }

    private void OnDestroy()
    {
        if (DeviceInfo.hasInstance)
        {
            DeviceInfo.Instance?.OnRequireNameInputEvent.RemoveListener(HandleRequireNameInputEvent);
        }
    }
}
```

This script listens to the 'HandleRequireNameInputEvent' and posts a device name as soon as it gets triggered. Add this script as a component to a GameObject in you scene. The 'Device Name' can be changed in the editor. 

The above script is a very simple implementation created to demonstrate how and when to post a device name, but in a real application you should create a GUI to allow the host to configure the device name in a user friendly way. This is an example of what it looks like for one of the VR applications at Living Tomorrow:

![Screenshot 2024-04-03 164323](https://github.com/LivingTomorrow/LT_unity-cms-api/assets/72869492/27bb6e49-896a-4e65-9dbe-3c107edaaad3)

If you are finished testing 'HandleRequireNameInputEvent' you can uncheck the 'Simulate Empty Name' field of 'DeviceInfo'. Otherwise, 'OnRequireNameInputEvent' will always be triggered while in 'Stand Alone Mode'. This means that you have to post the device name each time you start the application in 'Stand Alone Mode'. When using the real API, you will only need to post the device name the first time the application is launched on a device.

## Naming convention
We suggest that you follow this naming convention for device names:

- **{Abbreviated or shortened model name} + {number}** _For production devices. For example: 'Q01' for a Meta Quest with a label of '1'._
- **{Abbreviated or shortened model name} + {DEV} + {number(optional)}** _For development devices. For example: 'QPDEV' for a Meta Quest Pro used for development._
- **{DPC} + {number(optional)}** _For when working in the editor. 'DPC' stand for 'development personal computer'._

## Conclusion
Now that your application is able to post a device name, the host at Living Tomorrow will be able to identify which devices are running your application.

[Next tutorial](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki/Tutorial-5:-Receiving-and-sending-commands)




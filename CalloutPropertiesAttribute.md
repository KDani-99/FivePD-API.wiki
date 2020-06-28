Usage:
```cs
using CitizenFX.Core;
using static CitizenFX.Core.Native.API;
using CalloutAPI;

[CalloutProperties("CalloutName","Author", "1.0")]
public class CalloutName : CalloutAPI.Callout
{
// ...
}
```
![](https://github.com/KDani-99/FivePD-API/blob/master/Images/load.png)

Displayed in the console like:
```cs
<CalloutName> <Version> by <Author> has been loaded.
```
------------
## Name

Type:  ```string```

Usage status: **Required**

The name of the callout, which will be displayed in the console after being loaded.
```cs
public string name { get; private set; }
```
## Version

Type:  ```string```

Usage status: **Required**

The version of the callout, which will also be displayed in the console after being loaded.
```cs
public string version { get; private set; }
```
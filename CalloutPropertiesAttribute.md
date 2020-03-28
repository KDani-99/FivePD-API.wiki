Each callout is required to have a general information. Similar to LSPDFR's Callout Attributes, you have to enter the Probability as well. This attribute makes it easy to manage multiple callouts on the server and gives you an option to lower/increase the chance of your callout to appear.

We plan to add more callout properties in the future, but for now, it's enough.

Usage:
```cs
using CitizenFX.Core;
using static CitizenFX.Core.Native.API;
using CalloutAPI;

[CalloutProperties("CalloutName","Author", "1.0", Probability.High)]
public class CalloutName : CalloutAPI.Callout
{
// ...
}
```
![](https://github.com/KDani-99/FivePD-API/blob/master/Images/load.png)

In a future update, it'll be extended with an author property, so it'll be displayed like:
```cs
<CalloutName> <Version> by <Author> loaded.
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
public string version{ get; private set; }
```
## Probability
Type:  ```enum```

Usage status: **Required**

The probability of your callout. 

Probability options:
```cs
Probability.Low
Probability.Medium
Probability.High
```

```cs
public Callout.Probability probability { get; private set; }
```
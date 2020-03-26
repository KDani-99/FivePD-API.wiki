Each callout is required to have a general information. Similar to LSPDFR's Callout Attributes, you have to enter the Probability as well. This attribute makes it easy to manage multiple callouts on the server and gives you an option to lower/increase the chance of your callout to appear.

We plan to add more callout properties in the future, but for now, it's enough.

What does it look like?

```cs
    public class CalloutPropertiesAttribute : Attribute
    {
        public string name { get; private set; }
        public string version { get; private set; }

        public Callout.Probability probability { get; private set; }

        public CalloutPropertiesAttribute(string name, string version,Callout.Probability probability)
        {
            this.name = name;
            this.version = version;
            this.probability = probability;
        }
    }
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
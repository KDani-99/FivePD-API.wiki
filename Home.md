Welcome to the FivePD-API wiki!

It's basically a 'wrapper' around FiveM's API, so it has the exact same methods/functionalities. The only exception is that we've made only a few available and extended it with our own functions in our API. The reason is that we wanted the creators to have less chance to make mistakes and crash the entire client-side mod (eg. forgetting to unhook Tick events when the callout is completed) and to simplify the object deletion (from manual to automatic). Automatic object deletion is pretty handy, as it deletes every spawned object that's been created as a property or field of the class.

Resource:

- [Callout class](https://github.com/KDani-99/FivePD-API/wiki/Callout-class)
- [Fields and Properties](https://github.com/KDani-99/FivePD-API/wiki/Fields-and-Properties)
- [Methods and Events](https://github.com/KDani-99/FivePD-API/wiki/Methods-and-Events)
- [CalloutPropertiesAttribute](https://github.com/KDani-99/FivePD-API/wiki/CalloutPropertiesAttribute)

Examples:

- [ExampleCallout](https://github.com/KDani-99/FivePD-API/tree/master/Examples)
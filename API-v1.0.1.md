# FivePD API Update 1.0.1

### IsPlayerOnDuty

Returns whether the player is on/off duty.<br/>

Returns: `<bool>`

Example:
```cs
if(Utilities.IsPlayerOnDuty())
{
   // Player is on duty
   ...
}
```

### SetPlayerDuty

Sets player duty status (on/off).

Params:
- onDuty `<bool>`

Example:
```cs
...
SetPlayerDuty(true); // To set the player on duty
...
```

### RequestService

Now you can request every FivePD service from plugins.
From 1.0.1, you don't need to pass the location (`Vector3`).

Services:
- `Ambulance`
- `AirAmbulance`
- `FireDept`
- `Coroner`
- `AnimalControl`
- `TowTruck`
- `Mechanic`
- `PrisonTransport`

Example:
```cs
RequestService(Services.Ambulance);
```

### GetPlayerData

Extended with `DepartmentShortname`.

[Documentation](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4#getplayerdata)

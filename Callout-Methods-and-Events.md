# Required methods and events for a callout

The following methods and events must be in your callout class, otherwise it won't work.
- [OnAccept](https://github.com/KDani-99/FivePD-API/wiki/Methods-and-Events#Init)
- [OnStart](https://github.com/KDani-99/FivePD-API/wiki/Methods-and-Events#OnStart)

All other methods/events can be used, but these are necessary. Check out the callout examples if you are not sure how to use them.

# Methods

Available API methods.

## OnAccept

Use this to spawn peds and set properties.

```cs
public virtual async Task OnAccept() { }
```
You must override this method.
```cs
public override async Task OnAccept()
{
   this.InitBlip(); // InitBlip must be called to spawn the default blip
   // Spawn peds here
}
```
## InitInfo

Initializes the callout.<br/>
Must be called from the constructor of your callout.

Params:
- location<br/>
**Type**: Vector3<br/>
**Description**: The world location of the callout.

InitInfo initializes your callout with default values.
```cs
protected void InitInfo(Vector3 location)
{
    this.AssignedPlayers = new List<Ped>();
    this.AssignedPlayers.Add(Game.PlayerPed);
    this.CalloutDescription = "<Unnamed Callout Description>";
    this.ShortName = "<Unnamed Callout>";
    this.ResponseCode = -1;
    this.Location = location;
    this.Identifier = Guid.NewGuid().ToString();
}
```
And you have to call it like:
```cs
public MyCallout()
{
    // in the constructor
    base.InitInfo(new Vector3(0,0,0)); // callout location
    // and other details of the call
    this.ShortName = "CalloutName";
    this.CalloutDescription = "Default Description";
    this.ResponseCode = 3;
    this.StartDistance = 20f;
}
```

## SpawnPed

Spawns a networked ped, so others can interact with it as well and not just the callout receiver.<br/>
Ped and Vehicle spawning **should always happen** in the Init() method.

Params:
- pedHash<br/>
**Type**: PedHash<br/>
**Description**: PedHash.
- location<br/>
**Type**: Vector3<br/>
**Description**: The location where the ped spawns.
- heading<br/>
**Type**: float<br/>
**Description**: The direction where the ped is heading (0-360 deg).

```cs
Ped ped; // Global Ped
public async override Task OnAccept()
{
  ped = await SpawnPed(PedHash.ChinGoonCutscene, this.Location,12);
}
```

## GetRandomPed
Returns a random PedHash, excluding animals.

Usage:
```cs
...
PedHash randomPed = GetRandomPed(); 
...
```

## SpawnVehicle
Spawns a networked vehicle, so others can interact with it as well and not just the callout receiver.<br/>
Ped and Vehicle spawning **should always happen** in the Init() method.

Params:
- vehicleHash<br/>
**Type**: VehicleHash<br/>
**Description**: VehicleHash.
- location<br/>
**Type**: Vector3<br/>
**Description**: The location where the vehicle spawns.
- heading<br/>
**Type**: float<br/>
**Description**: The direction where the vehicle is heading (0-360 deg).

```cs
Vehicle veh; // Global Vehicle
public async override Task Init()
{
  veh = await SpawnVehicle(VehicleHash, this.Location,12);
}
```

# Events

Events are triggered when specific, pre-defined events occur in the game. These can be useful to attach your own logic to interact with the world when these events happen.<br/>
An event may happen **multiple** times.

## OnAccept
OnAccept will be called when the player accepts the call.<br/>
You must call base.OnAccept(args) to initialize the callout with default properties.<br/>
You don't need to pass any parameter if you don't want to change the default marker.

Params:
- (optional) circleRadius<br/>
**Type**: float<br/>
**Default value**: 75f
**Description**: The radius of the circle on the map.
- (optional) blipColor<br/>
**Type**: BlipColor<br/>
**Default value**: BlipColor.Yellow<br/>
**Description**: The color of the Blip.
- (optional) sprite<br/>
**Type**: BlipSprite<br/>
**Default value**: BlipSprite.BigCircle<br/>
**Description**: Blip sprite.
- (optional) alpha<br/>
**Type**: int<br/>
**Default value**: 100<br/>
**Description**: The opacity of the circle (100% by default).

```cs
 protected void OnAccept(float circleRadius = 75f, BlipColor color = BlipColor.Yellow, BlipSprite sprite = BlipSprite.BigCircle, int alpha = 100)
```

## OnStart
Triggered when the player gets in range of the callout.<br/>
**Note: You must call the base OnStart event in your overridden OnStart event, as it changes a few data which is necessary to have a properly working callout.**<br/>

Params:
- closest<br/>
**Type**: Ped<br/>
**Description**: The closest player's ped will be passed as a parameter. (Only players from AssignedPlayers are checked)
```cs
public virtual void OnStart(Ped closest)
{
  this.Started = true;
  if (closest.NetworkId != Game.PlayerPed.NetworkId)
  {
    this.AssignedPlayers.Add(closest);               
  }
}
```
You must override this in your class.
```cs
public override void OnStart(Ped closest)
{
 base.OnStart(closes)
 // Do not spawn peds here
 // You could remove the marker from the map once the player gets close enough
 // your event logic goes here...
}
```

## OnBackupCalled

Triggered when the player requests backup. The backup code will be passed as a parameter.<br/>
You can create specific events to happen here, such as make the ped flee, etc.<br/>

Params:
- code<br/>
**Type**: int<br/>
**Description**: Backup code (1,2,3 or 99)
```cs
public virtual void OnBackupCalled(int code) { } // 1,2,3,99
```
You must override this method if you want to use it.
```cs
public override void OnBackupCalled(int code)
{
// event logic
}
```
## OnBackupReceived
Triggered when someone accepts the backup. It may happen multiple times, depending on how many players accept it.<br/>
Params:
- player<br/>
**Type**: Player<br/>
**Description**: The player who accepted the backup request.

```cs
public virtual void OnBackupReceived(Player player) { }
```
You must override this method if you want to use it.
```cs
public override void OnBackupReceived(Player player) 
{ 
// event logic
}
```
## OnPlayerRevokedBackup
Triggered when someone who accepted the backup revokes it or cancels the call.<br/>
Params:
- player<br/>
**Type**: Player<br/>
**Description**: The player who revoked the backup.
```cs
public virtual void OnPlayerRevokedBackup(Player player) { } 
```
You must override this method if you want to use it.
```cs
public override void OnPlayerRevokedBackup(Player player) 
{ 
// event logic
} 
```
## OnCancelBefore
Triggered after the callout is completed (or cancelled), but before removing the entities from the map (by the object deleter)
```cs
public virtual void OnCancelBefore() {}
```
You must override this method if you want to use it.
```cs
public override void OnCancelBefore() 
{
// event logic
}
```
## OnCancelAfter
Triggered after the callout is completed (or cancelled), but after removing the entities from the map (by the object deleter)
```cs
public virtual void OnCancelAfter() { }
```
You must override this method if you want to use it.
```cs
public override void OnCancelAfter() 
{ 
// event logic
}
```

For a more **[detailed Callout lifecycle documentation, click here](https://github.com/KDani-99/FivePD-API/wiki/Callout-lifecycle)**

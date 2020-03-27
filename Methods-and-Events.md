# Methods

# Events

Events are triggered when specific, pre-defined events occur in the game. These can be useful to attach your own logic to interact with the world when these events happen.<br/>

## OnStart
Triggered when the player gets in range of the callout.<br/>
**Note: You must call the base OnStart event in your overridden OnStart event, as it changes a few data which is necessary to have a properly working callout.**<br/>
Params:
1. closest<br/>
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
1. code<br/>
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
1. player<br/>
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
1. player<br/>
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
public virtual void OnCancelAfter() 
{ 
// event logic
}
```

# FivePD API Update 0.6.4
You must use this API version for the latest  ( 1.0.5 ) FivePD version<br/>
Old callouts are still compatible, but you might need to make a few changes.

[**Download it here**](https://github.com/KDani-99/FivePD-API/releases/tag/0.6.4)

**(If I missed something, feel free to open an issue)**

## New Features
[GUID](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#setpeddataint-networkidexpandoobject-peddata)<br/>
[GetPedData](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#async-getpeddataint-networkid)<br/>
[SetPedData](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#setpeddataint-networkidexpandoobject-peddata)<br/>
[GetPlayerData (**New `Callsign` and `DepartmentArea` property**)](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#getplayerdata)<br/>
[GetPlayerDataEvent (**New**)](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#getplayerdata-event)<br/>
[CheckRequirements](https://github.com/KDani-99/FivePD-API/wiki/API-v0.6.4---Update#checkrequirements)

**This method is going to change in the next API version:**
```cs
base.EndCallout(); // (Might not work)
```

## GUID
**(If you are using Visual Studio or JetBrains Rider, you might already have a GUID, so you can skip this step. However, if you are using *Command-line build with csc.exe*, you must specify a GUID)**<br/>
<p align="center" style=";height:320px">
  <img src="https://i.imgur.com/PXxt4jL.png" width="" />
  <img src="https://i.imgur.com/4ts8rHJ.png" width="100%" />
</p>

Every callout must specify a GUID (Globally Unique Identifier) to prevent FixedLocation callouts from being spawned multiple times (so to prevent ped stacking).<br/>
To generate a GUID, you can use an [Online GUID Generator](https://www.guidgenerator.com/online-guid-generator.aspx).
To add it:
```cs
[GuidAttribute("a6f854c1-371a-4b2b-93c5-d99989552898")]
[CalloutProperties("Test", "FivePD", "1.0", Probability.Medium)]
public class Test : CalloutAPI.Callout
{
	...
}
```
By not specifying a GUID, a warning message will show up: **"No GUID"**.

## async GetPedData(int NetworkID)

You _cannot_ use this method in the constructor.<br />

- ```NetworkID``` `<int>` <br/>
	- **Description**: Network id of the ped (ped.NetworkID)
- **Returns**: `<dynamic>`

Returns the following data of the given ped (with NetworkId)
- Firstname `<string>`
- Lastname `<string>`
- Warrant `<string>`
- License `<string>`
- DOB `<string>` (mm/dd/yyyy format)
- AlcoholLevel `<double>`
- DrugsUsed `<bool []>`
- Gender `<string>`
- Age `<int>`
- Address `<string>`
- Items `List<dynamic>`
- Violations `List<dynamic>`

To get the data, you must spawn the ped, then
```cs
Ped ped;
...

dynamic data = await this.GetPedData(ped.NetworkId);
```

(Example) Usage:
```cs
// eg. in Init()
public async override Task Init()
{
	dynamic data = await this.GetPedData(suspect.NetworkId); // you must await it
            
        string firstname = data.Firstname;
}
```
To get the firstname of the ped:
```cs
string firstname = data.Firstname;
```
To get the lastname of the ped:
```cs
string lastname = data.Lastname;
```
To get the warrant:
```cs
string warrant = data.Warrant;
```
To get the license:
```cs
string license = data.License;
```
To get the date of birth"
```cs
string dob = data.DOB;
```
To get the ped's blood alcohol content:
```cs
double alcoholLevel = data.AlcoholLevel;
```
To get the drugs:
```cs
bool[] drugs = data.DrugsUsed;
// drugs[0] -> Meth (if it is true)
// drugs[1] -> Cocaine (if it is true)
// drugs[2] -> Marijuana (if it is true)
```
To get the gender of the ped:
```cs
string gender = data.Gender;
```
To get the age of the ped:
```cs
int age = data.Age;
```
To get the address of the ped:
```cs
string address = data.Address;
```
To get the items:
- item is an object and has the following properties:
- ```Name``` and ```IsIllegal```
```cs
List<dynamic> items = data.Items;
```
To get an item
```cs
string name = items[0].Name;
bool isIllegal = items[0].IsIllegal
```
To get the violations:
- violation is an object and has the following properties:
- ```Offence``` and ```Charge```
```cs
List<dynamic> violations = data.Violations;
```
To get a violation
```cs
string offence = violations[0].Offence;
string charge = violations[0].Charge;
```
```cs
// A way to get the items
foreach (var elem in items)
{
	string itemName = elem.Name;
	bool isIllegal = elem.IsIllegal;
}
// A way to get the violations
foreach (var elem in items)
{
	string offence = elem.Offence;
	string charge = elem.Charge;
}
```

## SetPedData(int NetworkID,ExpandoObject PedData)

You _cannot_ use this method in the constructor.<br />

- ```NetworkID``` `<int>` <br/>
	- **Description**: NetworkId of the ped
- ```PedData``` `<ExpandoObject>` <br/>
	- **Description**: Ped data

You can set the data of your spawned ped. You **don't** need to set every detail of your ped, these are just optional. Even if you only set the firstname of the ped, other information will be random.

**Optional**
- firstname `<string>`
- lastname `<string>`
- alcoholLevel `<double>`
- drugsUsed `<bool []>` ([0] -> Meth, [1] -> Cocaine, [2] -> Marijuana) (set each to true or false)
- items `List<object>`<br/>

First, you need to create a new ExpandoObject:
```cs
dynamic pedData = new ExpandoObject();
```
Firstname,lastname
```cs
pedData.firstname = "Example";
pedData.lastname = "Name";
```
To set the alchol level of the ped:
```cs
pedData.alcoholLevel = 0.0;
```
To set the used drugs:
```cs
pedData.drugsUsed = new bool[] {false,false,true}; // [0] -> Meth, [1] -> Cocaine, [2] -> Marijuana
```
To set the items:
```cs
List<object> items = new List<object>();

object phone = new {
	Name = "Phone",
	IsIllegal = false
};

items.Add(phone)
pedData.items = items;

this.SetPedData(ped.NetworkId,pedData);
```

## GetPlayerData()

- **Returns**: `<dynamic>`

You _cannot_ use this method in the constructor.<br />
Returns data of the Player who received the callout

Usage:
```cs
dynamic playerData = this.GetPlayerData();
```

You can obtain the following information about the player:
- Department `<string>`
- DepartmentID `<int>`
- DepartmentArea `<enum>`
- DisplayName `<string>`
- Rank `<string>`
- XP `<int>`
- Callsign `<string>`

To get the name of the player:
```cs
string displayName = playerData.DisplayName;
```
To get the id of the department that the player is in:
```cs
int departmentID = playerData.DepartmentID;
```
To get the department:
```cs
string department = playerData.Department;
```
To get the department area:
- Can be useful to when you are creating callouts for certain areas ( eg. Highway callouts, Park callouts etc.)
- Use it in `CheckRequirements()`
```cs
DepartmentArea area = playerData.DepartmentArea; 
```
Available areas (Can be found in the Callout class):
```cs
public enum DepartmentArea
{
    SANDY_SHORES = 0,
    LOS_SANTOS = 1,
    LOS_SANTOS_SOUTH = 2,
    BLAINE_COUNTY = 3,
    HIGHWAY = 4,
    PALETO_BAY = 5,
    PARKS = 6,
    PORTS = 7,
    LS_AIRPORT = 8,
    SEA = 9,
    FORT_ZANCUDO = 10
}
```
To get the rank:
```cs
string rank = playerData.Rank;
```
To get the XP:
```cs
int xp = playerData.XP;
```
To get the Callsign:
```cs
int xp = playerData.Callsign;
```

## GetPlayerData Event

You can now access the PlayerData object even outside of this API. To receive it, you must pass a Callback, and it returns the playerData dynamic object, which contains the same details as the dynamic that GetPlayerData() returns.
```cs
BaseScript.TriggerEvent("FivePD::Addons::GetPlayerData", new Action<object>((playerData) =>
{
   dynamic _playerData = playerData;
}));
```

## CheckRequirements
You can define requirements for your callouts. <br/>
If it returns true, your callout will be started, otherwise an other callout will be rolled.<br/>
See [Issue #10](https://github.com/KDani-99/FivePD-API/issues/10)

Example
```cs
public override async Task<bool> CheckRequirements()
{
    if (World.CurrentDayTime.Hours < 20)
	return false; // Your callout won't start if the time is less than 20
    return true; // start your callout
}
```

**More things to come in the next API version!**

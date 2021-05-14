## Description
Creates a CircleZone using [PolyZone](https://github.com/mkafrin/PolyZone/wiki/CircleZone) which can be interacted with.

## Format
```lua
AddCircleZone(name: string, center: vector3, radius: float, options: table, parameters: table)

options = {
    name: string -- Name of BoxZone
    heading: float   -- Heading of BoxZone
    debugPoly: boolean    -- Toggle debug drawing for BoxZone
    minZ: float  -- Minimum Z coordinate for the BoxZone
    maxZ: float  -- Maximum Z coordinate for the BoxZone
}

parameters= {
    options: table {event: string, icon: string, label: string}
    job: string -- "all" will represet all jobs
    distance: int -- distance between player and the model
}
```

## Code Example
```lua
Citizen.CreateThread(function()
    AddCircleZone("PoliceDuty", vector3(441.79, -982.07, 30.69), 1.4, {
	name="PoliceDuty",
	heading=91,
	debugPoly=false,
	minZ=30.79,
	maxZ=30.99
    }, {
        options = {
            {
                event = "signon",
                icon = "far fa-clipboard",
                label = "Sign On",
                job = {"police", "ambulance", "mechanic"},
            },
            {
                event = "signoff",
                icon = "far fa-clipboard",
                label = "Sign Off",
                job = {"police", "ambulance", "mechanic"},
            },
        },
        distance = 1.5
    })
end)
```
## Format

```lua
AddTargetModel(models: table, parameters: table)

models= {
   -- Int32 Object Hashes
}

parameters= {
    options: table {event: string, icon: string, label: string, job: string[]}
    distance: int -- distance between player and the model
}
```

## Code Example

```lua
Citizen.CreateThread(function()
    local objects= {
        `prop_cs_dumpster_01a`,
        `prop_dumpster_02a`
    }
    AddTargetModel(objects, {
        options = {
            {
                event = "dumpster:search",
                icon = "fas fa-dumpster",
                label = "Search Dumpster",
                job = {"all"},
                shouldShow = function()
                    if condition then
                        return true -- Optional function, return true to show, false to hide option. 
                    end
                    return false
                end
            },
        },
        distance = 2.5
    })
end)
```
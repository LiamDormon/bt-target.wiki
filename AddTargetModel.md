## Format

```lua
AddTargetModel(models: table, parameters: table)

models= {
   -- Int32 Object Hashes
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
                job = {"all"}
            },
        },
        distance = 2.5
    })
end)
```
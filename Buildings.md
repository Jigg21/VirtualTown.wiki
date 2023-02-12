# Building (base class)
## Instance Variables
* Building.Occupants : [list] villagers in the building currently
* Building.IsPrivate : [bool] if the building is private (currently unused)
* Building.buildingNumber : [int] index of the building in the towns
* Building.buildingName : [String] the building's name
* Building.Town : [Town] the town the building is in
* Building.bClass : [[buildingClass](https://github.com/Jigg21/VirtualTown/wiki/CONST#buildingclass)] enum that describes a building
* coords : [list] a list of coordinates describing the buildings shape

## Instance Functions
* Building.addOccupant(Villager) : add a villager to the building
* Building.removeOccupant(Villager) : remove an occupant from the building
* Building.getOccupants() : returns a copy of the occupants list
## Base functions
* Building.activate(Villager) : building function when a villager activates it
* Building.timeUpdate() : building functions that activate every tick
* Building.dailyUpdate([TownData](https://github.com/Jigg21/VirtualTown/wiki/Context-dictionary)) : building functions that activate once a day




 
 
Sometimes referred to as a town

## Instance variables
* townName : [string] name for the ship
* networkAdapter : [ShipNetworkAdapter] ShipNetworkAdapter to handle the town and sync it with a server
* townAge : [int] number of cycles old the town is
* townAgeReadable : [string] town age in a readable format
* cargo : [dict] a dictionary representing all the cargo the ship has


## Instance functions
* FindBuilding(targetClass) : find a building with the given [buildingClass](https://github.com/Jigg21/VirtualTown/wiki/CONST#buildingclass-enum)
* getSimState() : get the current state of the ship, returns a [context Dictionary](https://github.com/Jigg21/VirtualTown/wiki/Context-dictionary)

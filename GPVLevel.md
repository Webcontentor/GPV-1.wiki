A level is a definition query applied to a layer to show only a particular "slice" of that layer.  It is commonly used to view individual floors in buildings but can also be used to slice layers on other attributes, such as time or elevation.

### Columns
* **ZoneLevelID** - The ID of the zone/level specification (not null).  Links to [GPVZoneLevel](GPVZoneLevel).  
* **LevelID** - The unique identifier for this level (not null).  This should be a value returned in the _LevelField_ of [layers](GPVLayer) to be rendered by level. 
* **DisplayName** - The name of this level on the interface.  If null, defaults to _LevelID_.
* **SequenceNo** - A number specifying the display order of this level (not null). 
* **Active** - Specifies whether this level should be available for use, 1 for yes and 0 for no.  If null, defaults to 0 (no).

### Deactivation
Deactivating a level will automatically deactivate all [zone/level combinations](GPVZoneLevelCombo) associated with the level.
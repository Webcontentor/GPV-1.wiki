A zone is a named extent defined by one or more features in a layer having a specified attribute value.

### Columns
* **ZoneLevelID** - The ID of the zone/level specification (not null).  Links to [GPVZoneLevel](GPVZoneLevel).  
* **ZoneID** - The unique identifier for this zone (not null).  This should be a value found in the _ZoneField_ of the [layer](GPVLayer) containing the zone features. 
* **DisplayName** - The name of this zone on the interface.  If null, defaults to _ZoneID_.
* **SequenceNo** - A number specifying the display order of this zone (not null). 
* **Active** - Specifies whether this zone should be available for use, 1 for yes and 0 for no.  If null, defaults to 0 (no).

### Deactivation
Deactivating a zone will automatically deactivate all [zone/level combinations](GPVZoneLevelCombo) associated with the zone.
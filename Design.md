## Basic Room (Freely Navigable)

> Ref: https://github.com/amcgregor/sundering-rooms/issues/1

### Required

* Associated Character Name
* Project Name
* Choice: Indoor / Outdoor
* Short Name (Coloured; uncoloured produced through stripping.)
* Long Description (Coloured)
* Smell (Coloured)
* Listen (Coloured)
* Items (Coloured, Details; minimum 3, expandable)

### Optional

* Target Area
* Exits
* Ambiance (Coloured; minimum 3, expandable)
* NPC(s) Present [builder; extant]


### Stretch

* Long Description modified by day/night or seasonal cycle. (Append or replace.)
* Single Selection (Fixed List)
	* Terrain Type
	* Travel Type
	* Light Level


## Basic + Door Navigation

> Ref: https://github.com/amcgregor/sundering-rooms/issues/2

* Inherit Basic
* Repeatable (Multiple Doors)

### Required

* Door Keyword (Default: `door`)

### Doors

* Unique Keyword
* Long Description (Coloured)

### Options

* Door Open/Close Emote (Coloured)
* Door Lock/Unlock Emote (Coloured)
* No Phase [Boolean]
* Lock Level 0-9 [Spinner]


## Amenities

> Ref: https://github.com/amcgregor/sundering-rooms/issues/4

All amenities are optional.

### Booleans

* Board / Ledger (Exclusive)
* Mirror
* Laboratory
* Forge
* Personal Storage
* Prison


#### Board / Ledger (Exclusive)

* Character Name
* `board` Keyword (defaulting to `board`)
* Short Description (providing a default)
* Long Description (providing a default; coloured)


#### Mirror

##### Required

* `mirror` Keyword (defaulting to `mirror`)
* Short Description (providing a default)
* Long Description (providing a default; coloured)


#### Laboratory

No additional information required.


#### Forge

No additional information required.


#### Personal Storage

* Character Name
* `chest` Keyword (defaulting to `chest`)
* Short Description (providing a default)
* Long Description (providing a default; coloured)
* Storage Activation / Deactivation
	* Personal Description (providing a default; coloured)
	* Room Description (providing a default; coloured)


#### Prison

Not customizable.


## Library

> https://github.com/amcgregor/sundering-rooms/issues/3

### Required

* Character Name


## Dock

> https://github.com/amcgregor/sundering-rooms/issues/5

### Required

* Dock Name

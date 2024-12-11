```
# BoozeResource.gd (Extends Resource)
extends Resource

class_name BoozeResource

# General Stats
@export var name: String
@export var abv: float       # Alcohol by Volume (percentage)
@export var color: Color     # Display color (e.g., for cocktails or visuals)
@export var flavor_profile: String  # Description of the flavor (e.g., "Sweet", "Herbal")
@export var origin: String   # Region or country of origin
@export var rarity: int      # Common (1), Uncommon (2), Rare (3), Legendary (4)
@export var versatility: int # How many recipes it can be used in (scale: 1-10)
@export var price: int       # Base price in in-game currency
@export var special_effect: String = ""  # Any unique bonus or effect

# Visual/Gameplay Effects
@export var icon: Texture2D  # Icon to represent the booze in menus
@export var description: String  # Flavor text or lore about the booze
```

---

```
[resource]
resource_name = "Frostbite Vodka"
script = "res://BoozeResource.gd"

name = "Frostbite Vodka"
abv = 40.0
color = Color(1, 1, 1) # Clear
flavor_profile = "Neutral"
origin = "Finland"
rarity = 1 # Common
versatility = 9 # Highly versatile
price = 20
special_effect = ""
icon = SubResource(1) # Assign an image
description = "A crisp and clean vodka from the icy landscapes of Finland."

```

---
{"dg-publish":true,"permalink":"/fishers-game/"}
---

Design
	Art style (2D/3D? Pixalart/Lowpoly? etc)
	Music style
	Assets and animation etc
	Worldbuilding and Story
Gameplay
	Core gameplay loops
	Additional gameplay elements
	Items, variation and depth
	Balancing?





Reference games:
- About fishing
- Cast and chill
- Dredge
- orion and blue
- webfishing
- Four seasons - Elca gaming
- Skylanders ()
- no rest for the wicked
- sky





### Core Gameplay Loops

- [ ] Fishing
	- [ ] Aiming
		- [ ] Distance
		- [ ] Anticipation (how long to aim accurately)
		- [ ] Spotting fish dense areas
		- [ ] watch out for obstacles (hook getting stuck behind stuff, weather/water issues)
	- [ ] Waiting
		- [ ] PLSSSS SOMETHING WHAT DO I DO????????
		- [ ] Wandering NPC's in fishing locations
	- [ ] Reeling in 
		- [ ] Timing
		- [ ] strength
		- [ ] Speed
		- [ ] Luck (for what type is caught)
	- [ ] Fish types ((average size+weight / individual size+weight) * value)
		- [ ] value
		- [ ] rarity 
			- [ ] cursed legendary fish 
			- [ ] narwal 
			- [ ] Snhorse
		- [ ] Size 
		- [ ] Weight
		- [ ] Age (Impacts size if below x, impacts value if above x)
		- [ ] Sight / scared (are they avoiding specific hooks or lines or other fish etc)
		- [ ] Location
		- [ ] Weather
		- [ ] Time of day
		- [ ] Bait attraction
		- [ ] Population??
	- [ ] Fishing guide 
		- [ ] Collection archive indicator thing (show how many and which fish you already caught before)
		- [ ] Info about how and what for each fish (would be slowly unlocked with quests + unlockable pages at specific shops or side quests or random encounters such as a page in a bottle you fished up)
		- [ ] Achievements (physical medals inside the book)
	- [ ] upgrade tree for equipment
		- [ ] Rod (strength, accuracy)
		- [ ] Line (Strength, far, depth)
		- [ ] Hook (grip, bait types)
		- [ ] Bait (luck, specific types, speed)
		- [ ] Storage box (storage)
		- [ ] Boat (location)
		- [ ] outfits (protection??(sea monsters, weather, toxic), extra storage for hooks or fish or etc etc)
			- [ ] raincoat
			- [ ] big hat with fish hooks to hold extra fish or bait
		- [ ] Defensive weapons?? 
			- [ ] birds stealing fish
	- [ ] Inventory management (very light aspects)
		- [ ] Inventory limit (storage box, boat, outfit)
		- [ ] equipment can break in certain cases and bringing extra will take some inventory slots
	- [ ] throwing fish mechanic
		- [ ] throw back to water
		- [ ] throw at npcs
- [ ] Town Exploration / Quests
	- [ ] Day cycles (also effecting shops opening/closing or busy hours etc)
	- [ ] Seasons change in village?
	- [ ] Town locations
		- [ ] Boat store
			- [ ] modular boat building system (bigger nets for passive fish, or active net as an additional way to get fish, harpoon gun??, extra storage, sails, cooking on the boat)
		- [ ] Wood store (Fishing rods, furniture, decoration, boats)
		- [ ] Metal store / blacksmith (hooks, upgrades and stuff)
		- [ ] String, rope and binding store (fishing line, sailboat type stuff)
		- [ ] Food store (to sell fish to??) / restaurant
		- [ ] book store (for a "how to do ... dummies" to possibly unlock new skills like climbing)
		- [ ] pottery store (decoration)
			- [ ] Pottery making minigame
		- [ ] Plant store
			- [ ] Plant caring small gameloop 
				- [ ] Flowers
				- [ ] Vegetable/fruit for bait for example
				- [ ] Collecting plants from the wild or fishing them up while getting further with the fishing
		- [ ] info store for the Fishing Guide book thing for example
		- [ ] cheese shop as a little reference to my non obsessive behavior regarding cheese specifically
		- [ ] traveling merchant cart to far away cities upgrade
		- [ ] fishing tool modular crafting system
		- [ ] Cooking system (selling cooked fish)
		- [ ] looting materials in the environment
			- [ ] trees for wood for boats etc
	- [ ] NPCs
		- [ ] Leveling so they sell more items or services in their stores like bait, materials, repairs
		- [ ] gaining reputation points
			- [ ] so they come by your own store more often / give more money for doing their quests 
			- [ ] would also unlock additional quests (either having really good or really bad reputation)
	- [ ] Story elements (through quests)
		- [ ] small quests and missions
		- [ ] bigger (multi part) quests
		- [ ] also non fish related random encounters/quests??
	- [ ] Hidden secrets and items in town
	- [ ] Buying a house / expanding the shop building for more rooms
	- [ ] semi-openworld 
		- [ ] Start at docks
		- [ ] River
		- [ ] Waterfall
		- [ ] Lake
		- [ ] Ocean
		- [ ] Swamp
		- [ ] Redwoods
		- [ ] Cherry blossom grove (Koi fish)
		- [ ] snow (ice bear with a hole thing)
		- [ ] Lava lake
		- [ ] Void liquid
		- [ ] Celestial rivers / lakes
		- [ ] etc
			- [ ] Each scene has a (hidden?) level with specific rewards at the end of it. this can also be fun for variation in gameplay
				- [ ] climbing a tree and fishing from a branch (grappling hook, climbing mechanic, platforming level???)
			- [ ] NO MAP!!!!
				- [ ] maybe eventaully road signs either placable by the player or for specifically main quests
			- [ ] Weather effect as limiting factors (example: need a raincoat to go to next area)
- [ ] Shopkeeping 
	- [ ] Networking Map
		- [ ] New NPCs coming in to town
		- [ ] More random visitors (for idle money)
		- [ ] Exporting fish to outside of town 
	- [ ] Manage the shop
		- [ ] Set opening times and alerts for events
		- [ ] Organize / shop front 
		- [ ] big ass freezer
	- [ ] Decoration
		- [ ] Shop customisation
		- [ ] Character customisation
		- [ ] mementos as old gear thats a little useless but was once needed to progress
	- [ ] Upgrade tree 
		- [ ] NPC worker for idle money
	- [ ] Special guests 
		- [ ] Special rewards
			- [ ] Effect boosts (similar to potions or spells. could be temporary or a permanent ability boost)
			- [ ] Special additional customisation choices (both character and shop decoration)
			- [ ] items or money etc 
	- [ ] Fillet the fish
	- [ ] cooking fish 




Instrument shop 
minigame with instruments playing

boss type stuff (in an unique way) for quest ends







### Coding systems 

- camera system
	- With restraints but make it vaguely similar to Skylanders 
		- Tho preferably no platforming bc in skylanders that is probably the most frustrating part
		- Make sure hidden pathways or secrets can be spotted by the camera angles and not completely impossible to find
	- Have the environment be a little bit from a distance instead of first person to make it feel more artistic and be able to do more with compositions/framing/storytelling. (first person can quickly feel immersion breaking and can accidentally highlight rough edges in the map design for example)
- movement
	- smooth, responsive and easy to use 
		- Walk in any direction (left, right, back, forward, run, jump??)
		- Hidden walls are not frustrating but logical (on docks cant fall in the water, make sure theres nowhere where it seems the player can get to but actually cant, etc)
	- controller support please
- art style
	- Fog, sunrays, lots of trees and foliage can be done as textures on 2D plane
	- Baked lighting for 3D shapes like the town 
		- Keep in mind daylight cycles and how tf do you use baked lightmaps for that???
- Inventory
- Save files
- Character customization
- Fishing 
	- top down (non movable, only automatic) view
	- rotatable view closer to the hook
	- Side view







priority list:
- [ ] Blockout scene 
	- [ ] vague town
	- [ ] docks
	- [ ] river??
- [ ] Camera + movement player
	- [ ] different camera angle for fiwh
- [ ] fishing system 
	- [ ] Physics?? 
	- [ ] sentient fosh
	- [ ] fish stats 
		- [ ] value
		- [ ] randomization
- [ ] shop (basic system)
	- [ ] placeholder cubes for interaction (collected fish -> money)
- [ ] Inventory 
	- [ ] limit
		- [ ] upgradable with money? as test
	- [ ] items
		- [ ] fish 
		- [ ] gear
			- [ ] rod
			- [ ] bait 
		- [ ] money

Secondary priority list:
- [ ] Boat
- [ ] Store system expansions
	- [ ] 
- [ ] NPC's
	- [ ] Shops
	- [ ] Quest
- [ ] Modular rod crafting system
- [ ] Save games
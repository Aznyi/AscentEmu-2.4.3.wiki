Welcome to the AscentEmu-2.4.3 wiki!



# # Tested Systems

* Flight Masters and pathing works as expected
* Area Triggers for area discovery seem to operate as expected
* Transports now work as expected including Zepplin Master gossips as compared to WoW Classic TBC as of the latest revision
* Guard Gossips work as expected
* Personal Banks work as expected


### Battlegrounds:

Alterac Valley is mostly finished, there are some items that other emulators don't have such as the bombing animations that need to be wrapped up.
WSG has been tested and is blizlike.
Arathi Basin has been tested and is now blizzlike.


# Partially Working
* Guild banks I've partially implemented when bringing the core to 2.4.3 these need improvement you can't withdraw money after deposit and guild permissions are now borked when attempting to save



# Things not implemented
* We need a Mangos/Trinity -> Ascent database converter so I don't have to focus on things like create spawns, quest texts, etc I can directly focus on other items in the core itself
* Alterac Valley is completely missing (possibly port Arcemu's (with Credit) Summit iteration or build my own)
* AntiCheat needs work, we need to review Mangos implementation of Warden adaptations and finish that idea possibly
* Ad.exe Map extractor needs work, some maps are missing on extraction
* Core needs to be ported from VSPROJ to CMake compiling to make it more universal
* Localization manager needs work to provide multi-language support (low priority)


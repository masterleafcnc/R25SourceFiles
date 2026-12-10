# 1.02+ XML files
Due to the amount of time and effort I’ve invested in R25, I’m asking that other patches do not use or incorporate my work for the next few months. I’d like the focus to remain on 1.02+ during this period.
In the future, I’m open to sharing, but I want to avoid situations where my work is reused immediately after release. Given the level of investment involved, I believe this is a reasonable request.

This cannot be compiled as a standalone mod as it does not contain all of the 1.02+ files, only the ones I have modified or added over the years.

<p align="center">
  <img src="./CommunityPatch/images/R25.png" style="width: 50%;" alt="R25">
</p>

R25n (Latest Version)
* 
# General Changes
* 
* 1.02+ R25 is now available as a patch, meaning the Campaign, Global Conquest, and custom maps are now all compatible with it. 
* Fixed a bug that prevented structures from being placed on terrain where a structure had recently been destroyed.
* Fixed an issue that caused the Stasis Shield to ignore garrisoned Hammerhead infantry.
* Improved the fix for the Avatar commandeering technology exploit, preventing multiple Avatars from commandeering the same unit.
* Adjusted the GDI Refinery's geometry to prevent Harvesters from getting stuck inside it.
* Fixed an issue that caused units inside Stasis Shields to be affected by Phase Field when caught within its radius.
* Fixed the Scrin “Beacon Placed” sound so that it now plays the correct audio.
* Fixed a bug that caused drop pods to be unaffected by the Stasis Shield.
* Increased the number of repair drones at Battlebases from 3 to 4.

# Skirmish AI Changes
* 
## Campaign

* Fully adapted/fixed campaign maps will follow (with map specific fixes).
* Revamp entire General AI behaviour from scratch with compatibility for 1.02+.
* Fix and improve incomplete/incorrect Attack states (Proactive, Reactive & Context Specific).
* Scale Easy, Medium & Hard to a more suitable consistency.
* 
## Skirmish

* Recreated Skirmish AI logic from scratch to comply with 1.01/1.02/1.02+ economy changes.
* Improved Personality types with distinct behaviours for each.
* Medium & Hard now have proper scaling in difficulty in relation to Easy and Brutal.
* Brutal retains base game 200% resource modifier.
* Fixed incorrect unit listings, target types for prioritized targets (Engineers, Commandos, Bridges, Husks, Garrisons) for sub factions.
* Improved Budget management definitions.
* Fixed an issue where the AI would crash the game if it made Steel Talons Heavy Harvesters.
* Fixed an issue where reload/dock based aircraft would formation move for some states instead of moving at native speed.
* Fixed cases whereby Opening Moves would request to build units that are not available at certain tech levels.
* Fixed cases whereby certain subfactions would request to build unit(s) in their Opening Moves and Unit Preferences that they do not have access to or do not exist/were cut from the game during development.
* Unit Preferences have been redesigned to be dynamic depending on specific battlefield/match conditions.
* Improved reactivity based on personality type and match conditions.
* AI now garrisons Epic units if idle/free infantry are available.
* AI will make more frequent use of Support Powers.

## Global Conquest

* Global Conquest Support for all supported EA maps in 1.02+ has been implemented.
* Special thanks to Desolator Trooper for Global Conquest building map placements.


# R25i Changelog

* Fixed an issue causing the Zone Shatterers’ Overload Beam to be cancelled if the unit was destroyed at the same time as firing. [Video Link](https://youtu.be/ebnZMcJlfaE)
* Fixed a mod-related issue that allowed Motherships to force-fire at the ground from beyond their central point.
* Fixed a mod-related issue causing Stasis Shields to fail to cancel Mothership attacks.
* Fixed an issue causing infantry units, excluding Zone Troopers, to inconsistently auto-acquire targets while inside Hammerheads.
* Fixed an issue with the Hammerhead landing time delay buff. The delay should now remain consistent each time the unit lands or takes off.
* Optimized the script to reduce table lookups, potentially improving overall performance. 
* Fixed a crash on Tournament Reef and a desync issue on Hot Sands.
* Adjusted the spawn positions on Toxicity to make it easier to counter early Shadow Team rushes.

# R25 - R25h Changelog

## Hotfixes

* Issues to do with map terrain have been fixed.
* Improvements have been made to enhance game stability.
* Fixed an issue affecting how squad experience is counted inside of Hammerheads.
* Fixed an issue causing MCVs to be undeployable when Tiberium Vein Detonation, Catalyst Missile is used on them.
* Added Shockwave Artillery to the crash fix list affecting Sonic Emitters and Shatterers.
* Shatterers dying inside of V35 Ox Transports now appear normal.
* Fixed a crash with Shatterers/Sonic Emitters taking damage from objects that dispatch other objects to deal damage.
* Fixed an issue causing Avatars/Purifiers to go rogue when recaptured after Rage Generator.
* Fixed a crash issue caused by the Redeemers Rage Generator and Phase Field on Mechapedes.

## Bug Fixes

* Fixed the free infantry exploit affecting all squads in the game. [Video Link](https://youtu.be/n7UVaZAKLw8)
* Fixed a squad veterancy issue affecting Mechapedes, Sniper Teams, Black Disciples, and Confessor Leaders.
* Fixed an issue causing MCVs to ignore move commands while packing up.
* Fixed an issue causing EMP’d phased units to retain their phased status and visual effects after the phase timer expired.[Video Link](https://youtu.be/1pP_DTagHzs)
* Fixed the Rage Generator model state persisting beyond the intended six-second duration on units affected by EMP. [Video Link](https://youtu.be/IPcT7_ZTqrQ)
* Fixed an issue preventing the Supersonic Airstrike from damaging aircraft over uneven terrain.
* Fixed an issue causing Firehawks to sometimes fail to bomb after receiving a player-issued force-fire command.
* Fixed an issue causing Sonic Emitters and Shatterers to have their weapon fire canceled when they were destroyed. [Video Link](https://youtu.be/oEN7zRvjT3M)
* Fixed an issue causing V35 Ox and Carryall transports to continue providing vision after landing and flying off the map.
* Fixed a Stasis Shield, Temporal Wormhole issue that allowed units caught on the edge of its area of effect to be affected.
* Fixed an issue causing Harvesters to ignore box-selection commands drawn around garrisoned structures. [Video Link](https://youtu.be/ihhgtO-OIbQ)
* Fixed an issue preventing Nod turrets from respawning after being hit by Tiberium Vein Detonation, Overlord's Wrath, or the Ion Cannon.
* Fixed an issue causing reverse-move bug detection to run on units that had not moved before reversing.
* Fixed an issue causing units to move awkwardly when reversing after attacking and coming to a stop. [Video Link](https://youtu.be/qP_ZDwdd9ss)
* Fixed an issue causing the Sniper Team spotter to spawn instantly in front of the Barracks.
* Updated the Mechapede to benefit from the rally-point bug fix.
* Desyncs on the maps Unfair Advantage, Dead Eight, Dockside Devastation have been fixed.

## Balance Changes

* Juggernaut / Behemoth - Turret turn speed increased from 40 to 50.
* Riflemen Squad - Base damage against Disintegrators before researching AP Ammo increased by 10%.
* Hammerhead - Landing time when picking up infantry reduced. Delay after loading or unloading infantry also reduced.
* Zone Raiders - Anti-air damage reduced from 140 to 120.
* Grenadier Squad - Attack range increased by 10% while garrisoned inside a Hammerhead.
* Avatar / Purifier - Repair rate increased by 15%.
* Gun Walker / Shard Walker - Firing arc reduced from 25° to 15°, requiring the unit to align more closely with its target before firing.

## Gameplay Changes

* Hammerhead Garrisons [Video Link](https://youtu.be/zH8fEGT6w1k) - Infantry garrisoned inside Hammerheads can now fire over structures.  
Applies to：
    * Zone Troopers
    * Zone Raiders
    * Missile Squads
    * Riflemen Squads
    * Grenadier Squads
    * Mutant Squads.

## Visual / Sound Fixes

* Normalized the Shatterer's sinking rate after destruction to match that of the Slingshot.
* Fixed the decal size of the Shatterer and Zone Shatterer.
* Fixed an issue causing Shredder Turret hubs with the subfaction Quad Turret upgrade to disappear when heavily damaged.
* Fixed the Traveler Engine mesh displayed on Devastator Warships while inside Ion Storms.
* Fixed footstep sounds on several units.
* Fixed an issue causing Firehawk Stratofighter boosters to disappear while climbing hills.

# R24s - R24u Changelog

## Bug Fixes

* Fixed an issue causing Black Hand Commandos to stealth within garrisons.
* Fixed an issue causing cyborgs, Nod Tiberium infused infantry to not take damage from Infestation Hives.
* Fixed an issue causing units to go through Stasis Shields while reverse moving. [Video Link](https://youtu.be/qH2a-spm3fI)
* Significant improvements made to the reverse move workaround have been made. [Video Link](https://youtu.be/wCe6bbZnP4U)
* Fixed an issue causing Kane Edition Devastator Warship, Planetary Assault Carriers to show the Traveler Engine mesh after being constructed.
* A desync cause has been fixed.
* A crash issue reported by some users from versions R24s to R24t has been fixed.

# R24q Changelog

## Balance Changes

* Shock Trooper hp reduced from 400 to 360.
* Scrin, Reaper-17 Shock Trooper/Ravager speed increased by 10%~.
* Storm Columns now one shot Firehawks again but no longer deal splash damage to aircraft.
* Infestation Hives are now sellable, hp increased by 10%.
* Wormhole cost increased from 2000$ to 3500$.

## Bug Fixes

* Traveler Engines are no longer visible on damaged unupgraded Scrin warships, it now also shows when buffed by an Ion Storm.
* Minor audio issues have been fixed.

## Reverse Move Fix Improvements

* Doing reverse move commands in quick succession will no longer prevent the reverse move fix from taking place.
* Changes have been made to reduce the likelihood of a desync occurring.

## R24p Changelog

### Balance Changes

* Shock Trooper Plasma Disc Launcher upgrade cost increased from $1000 to $1500. Upgrade research time increased from 30s to 45s.
* Storm Columns no longer one shots non ceramic armour Firehawks.
* Ravager gun armor increased by 25%.
* Grenadier damage increased by 10%, projectile speed increased by 5%.
* MARV grenade hardpoint damage increased by 10%.

### Bug Fixes

* Fixed an issue where many objects had missing death sounds.

### Reverse Move Fix Improvements

* Units that stop before receiving a move command followed by a reverse move now properly detect reverse bugs.
* Bugged units will stop upon reaching their leader instead of continuing to chase.
* Added a new false-positive detector that prevents units from being flagged for reverse-move bugs when reversing in their current movement direction.
* Units that attack before reverse-moving will no longer be incorrectly flagged as bugging if given another reverse command.
* Fixed an issue where units pending a fix were delayed by units stuck in turn events.
* Fixed units now move 5% faster after correction.
* Improved detection parameters for:

  * Stealth Tank
  * Shatterer
  * APC
  * Pitbull
* Cleaned up group ID tables and improved desync handling.

## R24m Changelog

* Fixed a desync caused by players who played games and then switched to Observer/Commentator.
* Unit anchor assignment improvements. Now checks for a nearby unit in the same group and if none is found, selects a random unit from that group. This prevents units moving towards enemy units if situated at the back of a group.
* Fixed an issue where units that never reverse bugged were incorrectly detected as such.
* Small group selections are no longer aggressively canceled by the reverse move fix.
* Other small tweaks and optimizations have been made to the reverse move workaround.

## R24k Changelog

* Fixed a desync caused by players switching to maps with a different player count than previously.
* Fixed an issue causing some units such as the GDI Predator Tank to not receive reverse bug fixes on certain maps.

## R24j Changelog

* Fixed a desync caused by players switching to maps with a different player count than previously.
* Fixed an issue in R24 causing harvesters to sometimes follow other units on the map.

## R24i Changelog

* Fixed an issue causing single unit selections to stop moving.
* Fixed another desync caused by Carryalls leaving the map, resulting in cleanup never happening.
* Fixed an R24 issue which resulted in Dozer Blade Scorpion Tanks having no immunity to mine damage.
* Crane cost has been increased from 1300$ to 1500$.
* Prodigy Area Mind Control max leash range increased from 300 to 350.
* APCs, Raider Buggies, Gunwalkers and Pitbulls have been optimized further for the reverse move fix.
* Fixed Reaper-17 Stormrider taxiing locomotor.

## R24h Changelog

* Desyncs have finally been fixed. Tested with 8 players to verify the fix.
* Addressed an issue causing units to behave erratically when reverse moved while standing still.

## R24g Changelog

* Fixed a desync issue caused by Engineer capturing, epic unit garrisoning.
* Fixed a desync issue caused by garrisoning the Eradicator Hexapod with a Mastermind/Prodigy.

## R24f Changelog

* Fixed an issue causing Sniper Teams and Mutant Marauders to be deleted straight away.
* Fixed an issue causing unit groups leaking if a unit recently came out of a War Factory or barracks.
* Fixed an issue causing unit groups to occasionally not be deleted if destroyed whilst reverse moving.
* Selected unit tables now get deleted from memory if a players unit selection count is 0.
* General cleanup and optimizations.
* The installer now properly ensures old patches files are cleaned up and that the game closes properly before installation.

## R24e Changelog

* Fixed a desync issue caused by squad based infantry not properly cleaning up after being destroyed.
* Improved reverse move behavior: units that hadn’t attempted to move after the last unit in the group is checked will now function correctly.
* Fixed an issue where reverse move groups did not clear properly when issuing a new reverse move command to a group already reversing.
* Units affected by the reverse move bug will now correctly stop in place if all units in the group are impacted.
* General cleanup and optimizations.
* The MARV no longer will exhibit strange turn behaviour.

## R24d Changelog

* Fixed a desync issue caused a typo made in R24c.

## R24c Changelog

* Fixed a desync issue caused by the MCV and Rig ReplaceSelf code deleting the unit before Lua can clean up.
* Fixed an issue causing Harvesters to attempt reverse bug detection while waiting to dock, caused by an uninitialized table.
* Added additional safety checks for unit anchors to ensure a nil value can never be used as a candidate (likely desync or crash cause).
* Additional clean up done to the reverse move script.

## R24b Changelog

* Units that are not moving or Harvesters that are docking will no longer attempt reverse bug detection.
* Seeker reverse bug detection sensitivity increased.
* The Fuel Depot on the map “Discovery” now explodes for 9000 grenade damage.
* Target Adjustments for AI usage of Stasis shield / Temporal Wormhole, Shockwave & Orbital Strike.
* The bridges now work properly on the “Arctic Circle”.
* The maps “Tournament Island II” and “Islands Temple” have been moved from the Legacy map pack to the 1vs1 map pack.
* Script date set in Command Post to prevent one player having a different version of the file, triggering a desync.

## R24 Changelog

* Reverse move bugging is now detected, affected units will automatically path toward another unit in the group. A modest speed boost is applied to affected units for 1.5s as they are being fixed.
* Stormriders now deal 25% additional damage against Mechapedes.
* Prodigy AOE Mind Control max cast range has been reduced from 400 to 300.
* Drone Ships can now crush Motherships again, formation preview fixed (R23 issue).
* Kane Edition Stormriders now show the correct damaged skin.
* An exploit involving the EMP Control Center has been fixed.
* Temporal Wormhole fire rate reduction reduced from 50% to 40%.
* Improvements have been implemented to enhance overall game stability and minimize the risk of crashes.
* Unit abilities and Support Powers for Skirmish AI that haven't been implemented since Tiberium Wars have been added for AI use.
* Titan geometry has been reduced slightly to fix a repeating error.

# R23x Changelog
* Mammoth Tank rockets now deal 300 damage vs all targets.
* Laser Scorpion Tanks now deal 10% less damage against Scorpion Tanks.
* Signature generator ability duration increased from 20s to 60s, cooldown increased from 1s to 60s. false positives doubled, radius doubled.
* Nod/BH/MoK Rocket Squad decoys no longer deal full damage sometimes.
* Temporal Wormhole duration reduced from 30s to 25s.
* Mechapede target priorities reverted to vanilla.
* Cannon damage taken by Ravagers reduced by 50%, Gun damage taken increased by 50%.
* Ravagers can no longer use Tiberium Agitation on other Ravagers.
* Ravager Tiberium Agitation damage vs Reaper Tripods, Devourer Tanks reduced by 50%.
* T59 Shock Trooper speed decreased by 15% 76.5 -> 65.
* Infestation hive hp increased by 50% 1000 -> 1500.
* Stasis Shield no longer tints phased units for a longer than expected duration.
* A new map made by UnderworldFox “Tournament Eclipse” has been added to the 1v1 map pack.
* Ranked support added for when Shatabrick returns.


# R23g Changelog
* Tiberium type detection while harvesting has been improved significantly. [Video Link](https://youtu.be/sA016u1djmI)  
* Ceramic Armor Hammerheads no longer show an extra model while dying.
* Nod factions Commando target selection changed to match the GDI Commando.
* Husks now play a notification to the owner of the player whose husk has been captured.
* An exploit resulting in Tiberium Crystals being harvestable indefinitely without depleting value has been fixed.

# R23f Changelog
* Husks no longer will play the sound “unit lost” when captured.
* Avatars and Purifiers will no longer become uncapturable for enemies.
* Cyborgs no longer take Tiberium exposure from Blue Tiberium.
* The map Dried Strait will no longer crash (applies to new R23f downloads only).

# R23e Changelog
* A crash caused by capturing husks has been fixed. [Video Link](https://youtu.be/fg4lEkjFOwI)
* A crash caused by garrisoning Hammerheads and Behemoths has been fixed.
* Husks will no longer exhibit a bug where they appear uncapturable.

# R23d Changelog
* Locomotors are no longer vanilla locomotors (R23 issue).

# R23c Changelog
* Zone Raiders can now kill friendly husks.
* Flame pilot fx is no longer visible on stealthed avatars.
* A mod specific bug related to Mechapedes being unaffected by the Rage Generator has been fixed.
* Geometry from the multiplayer beacon has been removed.
* Mechapede stealth detection range increased from 100 to 125.
* Redeemer Tiberium Trooper damage vs structures, husks increased from 100 to 144 per shot. Damage vs husks increased a further 250%.
* A bug, exploit involving GDI faction refineries has been fixed. [Video Link](https://www.youtube.com/watch?v=HRStmMIen38)
* Shard Photon Cannon damage scaler vs infantry increased from 50% to 75%.
* More unnecessary code removed.
* Nod Avatar stealth detection spotlight now displays properly.

# R23b Changelog
* A desync caused by garrisoning Rocket Squads into the Redeemer has been fixed.
* Players can no longer force fire an object to permanently deploy Specter Artillery and Juggernauts.
* Forcefields will no longer visually disappear at the edge of the screen.
* The maps Sands of Time, Bluezone Rampage, Bordertown Showdown have been fixed in this version.

# R23a Changelog
* The game should no longer exhibit frame drops whilst selecting Juggernauts, Specter Artillery or Beam Cannons, performance improved substantially compared to any version of Kane’s Wrath.
* Juggernauts, really damaged Specters now stealth again with Disruption Towers, Vertigo Disruption Pods.
* Stealth Tanks and Specter artillery can now be stealthed using the Cloaking Field support power (useful for when really damaged).
* The maps Wicked Ways, Bluezone Rampage, Bordertown Showdown, Desolated Resistance and Sands of Time have been updated by DesolatorTrooper.

# R23 Release Changelog

## General Changes

* Crane cost reduced from 1500$ to 1300$.
* Tweaks made to harvesters to increase health bar size have been made.
* Repair drone speed reduced from 100 to 75 (as it was in vanilla).
* Outpost unpack duration decreased from 20s to 15s. Outpost speed increased by 10%.
* EVA commands for all infantry squads should work properly now.
* Unwanted AI code removed from all missile and rocket squads.
* Tweaks made to reduce the chance of desyncs occurring vs AI skirmish online.
* Harvester locomotor turn radius increased from 15 to 25.
* A shader provided by theHostileNegotiator to restore Tiberium Wars muzzle flash fx and Scrin plasma disc launcher fx has been included.
* New maps made by DesolatorTrooper have been added:
    * **1vs1 Maps**
        * Deadweight
        * Wicked Ways
        * Sands of time
    * **2vs2 Maps**
        * BlueZone Rampage
        * Permafrost
    * **3v3/4v4 Maps**
        * Bordertown Showdown
        * Bordertown Beatdown Redux
        * Desolated Resistance
* The maps “Southland Shores”, “Purification Point”, “Maverick”, “Hell Bastion” and “Jade Gauntlet” have been updated by Aquatech.

## GDI

* Fixed shatterers being unable to kill allied husks.
* Fixed Juggernauts and Behemoths randomly un-deploying while using force fire.
* Increased the cooldown of Adaptive Armour from 10s to 15s so that players may have the opportunity to EMP enemy units once the effect wears off.
* The MARV now benefits from AP Ammo, increasing attack damage from 35 to 43 per shot (a 25% increase). [Video Link](https://youtu.be/FIiviegDRvI)
* MARV grenade launcher damage vs structures increased by 25%.
* The MARV Zone Trooper turret while railgun accelerated and grenadier turret now rotate towards the enemy whilst engaged.
* MARV sniper range increased from 450 to 470, reload time reduced by 10%.
* Railgun Accelerated Guardian Cannons no longer deal bonus damage on top of the RoF bonus.
* Titans now play the predator railgun attack sound while using railgun accelerators (R22 issue).
* The MARV now turns smoothly like in vanilla.

## Nod

* The damage dealt to husks from the Tiberium Trooper Redeemer hardpoint has been increased from 75 to 100.
* Tiberium Trooper damage against structures increased from 20 to 25 (25% increase).
* Fixed Specter Artillery randomly un-deploying while using force fire. [Video Link](https://youtu.be/_1s-9OmdYQE)
* Reckoners, after given an attack command will now reacquire targets if the target moves out of range.
* Tiberium Trooper Redeemer hardpoint damage to structures increased from 75 to 100.
* The Redeemer now benefits from Charged Particle Beam and Super Charged Particle Beam upgrade, dealing 80 damage per shot. The Super Charged Particle Beam also benefits from a 25% bonus against vehicles. [Video Link](https://youtu.be/h2K14Hf8g44)
* Redeemer rocket garrison damage against vehicles and structures increased by 35%.
* CRUSH damage now applies normally to Cyborg infantry.
* The Specter Artillery should no longer un-deploy after firing once using its bombard beacon special ability.

## Scrin

* Cultist capture range reduced from 250 to 235 (6% reduction).
* Players can no longer abuse an exploit to get multiple Cultist mind controls from a singular squad.
* Infestation hive hp increased by 60%, rocket armor doubled, survivability against gun damage decreased by 50% compared to the pre hp buff.
* Infestation hive cost increased from 800$ to 1000$.
* Infestation hive weapons now activate when any unit enters a Tiberium field.
* Infestation hives can no longer be sold but spawn a buzzer when destroyed.
* The Eradicator Hexapod attack animation will only play while using its main weapon.
* Shock Trooper speed increased by 10% (Advanced Articulators unaffected).
* Ravager speed increased by 10% (Advanced Articulators unaffected).
* Mastermind/Prodigy garrisons now scale for a cooldown reduction.
    * 1 Mastermind provides a 30s cooldown.
    * 2 Masterminds provides a 17s cooldown.
    * 3 Masterminds provides a 10s cooldown.
    * [Video Link](https://youtu.be/1RI0LLSKfx8)

## Neutral

* Viceroid veterancy added.

### [Read R19-R25 patch notes here](https://docs.google.com/document/d/1LMfH_2jcBjOpHu4E0ZB7yAgqojlhO2nA55yLw-DXzMM/edit?tab=t.0)
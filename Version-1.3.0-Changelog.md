## Minecraft Version Compatibility

This release of Rocket Riders supports Minecraft Java Edition `1.21.10` and `1.21.11`, resolving major technical incompatibilities in recent versions of Minecraft.

Future releases will continue to support the latest version and previous ones where possible. Do not expect support for anything beyond unless otherwise indicated.

***Note:** Versions `1.21.10` and `1.21.11` have lighting issues that cause some harsh orange shading to appear in the arena. These are mitigated where possible, but only properly fixed if experimental features are supported. This is no longer an issue starting in `26.1`.*

## Sandbox Mode

Introducing Rocket Riders' newest game mode\! In **Sandbox Mode**, you receive the *Rocket-nomicon*, a special book that gives you access to every item in Rocket Riders (plus some new Sandbox-exclusive goodies)\! Play around to your heart's content with all the content Rocket Riders has to offer in a non-competitive sandbox setting. When you're done, just break the portals as usual to end the game. Think of it like a practice mode\!

- When this game mode is active, you can start the game even with only one player.  
- You can click the numbers next to each item in the Rocket-nomicon to choose how many you want to get at a time (typically 1, 2, 4, 8, or 64), where applicable.  
  - Try to avoid spam clicking as that may lead to being kicked by server rate limiters.  
- Hotbar Limit is disabled and Item Stacking is enabled in this game mode.  
- The game still ends when either portal breaks.  
- Match statistics are not counted in this game mode, and achievements cannot be gained either.  
- On CubeKrowd, Sandbox Mode is only available in the RR0 lobby for \[M\]+ and Perk players.

## Crusade Mode

We've introduced extra features and tweaks in this update to help Crusade Mode feel more polished and balanced overall.

### General Changes

- Completely redesigned the castle bases, courtesy of Stuffy\!  
- Added unbreakable pathways made from bedrock and reinforced deepslate to the top surface of each base. Also, the topmost glass layer regenerates over time.  
  - These changes should help prevent situations where players cannot leave their bases due to intense base damage.  
- Once damaged at least four times in rapid succession, Crystals now have a 3-second cooldown before they can take damage again. The length of this cooldown is reset to 3 seconds for every damage attempt while on cooldown. This resolves issues with missile explosion chaining that could wipe out a Crystal in under a second.  
- Knights now receive Geminis instead of Citadels, and Archers now receive Citadels instead of Geminis.  
  - This change is intended to provide Archers with a missile that is decent at dealing damage to enemy crystals following the above cooldown change.  
- Renamed Mage’s *Fire Wand* to *Spell Wand*.  
- The Mage kit now uses a bamboo fence gate for the yellow team rather than birch.  
- Improved the formatting of chat messages for kit loadouts.  
- Made "Select Kit" signs have glowing text outlines for better readability.  
- Explosions now crack deepslate bricks in bases.  
- Crusade Mode now lists the per-kit items at the start of a round in CubeKrowd public lobbies.  
- The Crusade Mode kit you start with will now always be randomised until you manually choose your own kit.  
- The banners and knight shields for the *blue* team in Crusade Mode now use wind (*flow*) patterns instead of sun (*flower*) patterns.  
- End crystals will be fully removed and have some extra particle effects when they are destroyed.

### Mage Buff

Mages, notoriously the least powerful class, have finally gotten some love. As a Mage, you can now receive *Spell Books*, which allow you to select one of four spells to perform:

🔥 **Fire:** Shoots 3 small fireballs in quick succession, like a Blaze. Small fireballs do not explode, but they light players on fire, place fire, trigger vortices, and ignite TNT.

❤️ **Health:** Creates a stationary green sphere which heals yourself and any teammates that step inside it. It shrinks over time, lasting 10 seconds before disappearing.

💀 **Damage:** Creates a magic cloud that drifts towards enemies and hurts them. If it hits one enemy, it will ricochet towards another nearby enemy, allowing you to damage all players in a group without them all standing in one place.

🌀 **Wind:** Shoots 3 wind charges similarly to the Fire spell. Wind charges can be used to propel players into the void, or boost yourself high into the air. They also deflect projectiles and trigger vortices.

- While holding a *Spell Book*, right click to cycle between and select spells. These are selected per *Spell Book* item (hence, they do not stack with each other).  
- The next time you right click while holding your *Spell Wand*, you will consume the *Spell Book* and cast its spell.  
- If you have multiple *Spell Books* saved up, you can run each of them in sequence to perform combos\! The order spells run in depends on their placement in your inventory, just like arrows in a bow.  
- The *Spell Book* has replaced Fireballs in the Mage loadout as a result of this change.

## General Gameplay

- The item timer is now shown in the XP bar when you are in a game.  
- Pierce Prevention no longer prevents placing missiles at all inside of portals. It now allows missiles to be placed but keeps the portal blocks intact.  
- Players cannot mine portals anymore.  
- Players can now destroy items by placing them into their crafting slots. This should help with game modes like Powerups where you have many items and nothing to do with them so they clog up your hotbar.  
  - This was previously a way to duplicate items and/or evade the hotbar limit, which has now (conveniently) been made impossible.  
  - Main weapons (e.g. Shooting Saber) **cannot** be deleted this way. Attempting to do so will restore the item in your cursor.  
  - Players are notified that this feature exists via in-game tips.  
  - Nothing can be placed in crafting slots before the game starts, either.  
- The maximum height for deploying missiles and utilities has been lowered from Y=175 to Y=160.  
  - The criteria for the “A Whole New World” achievement have been adjusted accordingly (you must now ride a missile with a teammate at or above Y=145, previously Y=160).  
  - Messaging regarding spawning missiles and utilities “too close to the roof” has been changed to say “too high.”  
- The minimum height for missiles and utilities to deploy has been raised from Y=10 to Y=20.  
- The minimum height for players, projectiles, and TNT to die in the void has been raised from Y=-20 to Y=0 in all modes but Capture the Flag Mode.  
- Replaced Sharpness enchantments on all weapons with equivalent attribute-based damage increases, indicated in item tooltips.  
  - This was prompted by an apparently intentional change in Minecraft 1.21 where Sharpness increases arrow damage when applied to bows (see [MC-272906](https://mojira.dev/MC-272906)).  
- Nether portals no longer kill players in the vanilla map (instead, portal travel is disabled via gamerules).  
- You will now take damage while standing inside a portal with the Hole In One decoration enabled.  
- All utilities (including ICBMs, Nova Rockets, and Vortices) now can never blow up your own portal, and cannot blow up an enemy portal unless the Snipe Portals game rule is enabled.  
- The number of TNT explosions that can occur in the same tick has been limited to 25\. (This should not have any noticeable effect on gameplay unless the Instant TNT modifier is on.)  
- The Sonar modifier now gives you the darkness effect rather than removing night vision. Spectators can see normally. This significantly increases the difficulty of playing with the modifier enabled but looks more deliberate and is required due to the fix for the 1.21.10 lighting issues.  
- There is now a 0.5 second cooldown before you can use projectile items after respawning. This should prevent accidentally throwing projectiles for those with slower reaction times to dying.  
- Explosions can no longer break portals after the 5-second tie window. This is so that the portals always visually demonstrate who won after a match has ended.  
- Snowball-like projectiles will now break after 3 seconds without deploying (which previously happened if they got stuck in water/lava without a deployment condition).  
- The spruce or birch trapdoor on Citadel missiles is now warped or bamboo wood instead, matching the respective wood type that each team uses in other places.  
  - Pale Oak wood is used in Chase mode, matching the white coloration for that game mode.  
- The elytra that the winners of matches get during the celebration phase is now called “Celebratory Elytra” rather than just “Elytra”.  
- Adjusted the design of the “Spikes” top base detail to fix some asymmetry and holes.  
- The Clutter Collection zone has been reduced to allow for explosions within 5 blocks of a base. Previously it was only 1 block, so most missiles could not explode at all.  
- Nerfed Hestia.

## Other Game Modes

### Powerups Mode

- Blowing up a crystal on the Powerups Platform now makes a super powerful explosion that hurts **all** players within range, not just enemies.  
- Players are now notified whenever the Crystal Crafter is activated/deactivated at their base.  
- Tipped arrows now have the same potion colors as in vanilla Minecraft, which are much easier to distinguish.  
- Tridents at 1 durability now break when they land rather than returning to the player’s inventory, where they could no longer be thrown.  
  - ***Note**: that this currently effectively reduces trident durability by 1\.*  
- The Slap Fish now shows an increased “Knockback“ modifier in its tooltip.

### Swap Mode

- Improved the visibility of action bar text.  
- Armor item name colors now correspond to actual armor color (dark/light blue/yellow).  
- Cluster Fireballs now split based on their motion direction, not just along the Z axis. Offshoots also spread out slightly, rather than all following the exact same path.  
- Cluster Fireballs are now visually distinct from regular fireballs once placed, showing a blaze powder icon rather than a fire charge.

### Capture the Flag Mode

- Flag carriers will display a flag icon next to their name in the tab list, matching the color of the flag they are carrying.  
- Flag carriers now receive the glowing effect once again in addition to particle beams.  
  - The glowing effect will blink slowly if the Sonar modifier is enabled, differentiating them from all the other glowing players.  
- The visibility of particle beams that appear above flag carriers has been improved.  
- Reduced strength and resistance for flag carriers in Capture the Flag Mode from infinite to 20 seconds, and made those effects have visible particles/HUD icons.  
- Redesigned the scoreboard sidebar for Flag Count in Capture the Flag Mode.  
- The Hardcore modifier can now be used in Capture The Flag Mode.  
  - ***Note**: The flags currently sit on end stone overhangs, but we may move them back by 1 block in the future instead.*

### Chase Mode

- The white glass portion of the home base in Chase Mode now regenerates over time, exactly like the endstone in Capture the Flag Mode. This should make the mode more playable during long matches.  
- The player in the lead will display a checkered flag next to their name in the tab list.  
- The player in the lead will now receive the glowing effect.  
  - The glowing effect will blink slowly if the Sonar modifier is enabled, differentiating them from all the other glowing players.  
- End crystals will now explode when hit by nova rockets.  
- Chase blocks now break earlier when directly colliding with a missile, making it less likely for certain missiles to get stuck mid-flight.  
- The pre-game queue area now lets you parkour on the floating blocks. Falling off after jumping onto one of the blocks will return you to the base rather than making you leave the team.  
- The underside of the lobby as seen from the pre-game queue, the bridges leading up the team join pads, and the join pad roofs all now look red in this game mode.  
- White missiles now use pale oak wood instead of birch wood.  
- You can now toggle any utility in Chase Mode. If arrows are disabled, then arrow chase blocks will not spawn. If all non-arrow utilities are disabled, then utility chase blocks will not spawn.  
- The colors of the names of missiles and utilities in Chase Mode will now match your individual player color.  
- Reworded the description of Chase Mode. It now refers to the “yellow base” as the “finishing base”, and refers to the “Finish Flag” as the “checkered flag”.

### 1v1 Duel Mode

- Removed the ELO system. We do not have the time or motivation to fix the technical issues with ranks and XP for 1v1 Duel mode, so we have decided to disable the feature in all server modes for the foreseeable future. We may either fix or completely remove the feature in a future release.  
- Added a “draw” state for when both portals break during the same tick.

## Utilities

### Canopies

- The distance to the canopy that a nova rocket causes it to “poof“ (instantly kill enemy occupants and destroy itself) has been tweaked and is slightly larger overall.  
- Canopy poofing is now based on whether there are enemies on the canopy, not based on the origin team of the canopy itself.  
- Canopy poofs have improved visual effects.  
- Canopies force you to sit in the middle rather than applying several attribute modifiers and constantly teleporting you.  
- Canopies now always make a teleport sound effect upon deployment.  
- Canopy items can now stack up to 64 per slot if the Item Stacking game rule is enabled.  
- The item use cooldown for canopies has been increased to 2 seconds. This should help to balance them in Crusade Mode but we are open to feedback.  
- While sitting on a canopy, you can no longer break blocks, deploy missiles, or place fireballs or obsidian shields.  
- Canopy banners now require air blocks in order to be placed.

### Vortices

- Vortices are now extra sensitive: they explode upon contact with *any* throwable/shootable projectile\! This list now includes the following:  
  - Snowballs (for shield)  
  - Ender pearls (for canopy)  
  - Dragon fireballs (for obsidian shield)  
  - Fireballs (for normal/cluster fireball)  
  - Potions (for splash and lava splash)  
  - Small fireballs (for mage fire spell)  
  - Wind charges (for mage wind spell)  
  - Eggs (for ICBM, **not** vortex)  
  - Honeycombs (for stinging shield)  
  - Firework rockets (for nova rocket)  
  - Tridents  
- When multiple vortices are spawned in the same block, the added ones orbit around the central vortex rather than appearing to stack awkwardly.  
- There can now only be up to 6 in a single block.  
- When multiple vortices are chasing the player, they will not slowly merge into the same position, instead they will bump into each other and chase as a pack.  
- They will attempt to separate when settling if there are multiple close together while chasing a player, rather than settling in the same block.  
- When stacked vortices are triggered, all of them will explode at once under all circumstances.  
- Changed the vortex projectile item from an egg to an ender eye so it can be better distinguished from ICBM eggs.  
  - This is a purely visual change, not behavioral. They are still thrown and deployed in the same way.  
- Added new vortex entity animations.  
- Feathered vortices now produce a cloud of feathers when they explode.  
- If the Impact Utilities game rule is on, any vortex has a 1% chance to spawn as a feathered vortex. However, under this game rule it is purely visual and not behavioral. If the game rule is off, then the “landmine” form will have a chance of spawning when a vortex is thrown at the ground, as before.  
- If the Impact Utilities game rule is on, a vortex that is thrown onto a block will still wait out its full deployment duration, effectively waiting for around 1 second if thrown directly onto the ground.  
- Vortices will now move to the block above or below if hitting a block directly in front of a missile. This is a small change to slightly nerf direct vortex projectile hits.  
  - The vortex will also do a second readjustment after it is done waiting to deploy, to further reduce the risk of blowing up from hitting the front of a moving missile.  
- Vortices can now be deployed in water and will no longer instantly explode if water flows onto them.  
- Vortex items can now stack up to 64 per slot if the Item Stacking game rule is enabled.

### Shields

- Shield items can now stack up to 64 per slot if the Item Stacking game rule is enabled.  
- Shields break if their thrower is on a canopy and it lands too close to them while Impact Utilities is enabled. This is intended to prevent players from getting around their canopy decaying.  
  - ***Note**: You can still use Obsidian Shields to do this.*

### Obsidian Shields

- Obsidian shield projectiles can now be deflected by punching them while they are in motion.  
- Obsidian shields also no longer use normal fireball entities for player click detection; instead, it’s only the dragon fireball.  
- Obsidian shields only destroy their own blocks when broken. They will still *replace* any blocks, but just delete the crying obsidian and glass panes once it is fully broken.  
  - They will also not break blocks that still belong to other alive obsidian shields around them when they die, and will avoid breaking nearby obsidian shields' centres when they are placed.  
- The glass pane border blocks of obsidian shields now get placed in a more consistent and aesthetically pleasing way.

### Stinging Shields

- Changed stinging shield items from honey bottles to honeycombs, and stinging shield projectiles from honey blocks to honeycombs also.  
- Stinging shields can now be deployed like normal shields (by throwing, not drinking a honey bottle and praying that it goes where you want it to).  
- The maximum number of bees in the arena has been limited to 30\.  
- The thrower of a stinging shield now gets kill credit if one of their bees kills an enemy player.  
- Stinging shield items can now stack up to 64 per slot if the Item Stacking game rule is enabled.  
- Canopies, shields, obsidian shields, and stinging shields will now release bees from bee nests when breaking them, rather than just overwriting the block.

### Nova Rockets

- Nova rockets will explode rather than break when shot near flags and your own spawnpoint.  
- Nova rockets can now explode chase crystals in Chase Mode.

### Splashes

- Splashes can now be used to break portals when the Snipe Portals game rule is enabled.  
- Splash and lava splash bottles will no longer place fluid through the corners of solid blocks, and will avoid creating a single block of flowing water that disappears immediately.  
- Splash and lava splash items can now stack up to 64 per slot if the Item Stacking game rule is enabled.

### Arrows

- Arrows are now droppable in most game modes for parity with CubeKrowd Missile Wars.  
  - ***Note**: In Crusade Mode, only Archers can pick up arrows.*  
- Arrows now add to any item stack you already have upon give/pickup. The off-hand slot is still prioritised but no longer mandatory.  
- Tipped arrows now show their effect’s duration in the item’s tooltip.  
- Intangible arrows (such as those shot from Infinity Sabers) now disappear when they land.

### ICBMs

- Added a 0.5 second cooldown for throwing ICBMs.  
  - This change has been made to prevent spamming ICBMs. Their intended playstyle was to be thrown sparingly and strategically, and this is now the only way to do it.  
- In Crusade Mode, ICBMs’ lifetimes are reduced by 0.5 seconds (previously 1.5, now 1). This is to prevent Knights from easily retaining control of the central platform by throwing long-range ICBMs at incoming enemies.  
- ICBM items can now stack up to 64 per slot if the Item Stacking game rule is enabled.

## Modification Room

- Added new game rules\!  
  - **TNT Cannoning**: If disabled, TNT will have its maximum speed capped to prevent cannoning.  
  - **Impact Utilities**: If enabled, utilities will spawn upon colliding with blocks.  
    - A special case has been made for Canopy ender pearls, which will instead spawn smaller “Mini Canopies” upon colliding with blocks.  
    - This is enabled by default on CubeKrowd public lobbies.  
- Added new modifiers\!  
  - **Punchable TNT**: Primed TNT can be punched forwards.  
  - **Unstable TNT**: Breaking TNT blocks makes them immediately ignite.  
  - **Instant TNT**: All TNT explodes instantly.  
    - This modifier is incompatible with the Punchable TNT modifier for obvious reasons.  
  - **Hobbits**: All players are 2/3 their regular size, allowing them to sneak under 1-block tall gaps.  
  - **Long Arms**: All players have double their normal reach distance.  
- Renamed the “Chaos” modifier to “Special Treatment”, which more accurately describes what the modifier does (gives you Special missiles in all modes).  
- Moved the “Restore Global Defaults”, “Restore Default Game Rules”, and “Repeat Settings” signs to make way for the new game rules.  
- Added an “Edit Settings” sign above the Modification Room that can be clicked to access settings after they have been confirmed. This only works if no players have been on a team for the past 10 seconds. Once clicked, any active match is ended and the Modification Room reopens.  
- Spruced up (or, should we say, put a *cherry* on top of) the old “Confirm Settings” sign in the Modification Room: it now reads “Start Game” in purple outlined text on a cherry sign. This should make it stand out a bit better and be more intuitive for players using the Modification Room.  
- Added a fancy arrow pointing animation to direct players into the Modification Room. This replaces the old dust particle-based purple arrow effect, which should help improve performance and visual clarity.  
- Made the user interface more intuitive for trying to modify Item Delay when that setting is locked by a certain game mode.  
- The “Daytime” sign is now called “Time of Day” and shows a 12-hour clock time to represent the time of day, rather than the more technical “ticks” value (which was meaningless to most players).  
- Added brand new dialogs for adjusting Item Delay and Time of Day settings.  
- You can now cycle backwards on the Modifier, Game Mode, Repeat Settings, and Base Details signs by crouching and right-clicking with an empty hand.  
- Recolored some text in the Modification Room for better chat consistency.  
- The Modification Room now uses a depth illusion when closed.  
  - If experimental features are disabled, it uses black stained glass instead of tinted glass, to fix a lighting issue.  
- Renamed the “Ties/Sudden Death” game rule to “Tiebreakers”.  
- The look of floating text in the Modification Room has been changed, and the missile toggling signs are now on color-coded concrete blocks instead of smooth stone.  
- The missile and utility signs in the modification room have been moved back by 2 blocks to make the space feel less cramped.  
- Portal Details (such as End Stone Cover, Hole In One, etc.) are now available in Crusade mode.  
- A glass castle is now shown in the base customizer when Crusade Mode is selected, rather than emptiness.

## Lobby

- Parkour Controls in the vanilla map are now properly clickable. Previous instructions and functionality for dropping/off-handing these items have been removed.  
- The green particle cluster used for Spectators to return to the Lobby has been increased in size (both visually and functionally). It should be more obvious from afar and easier to use.  
- Spectators now see action bar messages for how to stop spectating.  
  Spectators are now put into an invisible box above the pre-game queue area before a game starts, rather than put directly into the arena.  
- Added clickable Zeronia player heads to the front of the lobby so you can easily join our Discord server and follow our other socials for future project updates.  
- DorkOrc and Stuffy are now credited in the lobby.  
- Replaced birch planks with bamboo planks.  
- Replaced barriers above the closed Modification Room with tinted glass.  
- Removed clouds from the parkour area. *(Experimental)*  
- The pre-game queue area now updates whenever a modifier or game mode is changed in the modification room, not just when settings are confirmed.  
- The lobby parkour has been moved.  
- The lobby parkour leader board now has a suitable message rather than question marks when no player has finished the course yet.  
- Welcome titles and a chat message are now shown whenever you join a Rocket Riders world/lobby/realm, rather than only the first time you join. They also indicate the current release number.  
- Renamed the “Quit to Start” parkour control item to “Return to Start”.  
- Replaced the Navigation Book item with a green knowledge book, along with updating and reformatting its contents.  
- The look of the text and item in the Missile Display Area has been changed slightly.  
- If a match is ending and there is no one left in the arena, the match will immediately end rather than waiting the full ending duration.  
- The boss bar during the pre-game waiting phase is now worded better in general and automatically indicates how many more of each team there needs to be.  
- The color of lobby player names is now gray instead of green.  
- Removed the small portal from the pre-game queue area during Crusade Mode, as it is not present at the start of a match.  
- Added team banners and crystal beam particles to the pre-game queue area during Crusade Mode.

## Audiovisual and Formatting

- Added armor trims to spruce up the game’s visuals and help distinguish teams for better accessibility.  
  - ***Note**: Armor trims are not present in Chase Mode, but they are also less necessary there since it is a free-for-all game mode.*  
- Removed the enchantment glint from armor to help increase its visibility.  
- Removed armor equipping sounds.  
- Improved the formatting of the “The game is ready to play\!” message.  
- Chat messages relating to Blue players now consistently use dark aqua rather than aqua as the alternate color.  
- Chat messages for trying to leave the game now use a team’s accent color instead of its main color.  
- Made text colors more consistent for all achievements and their respective categories.  
- Achievements have been reconfigured to display their progress in the advancements interface (where applicable).  
- Rephrased achievement descriptions for clarity and consistency.  
- Items with different durabilities to their vanilla counterparts now have durability bars that accurately reflect how damaged they are.  
- Added some new random splash messages.  
- Rewrote in-game tips for clarity and pertinence to each game mode.  
- The tutorial messages have been tweaked for improved clarity.  
- Players are now only told to check their advancements menu for fun challenges upon joining a team for the very first time.  
- Projectiles that impact something earlier than their deployment or fail to deploy now provide visual and audio feedback that they have broken rather than just disappearing.  
- Messages for failing to join teams have been reformatted and made more comprehensive.  
- Players now see title warning messages for trying to enter join pads before game settings are confirmed.  
- Yellow team is now sorted immediately under the blue team in the tablist, rather than being below lobby players.  
- Spacing in the tooltips of items with enchantments has been improved.  
- Italics have been removed from more item tooltips.  
- Renamed “Just Give Me That Flag Already” achievement to “Just Give Me That L Already”. This makes it clear that it has nothing to do with flags in Capture the Flag mode, but instead Flags of Shameful Loss, which are awarded upon losing a match.  
- Renamed the “Sudden Death” phase to “Tiebreaker”.  
- Added feedback for one portal breaking with Double Portals modifier.  
- Error messages from trying to place a missile, fireball, cluster fireball, or obsidian shield in an invalid location will now show the error in your action bar rather than in your chat.  
- Some error messages have been reworded.  
- Chat messages in Crusade Mode previously used the “our“ pronoun despite there possibly only being one player on a team. They now use “your“ instead.  
- All instances of the word “Gamemode“ has been changed to “Game Mode”.  
- Updated the descriptions of some achievements and other text that referred to the “game“ instead of the “match“.

## Performance

### Arena Clear Overhaul

Brute force chunk clearing is now used to reset the arena. This should account for water/lava flowing anywhere in the world, and any other issues that the previous system was not always able to catch.

Due to this, arena clearing starts immediately when a round ends and resets each chunk gradually over about 20 seconds. Normally it can clear the important parts of the arena quickly enough for this to not delay anything between rounds. However, in 1v1 Duel Mode there is now a short amount of time where the players are moved to the lobby while the central part of the arena is reset, and the rest of the arena is reset during the next round.

### Other Improvements

- Entities are now killed upon players returning to the lobby in order to improve performance. Previously, they would be killed upon confirming a new game’s settings.  
- Enabling or disabling the Molerat modifier no longer causes a major lag spike.  
- Lots of internal datapack performance optimizations should further reduce MSPT.

## Multiverse/MyWorlds Compatibility

**Rocket Riders now supports Multiverse/MyWorlds\!** This means you can add Rocket Riders into a multiworld server and it will cooperate as seamlessly as possible with other worlds on the server. However, there are some important disclaimers if you wish to use this feature:

- **You must select Rocket Riders as the primary server world in order for the game to work.** Multiverse/MyWorlds disables datapacks from any other worlds besides the primary world, so Rocket Riders has to be set as such.  
- **Your inventory from another world may be deleted by joining or kept after leaving Rocket Riders.** Only a supplemental plugin to Multiverse or MyWorlds could adequately resolve this concern, and it is neither our aim nor responsibility to try to replicate this behavior with datapacks. For the time being, we **strongly recommend** that you avoid using Rocket Riders in combination with survival servers or any other situations where you care about keeping your inventory.

## CubeKrowd

- Players can now obtain in-game achievements in the RR0 lobby on CubeKrowd (`/rr0`)\! These achievements have been available in the base game for a while but were not accessible on CubeKrowd until now. Happy achievement hunting\!  
  - ***Note:** You must be \[M\]+ or a Perk player in order to join the RR0 lobby on CubeKrowd.*  
  - Your achievement progress will persist across server updates/reboots.  
- Server Mode now uses a new voting system where the chance of a mode winning is directly proportional to the number of votes for it. If no players have voted, then a random mode is selected. The previous “priority” system has been removed.  
- Reformatted and recolored messages related to voting server mode on CubeKrowd.  
- The voting period on CK now requires at least two players to be present for 30 seconds.   
- If all but one player leaves the lobby after a vote has concluded, the game will be cancelled and a new vote will start once there are at least two players in the lobby.  
- Running `/spectate` as a spectator on CubeKrowd now makes you stop spectating.

## Player Settings

Players can now customize their experience through a new Settings page in the Navigation Book\! These can also be accessed through a new “Rocket Riders” button in the pause menu.

The following settings are available:

- **Show Tips**: Toggle whether in-game tips are visible in chat.  
  - This means you can now disable tips inside RR lobbies on CubeKrowd. Gone are the days of relentless tip spam\!  
- **Show Parkour Instructions:** Toggle whether instructions are sent in chat for beginning the parkour course.  
  - Unavailable on CubeKrowd since they use a custom parkour implementation.  
- **Particles**: Toggle whether custom particles are visible.  
  - *Only* affects particles which are created by Rocket Riders gameplay elements. This does not affect natural particle effects from vanilla gameplay; for these, you need to disable particles in your client settings.  
  - This *does not* include the green particle cloud for Spectators.  
- **Auto-Fill Hotbar**: Toggle whether items in your inventory automatically get swapped with empty hotbar slots (off by default).  
- **Default Spell Book**: Choose what spell you will receive each time a spell book is given out in Crusade Mode.  
- **Starting Crusade Kit**: Choose what kit you will start as in Crusade Mode.  
- **Reset Achievements**: Reset all achievement progress.

These unfortunately cannot be synchronized across different lobbies on CubeKrowd. We apologize for any inconvenience this causes\!

The book formatting tweaks involved in this change prompted us to remove in-game access to the abandoned Rocket Riders Wiki. Long live o7

## Operator Features

We have added some new features in this update so Rocket Riders server operators can take advantage of in-game statistics and configure unwanted features. More such features may be added upon request. Please let us know if there is anything you want us to add\!

- Scoreboard objectives `wins` and `losses` have been added to track all-time win/loss data per player.  
  - Wins/losses are tracked only after the Sudden Death waiting period has expired, if this gamerule is enabled for applicable game modes.  
  - Wins/losses are not tracked for Sandbox mode.  
  - Wins/losses are not tracked until the final round of 1v1 Duel Mode games.  
- Lock the Modification Room for any player not on the Developer team via the following command: `/function admin:lock_modification_room`  
  - This can be un-done via `/function admin:unlock_modification_room`  
- Disable random start/lose/win splash messages via the following command: `/function admin:disable_splash_messages`  
  - They can be re-enabled via `/function admin:enable_splash_messages`  
- Disable all game titles via the following command: `/function admin:disable_titles`  
  - This affects random start/lose/win splashes as well, regardless of the above setting.  
  - They can be re-enabled via `/function admin:enable_titles`  
- Disable all death messages via the following command: `/function admin:disable_death_messages`  
  - They can be re-enabled via `/function admin:enable_death_messages`  
- Team balancing can be disabled via the following command: `/function admin:disable_team_balancing`  
  - It can be re-enabled via `/function admin:enable_team_balancing`  
- Added an operator config `max_players`, replacing the old `PlayerCap` scoreboard objective.  
  - You can set it with: `/scoreboard players set $max_players config <number>`  
  - ***Note**: This is the maximum number of expected players on the server, and will be split in half between the two teams on all game modes other than Chase Mode.*  
  - On CubeKrowd voting lobbies this is implicitly set to 12 (6v6).  
  - On CubeKrowd RR0 lobbies this is implicitly set to 20 (10v10).  
  - On Realms this is implicitly set to 10\.

## Resource Packs

- All items now have consistent `custom_model_data` information. The intended identifying values for you to use are stored as `strings`.  
  - Index 0 is always `"rocketriders"`.  
  - Index 1 is the ID of the item – typically the item’s name in snake case, but prefixed with `missile/` or `surprise_missile/` for missiles (e.g. `"canopy"`, `"nova_rocket",` `"missile/rifter"`, etc.).  
  - Index 2 is either `"blue"`, `"yellow"`, `"custom"`, or `"white"`.  
    - `"custom"` is used in Chase Mode, where every player has a unique armor and item color. Use the index 0 `custom_model_data` color course to dynamically tint the item based on the player’s individual armor color.  
    - `"white"` is used for items in the Rocket-nomicon in Sandbox Mode.  
    - Some other unused values that exist internally are `"dark_red"`, `"red"`, and `"green"` but these cannot be seen during normal gameplay.  
- There additionally exists a color in the `colors` list that always matches the armor color for that player. This can be used to tint the item dynamically.  
  - ***Note**: This color does not update to be dark or light in Swap mode.*  
- For backwards compatibility reasons, items still have `floats` values 1 and 2 for blue (or custom) and yellow teams respectively. While this is more consistently applied to items now, this should be considered “deprecated“ in favor of the `strings` data, and will most likely be removed in a future release.

## Fixed Bugs

- After confirming settings with Crusade Mode enabled, obsidian spawnpoint decorations did not appear on bases until after a match started. The incomplete base design could be seen by spectators.  
- After confirming settings when 1v1 Duel Mode was the last played game mode, the game forgot which game mode was played last and sent a warning about force clearing the arena.  
- Force clearing the arena did not open up joinpads afterwards.  
- Trying to spawn a missile inside of an enemy Slasher from your own base provoked antigrief measures.  
  - ***Note:** Trying to spawn a missile inside of your own team's Slasher still provokes antigrief because of how much glass is in the missile. This is currently unfixable.*  
- Citadel missiles spawned one block too far forwards.  
- Blue Catapult missiles had an incorrect antigrief detection zone.  
- Trying to enable Lightning Speed Missiles in an incompatible game mode sent a grammatically incorrect message in chat.  
- Powerups Mode item RNG was inherently biased towards Special Missiles due to overlapping Tetris bag RNG systems (with only a handful of items enabled, this prevented receiving any other Powerups).  
- Chat messages from clicking on the Repeat Settings sign between games had inconsistent phrasing.  
- Arena clearing routines for previously played game modes could run in improper scenarios.  
- Some anti-duplication measures would occur unnecessarily in games where Item Stacking was enabled.  
- Players could stack items while Item Stacking was disabled and evade Hotbar Limit by keeping items in their cursor and/or crafting slots.  
- Obsidian Shields could fail to place fully in certain scenarios, leaving remnants in the arena.  
- ICBM explosions did not always blow up nearby Vortices.  
- The "A Whole New World" achievement ("Ride a missile with another teammate at or above Y=160") would not be granted if your teammate was too close to you.  
- Creepers spawned by the Explosive modifier could kill each other. (No more creepers are spawned at all now\!)  
- Explosions happened 1 tick later than intended with the Explosive and Clutter Collector modifiers enabled.  
- TNT that originated in the middle did no damage if it made it to a base with the Clutter Collector modifier enabled.  
- Lobby and in-game boss bars could briefly overlap for the first tick after a match started.  
- Crystals were pushable while affecting the Powerups Platform.  
- Credits armor stands advanced in their cycle if the server restarted while a game was running.  
- Canopy logs wouldn’t break if they were pushed by a double piston extender.  
- Title messages lingered upon leaving the game.  
- Spectators could earn Tutorial achievements for flying through the Lobby.  
- There was a mistake in the Duplex structure file.  
- Structure files were missing on Realms.  
- Players died immediately upon joining the world for the first time.  
- Players took fall damage upon respawn from leaving their base with the Rocket Residers modifier enabled.  
- Corner stairs were misaligned on either side of the middle platform in Crusade Mode.  
- The “You lowered a flag\!” title text in CTF Mode was too wide for users with large GUI scales.  
- The “They’re Useful\!” achievement did not handle cases where several Splashes thrown by the same player prevented several TNT explosions in the same tick.  
- Obsidian Shields placed where the portal would spawn broke it once it spawned in Crusade Mode.  
- World updates may have been applied whilst some important chunks are not loaded in yet. Now, all chunks within the world border will get fully forceloaded and checked for being loaded before world updates are applied.  
- The list of modifiers could get spammed every tick when a 1v1 Duel Mode match was started.  
- Projectiles could enter nether portals.  
- Players could spawn and deploy Canopies despite dying from fall damage in the same tick.  
- Players could still potentially capture flags in CTF Mode upon dying from fall damage at their home base.  
- Players could still potentially receive levitation upon respawning after being shot by a Nova Rocket.  
- Throwing a Canopy during the deploy animation could spawn a new Canopy without teleporting you.  
- The Pierce Prevention game rule applied to all obsidian, not just obsidian inside nether portals, which made spawning missiles more difficult than intended.  
- The barrier marker particles at the join pads could persist a few seconds after the join pads had opened.  
- You could have very easily gotten stuck (or slowed excessively) in the water while sprinting into the Modification Room. The water level is now very thin so you should pass through it easily.  
- Throwing a Splash or Lava Splash onto a ceiling would sometimes create no fluid or spawn the fluid above the ceiling.  
- /join commands could be used on CubeKrowd to violate team balancing.  
- The “I Can See My House from Here“ achievement would previously be granted immediately from being shot by an enemy Nova Rocket. Now it only grants the achievement if you are launched into the air high enough.  
- A splash message said Zap n' Scrap was still coming soon (it’s not).  
- The “So Close Yet So Fall Away” achievement could not be triggered in Crusade mode.  
- The “So Close Yet So Fall Away” achievement’s description was ambiguous, so its behaviour has been made more lenient by being granted even if you land on the inside face of the portal, not just above it.  
- The “Moonwalker“ achievement did not work.  
- Kill credit was not transferred to primed TNT entities from certain explosions.  
- ICBMs showed no kill credit in chat.  
- If the Clutter Collector modifier was enabled, explosions in the clutter collection zone would not create a cloud of explosion particles.  
- Explosions from utilities could sometimes still blow up a portal they should not have been able to if they were close enough to cause damage but not close enough to be deleted.  
- Nova Rockets and Vortices did no block damage at bases if the Clutter Collector modifier was enabled.  
- Hypersonic spawn prevention checks did not occur at the correct height.  
- The secret “Huh?” achievement would randomly cause the Hard Challenges screen to have a split invisible row. The achievement has now been moved to the right side.  
- Whether chase crystals would explode or break when shot by an arrow was inconsistent. (They should now always explode)  
- Leaving messages had incorrect formatting when hovered.  
- The colors of lore in elytra and main weapon items were inconsistent from everything else.  
- There was a punctuation error in the lore for Shooting Sabers.  
- The item in your cursor slot would be permanently deleted if you died before placing it into a slot. Now, it is inserted back into your inventory. If there are no free slots and the item is important (e.g. a main weapon) then it is swapped with the first hotbar slot and the swapped item is attempted to be inserted instead. The inserted item is deleted if there is no room for it.  
- Breaking an End Crystal in Powerups Mode while you are on the platform did no damage to yourself or teammates, defeating the purpose of the crystal crafters.  
- Water, lava, and the blocks produced from their interactions (stone, cobblestone, and obsidian) would often be ignored or only partially cleared after a match.  
- TNT Cannon decorations on the east side of bases would not be cleared correctly.  
- TNT Cannon decorations on the blue team's base would not be placed correctly.  
- Your rank status would remain in the action bar for a few seconds after joining a team.  
- Fireballs in Clutter Collector used negative explosion powers, which behaved inconsistently between Paper and non-Paper servers. They now use a power of 0\.  
- Fire was considered a solid block in some places.  
- Credits would cycle during the game ending phase.  
- Deaths during the game ending phase were counted incorrectly.  
- Players who breached the lobby in the game ending phase were not returned to the arena.  
- Spectators could fly into the lobby during the game ending phase.  
- You could be killed during the game ending phase by jumping or flying into the void.  
- The flags in Chase Mode and CTF Mode could be destroyed, pushed by pistons, and replaced by obsidian shields during the game ending phase.  
- Flags in Chase Mode and CTF Mode would stop waving during the game ending phase.  
- Flags, Crusade kit signs, and some other permanent decorations could be destroyed during the game ending phase.  
- Thrown ender pearls did not get the glowing effect when the Sonar modifier was enabled.  
- Nether portal frame blocks on either base could be mined to end matches. (This was a major issue when the Instamine modifier was enabled.)  
- It was possible to reignite a destroyed portal using a fireball while the Double Portals modifier was enabled or during the game ending phase.  
- Spawn eggs that failed to be placed (due to grief prevention) would be placed in the first available inventory slot rather than staying in the mainhand slot.  
- The bedrock around crystals in Crusade Mode could be overwritten by placing utilities or missiles inside of it, and would not regenerate.  
- The credit armor stands would only render if their feet were in frame.  
- Blue Duplexes contained a single block of *yellow* stained glass.  
- The arms of credit armor stands would z-fight with one another after their pose was reset.  
- Changing your username would cause you to lose your XP and your GamesPlayed stat.  
- The voting menu in chat in CubeKrowd mode was filled with marker entity insertions and UUIDs when hovered.  
- The Volcanic Hatred achievement would not be granted if the player died from lava but on the outer edge of the fluid.  
- The Fire Within Me achievement would not be granted if you had only been inside of fire for less than one second.  
- Changing your username would cause the welcome messages to appear again.  
- You could mine the Molerat glass in the pre-game queue area for Capture the Flag Mode.  
- “Missile Sabotage” achievement would become softlocked if you ever destroyed multiple TNT in a single tick.  
- All-time achievements (“They’re Useful\!\!”, “Missile Sabotage”, “Blocks into Bits”, and “Veteran”) broke if they had been partially completed between server resets.  
- Deploying a shield inside of a stinging shield would destroy the bee nests without releasing the bees.  
- The pickup behavior for item and arrow entities was based on proximity to your feet rather than intersection with your “pickup hitbox”. This means you can now pick up arrows above your head by jumping, and item pickup range is as it should be.  
- Canopy poof distance was not increased when the Explosive modifier was enabled.  
- The crystals in Crusade mode could be pushed by pistons.  
- Players leaving and then rejoining would display a join message in the team color that they were in when they left, even if that no longer made sense. It will now always be yellow (matching the default join message).  
- Leaving a playing team mid-game had stopped displaying a message to other players.  
- Leaving the world mid-game while on a playing team or spectating was not shown at all on CubeKrowd.  
- The winner splash could refer to “yellow team“ winning even in Chase mode where there are no teams.  
- It was possible for Evtema3 to see the “I'll never see this message\! \- Evtema3“ win splash (lol).  
- Base details could generate void air which would not be completely removed upon the arena clearing.  
- “Crystal Crafter Deactivated” messages did not play for blue team and unnecessarily for yellow team.  
- The base swapping timer could get stuck in Swap Mode.  
- Players could enter teams in 1v1 Duel Mode after the forfeit timer expired.  
- Action bar titles for flag carriers in Capture the Flag Mode could linger after death.  
- Spawning missiles on the back face of the obsidian rim was always disabled, even if that would be a valid spawn location.  
- Portal details did not replace missile blocks when reset for tiebreakers.  
- Baby chickens would sometimes spawn and be visible for a few frames when a vortex or ICBM hit a block.  
- Players with a high Entity Distance set could see lots of floating text from behind walls and above or below the arena when they should not have been able to.  
- The Hole In One obsidian cover was asymmetric (except for in Crusade Mode).  
- Hole In One obsidian could be mined or replaced by blocks spawning through them.  
- Team join messages could interrupt game settings messages.  
- Fireballs, cluster fireballs, and obsidian shields that were moving when a match ended could be redirected from punches during the closing phase.  
- Fireballs, cluster fireballs, and obsidian shields that were stationary when a match ended would not take any knockback from explosions and other non-player sources during the closing phase.  
- Chase crystals could not be blown up by fireballs.  
- Moving behind or to the immediate side of the base in Chase Mode could register you as “in the lead“.  
- Text in several places was unnecessarily translatable.  
- Fireballs and obsidian shields would accelerate to full velocity when moved by fluid.  
- Obsidian shields could be destroyed from other utilities deploying inside its central block.  
- It was possible to flip up and down the trapdoors that made up the flower pot tables in the lobby.  
- Bees from stinging shields could go back into their bee nests, and would glow the wrong color upon exiting for the second time.  
- Sometimes fire would not be extinguished at the start of the match.  
- The Hardcore modifier’s description said it makes the base 1-block-thick, despite having always actually made the base 3-blocks-thick since release 1.0.
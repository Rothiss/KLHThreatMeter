# Changelog

## 17.40.251

- Fixed petMod for SuperWOW users

## 17.40.250

- Added test support for TWoW Threat API

## 17.39.243

- Reworked Minimap Button logic
- Added option to hide minimap button

## 17.39

- Added Pet Threat (KTM_PetMod)
- added minimap button
- Reverted Execute multiplier to 1

by zelazrgn:

- Onyxia knock away threat reduction is corrected to a 25% reduction
- Small correction to thunderfury threat values

## 17.38

- added a fix for Essence of the Red by zelazrgn

## 17.37

- Added Sunder count for raid
- Some Bosses rework
- fixed Onyxia on everlook
- addded Execute multiplier (need test)
- changed to 32 buffs
- Adedd ruRU support

## 17.22

- fixed a bug with the Bonescythe 6 piece bonus, where the threat from specials was being reduced way too much. Thanks Wodin!

## 17.21

- sunder armour threat was not being subtracted when it missed, or was dodged or parried. As a result tank threat would be slightly overestimated, particularly for the MT.

## 17.20

- added 1.25 threat multiplier for execute. This should go a long way to fixing the problems on Vael.

## 17.19

- experimental 4 horsemen code. global 50% threat wipe on mark ticks.

## 17.18

- from 17.17, Healing wasn't causing threat when a master target wasn't set.
- new korean localisation
- added a ## Version thingy to the toc.
- disabled target polling since it's just not working well. Clears will still be polled.

## 17.17

- Changed the way master target network messages were handled, cause it was sucking pretty badly. When a world boss master target dies, the master target will be cleared as long as any two players in the raid are in range of the death event. This will work for automatically set targets (e.g. Razorgore phase 2) too. Also there will be less repeated messages "blah blah has blah blah'd the master target". (Implementation: MT stuff is in it's own file KTM_MasterTarget.lua; the boss' death is an event like shazzrahgate / nothblink)
- Fixed lua error on Hateful Strike.

## 17.16

- Heals to a hostile target won't cause threat (e.g. Ebonroc if you haven't set him to master target).
- Fixed an issue where if a mob was quite distant and someone set it to the Master Target, the mod might incorrectly set the target to "Unknown".
- Localisation: added these strings:
  - boss.spell.fungalbloom = "Fungal Bloom" (http://www.thotbott.com/?sp=29232)
  - boss.spell.hatefulstrike = "Hateful Strike" (http://www.thotbott.com/?sp=28308)
  - spell.hemorrhage = "Hemorrhage",
  - spell.backstab = "Backstab",
  - spell.sinisterstrike = "Sinister Strike",
  - spell.eviscerate = "Eviscerate",
- Mana Tide / Mana Spring / Blessing of Wisdom +mana effects were incorrectly increasing threat. (Added a parser for POWERGAINOTHERSELF = "You gain %d %s from %s's %s." which will do nothing)
- Added Fungal Bloom 0% threat debuff for Loatheb encounter.
- Disabled Burning Adrenaline -threat component, it doesn't appear to exist any more.
- Disabled Time Lapse, since it doesn't remove threat any more.
- Added Hateful Strike to the list of boss abilities, but no parameters set for it yet, so the default state is that the mod will detect it but not change your threat. To simulate it as e.g. adding 1000 threat per application, run the command "/ktm boss setspell hatefulstrike default addition 1000"
- Officers will clear the master target when it was set automatically, by e.g. Razorgore phase 2.
- Fixed an issue where the master target might be cleared and then set again after a boss dies.
- Added Bonescythe 6/8 bonus.
- Generated some automatic comments above each module and variable, to show the links between files for interested addon authors.
- Following up on the Sunder change from 17.15, the method klhtm.combat.sumbitsundercast() still exists but it won't do anything. Due to the new changes, mods compatible with 17.14 or earlier will still work with 17.16+, and mods not compatible with 17.14 or earlier (i.e. that give negative threat) will now work fine with 17.16+. And as long as the user has 17.16 or higher, mods won't need to do anything for compatability with KTM.

## 17.15

- Fixed Sunder Armor in macro. This means you don't need to use KLHTM_Sunder() anymore, any "/cast Sunder Armor" or /script CastSpellByName("Sunder Armor") will work fine.

## 17.14

- table.onupdate was using a bit too much processor when in a 40 man raid. Recoded it - total processor usage down about 50%.
- you will no longer "spam" 8 byte messages every 10 seconds when out of combat.
- Changed the timeout for version query to 2 seconds, since 3 is just way too annoying to wait for.
- Removed some more old code from 1.11 days that wasn't being used.
- Added ability to automatically hide / show the window when you join / leave a raid. Type "/ktm autohide true" to enable, "/ktm autohide false" to disable. This is saved on logout. Thanks PkCounter for inspiration. This defaults to false.

## 17.13

- Removed compatability code for 1.11 servers, and the debug print on loadup.
- Rogues: fixed vanish. Also Bloodfang 5/8 may finally be working. Also added sleight of hand. Not sure how it stacks with 5/8 bloodfang, so i will assume it as additive (conservatively small).
- I think i've fixed the lua error on KTM_Tables.lua:160.
- Changed Rogue and Cat Form to -29% threat. Wow! This means rogues have the same threat as pre-patch, if you take into account the new multiplicative method.
- Added some comments to the top of KTM_Net.lua on the new MT polling system.

## 17.12 (R17)

- UPGRADE NOTE: Remember to restart wow.exe after installing the new version. If you only logout and log back in, you may get a lua error.
- 1.11 / 1.12 Compatible. R17 will work on the 1.11 servers, and also the PTR and 1.12 when it comes up. In particular, several threat modifiers are additive in 1.11 and multiplicative in 1.12.
- Channelless communication. When running on 0.12 or the PTR, the mod will use the new hidden Addons channel for communication. This means CTRA / oRA is no longer a requirement, and there will be no more problems with people not being in the wrong channel. The mod will now work automatically in a 5-man party too.
- WARNING: Everyone should upgrade to R17 when the 1.12 patch comes out. On the 1.12 servers, R17 versions will be using the Addon Channel, and R16 or older version will not be able to detect these messages. Of course on the 1.11 servers they will work fine together.
- New Combat Log Parsing. Combat log parsing code has been rewritten from scratch. The new code no longer requires localisation strings for each language, but generates them automatically. It's also handles different word orders in different languages gracefully, is significantly faster, and less error prone.
- New Localisations. We now have localisations for Korean, as well as much needed updates for French. A big thanks to the following:

  Leidbringer (german)
  Cutemiyu et al (traditional chinese)
  BlackArrow0203 (korean)
  Cinedelle (french)

  Updated simplified chinese translations would be appreciated!
- Updated Boss Encounters. The mod now has special code to handle the follow boss events:

  Chromaggus: Time Lapse
  Twin Emperors: Teleport and Proximity Aggro
  ZG Tiger Boss: threat clear and targetting for phase 2
  Hakkar: no threat from Blood Siphon
  Azuregos: teleport threat wipe
  Noth the Plaguebringer: threat wipe on Blink
  Rajaxx: reset on Rajaxx attack
  Shazzrah: reset on teleport
  Ragnaros: reset on wrath of ragnaros (this is a bit experimental)
  Nefarion: threat clear and targetting for phase 2
  Ouro: Sand Blast
- Improved Targetting. When you set a master target to a world boss, you will automatically clear it when the boss dies.
- Added key bindings. You can now put common commands like hiding / showing the window and setting the master target in the key bindings section.
- Performance Upgrade. Significant internal code changes have cut down the number of localisation calls and internal debug calls. Code profiling has identified processor heavy code which has been upgraded. Processor usage has been more than halved since R16, and the running memory creation has been reduced substantially as well.
- Changes to Player Abilities. Added Cleave for Warriors (100 threat max rank). Changed the behaviour of Fade slightly to match new research (it can take you negative). Fel Stamina and Fel Energy will correctly increase your threat, this is final and confirmed! Added Cat Form -20% threat reduction for Druids, new in 1.12.

  The mod will now make an educated guess about unknown low level abilities. This means when your level 20 warrior uses Sunder Armor, the mod won't use the level 60 value, but will guess something roughly a third of that.

  Implemented overheal equivalent for power gain. So e.g. if you're on max mana, +mana effects won't cause threat.
- Updated Research Commands. You can change the properties of NPC's special attacks raidwide using the command

  ```
  /ktm boss setspell <spellid> <bossid> <parameter> <value>
  ```

  - `<spellid>` is an internal name for the spell, currently there are "sandblast", "knockaway", "timelapse", "wingbuffet".
  - `<bossid>` is an internal name for the boss. To make it work for all mobs use "default", otherwise any mobs that already use that ability - just fill in the `<spellid>` argument and the mod will print out the valid `<bossid>` values.
  - `<parameter>` is "type", "addition", "multiplier", "effectonmiss", "ticks".
  - `<value>` is the value you are setting for the parameter. values for "type" are "debuff", "spell", "physical", not currently required. When the effect activates, your threat is first multiplied by the "multiplier" parameter, then the "addition" parameter is added the the result. e.g. threat wipe is "multiplier" = 0, etc. "ticks" is how many times it has to hit you before it activates (e.g. time lapse = 5). "effectonmiss" = whether it still works if resisted / dodged / parried / etc.

  e.g. to set the value of Onyxia's knock away to -30% threat, the command would be

  ```
  /ktm b s knockaway onyxia multiplier 0.7
  ```
- Spell Reporting. Run the command

  ```
  /ktm boss report
  ```

  Then whenever a player is affected by an NPC's special attack, you will get a message describing what happened (e.g. threat before / after). Changes of target by the master target will also be reported to you.

  Warning: can cause chatlog spam. Run the command

  ```
  /ktm boss endreport
  ```

  to stop it.
- But Wait, There's More! For a limited time, KTM will include a free set of steak knives. Offer is strictly limited and for a short time only.

## 16.13 (Release 16b)

Updates from R16 (i.e. 16.13):

- The +2% threat to gloves and -2% threat to cloak enchants might be working now. Check "/ktm test threat" to see!
- Thunderfury Proc Added. Thanks Brissa @ Argent Dawn EU.
- Players who aren't in the raid / party will get removed from the raid table automatically. Also, people in the raid who stop reporting will have their threat reset, to stop e.g. offline people's threat getting stuck on the table.
- Put a more general drunk filter up, and fixed the regex too.
- Added some low priority (printout) localisations to KTM_Net.lua (in "print", "network" section).
- Put back "/ktm gui hide" and "/ktm mastertarget" commands, also "/ktm resetraid"
- Changed "/ktm version" commands so that players report their release and their revision numbers, e.g. "16.13" instead of just "16".
- Righteous Fury wasn't registering from R16. Also, the talents were giving it more threat than it really helped. Fixed!
- Fixed the Drunk / Slurred Speech detector.
- Reduced Shield Slam's rage to 20. Also, increased threat to 250 to match research from PTR.
- Changed Netherwind 3/8 bonus so that is is applied after other threat modifiers, to match experimental data. The mod was reporting higher than real threat before, in this case.
- Taunt and Growl should work more often now, particularly when there is no master target defined. When they hit, if your target is targetting another player who has higher threat than you, you'll get their threat. If not, it will use the old code to determine the mob's real aggro target (which it could do in some cases when the master target was defined). Should work better on e.g. Spider Boss in ZG, also multi-mob trash pulls, at the start.
- Added some French spell localisations. Thanks antarus.
- GUI Stuff:
  - Slightly more space for the options gui buttons for non-english languages
  - The main window now shows its version, rather than "raid threat" \ "self details"
    - Added a localisation for gui.title.text.long (should be the same for all languages)
    - Removed gui.title.text.raid and .self
  - The titles for the options gui have been reworked.
    - Added optionsgui.labels.titlebar.gen, .self and .raid

## 16.x (R16)

- Upgrading: You'll need to restart wow.exe to get this working. Additionally, most of the files have changed, so it's recommended you delete the contents of the KLHThreatMeter directory first.
- Patch 1.11 compliant. Also added the new mage and shaman talents, see below.
- Compatability: R16 will work fine alongside older versions. It's still recommended that you upgrade, as many new talents and abilities were added. There are a few minor breaking changes to the UI, mentioned later.
- New GUI. Thanks to Lukon@Perenolde for coding this. A massive amount of work went into this, and the result looks awesome. A few features are:
  - New colour schemes, fonts, textures. It's pretty!
  - A MasterTarget Button (hunter's mark texture). Click with a mob targetted to set, click with no mob targetted to clear.
  - An options frame, replacing most of the command line. e.g. slider for scale, and one for number of rows displayed
  - Option to make the frame fixed width and height
  - raid frame and personal frame have been combined, and there's a button to toggle them
  - Click on a column in the personal view to sort by that column.
  - chose the buttons that are displayed when the frame is minimised
  - per-character settings
  - lots of tooltips
  - heaps more things i can't think of!

The new GUI might be a bit confusing at first, but the tooltips are very descriptive and should help you figure out how things work.

Note that by default, the window has a fixed height (room for 10 people). If you prefer the old style, where it will shrink when there are only a few entries, click the options button, then in the raid tab check the "resize frame" box.

- oRA support. The mod will use your oRA channel, if it exists.
- Added new abilities and talents:

  - Shamans:
    - Healing Grace - up to -15% threat. Healing only. Multiplicative.
    - Rockbiter Weapon - added threat on melee hits.
    - Earth Shock - 2 threat / damage

  - Mages:
    - Arcane Subtlety (updated in 1.11) - 20% per point. Additive.
    - Frost Channeling - 10% per point. Additive.
    - Burning Soul - 15% per point. Additive.

  - Priests:
    - Holy Nova - no threat
    - Mind Blast - 2 threat / damage
    - Silent Resolve - now treated as an additive modifier.
    - Fade - temporary reduction in threat, not affected by modifiers.

  - Warlocks:
    - Siphon Life - no threat from healing.
    - Drain Life - no threat from healing
    - Searing Pain - 2 threat / damage

  - Druids:
    - Improved Tranquility - up to 80% reduction. Multiplicative.

  - Paladins:
    - Holy Shield - 1.2 multiplier on this ability. Multiplicative.

  - Hunters:
    - Distracting Shot - all ranks added.

- Localisation
  - Each locale now has its own localisation file, to make it easier to manage and in particular update. e.g. the French localisation file is stored in \KLHThreatMeter\Code\Localisation\KTM_frFR.lua
  - Added a command "/ktm test local" which will print out a list of localisation strings that are missing for your locale.
  - Still need localisations for the many new GUI strings for French (frFR) and Chinese (zhCN)! Thanks Leidbringer and CuteMiyu for the German and Taiwanese versions!

- Major code changes under the hood. Interested readers should check out "Implementation Notes.txt" for more details. For example, removed string.gfind from the mod, which was creating heaps of heap memory.
- Fixed Lua Error in KLHTM_Combat.lua:15 that occasionally occurred on ReloadUI()
- New Console Commands:
  - Console commands are now easier to abbreviate. When the mod prints out a list of commands, the letters needed to abbreviate a command are printed in blue.
  - The mod can be disabled at runtime with the command "/ktm disable" or "/ktm d". It won't react to events or run OnUpdate, so it will pretty much stop doing anything. Use the command "/ktm enable" or "/ktm e" to restart it.
  - As a bit of a joke, you can now advertise KLHTM to other members of the raid! Run the command "/ktm version advertise", or "/ktm v a", and occasionally (at most every 5 minutes), the mod will look for people who don't have the mod installed and have pulled aggro (non-warriors who are being targetted by a mob), and whisper them to go and download it!
  - Check the memory usage of separate modules of the mod. Type "/ktm test memory" or "/ktm t m" to see a rundown of memory usage.

- Players not in a party or group will no longer send idle updates, which should stop "KLHTM threat 0" spam.
- Documentation Changes:
  - Added "Implementation Notes.txt" for interested addon authors
  - Clarified the Warrior readme

- Minor Incompatibilities / Things That Work Differently.

  1. There's no "/ktm mastertarget" command now. Instead just click the button on the GUI, which looks like a hunter's mark. If you want to add this command to a macro, the script command to create a master target is

     ```
     /script klhtm.net.sendmastertarget()
     ```

  2. Similarly, there is no longer a "/ktm raid clear" to clear the raid's threat. There is now a GUI button, which does not appear by default (click the options button, then go to the general tab, and there is a section for which buttons are shown), which does this. Alternatively, the macro command is

     ```
     /script klhtm.net.clearraidthreat()
     ```

     Remember that the above two commands still require you to be a raid assistant or the party leader.

  3. Onyxia phase 3 threat wipe. This no longer happens. If people are still using the old version, their threat will clear and yours wont, so the meter won't work very well. But with the threat wipe it wasn't working in phase 3 anyway, so you can't complain. And it might just work in phase 3 now, too.

### Changes from Test 5 to Test 6

- 1.11 compliant. Well, i really just edited the TOC file to say so, but don't tell WoW :D
- Mage Talents: Arcane Subtlety, Frost Channeling, and that Fire one.
- Shaman Talent: Healing Grace.
- Fixed that disasterous implementation of fade.
- Threat wipes won't get added to your personal data's threat total, so the nonnegative percentages add up to 100.
- Mind Blast Added. 2x threat per damage. This isn't firmly tested, speak up if it doesn't work out.
- Added Taiwanese localisation for the GUI. Thanks CuteMiyu.

### Changes from Test 4 to Test 5

- Fixed a memory "leak" in the GUI code, that would create excess memory in a raid when the raid table was visible.
- Trimming " ...hic!" suffixes. Do they localise?
- Fixed an error with /afk detection which could cause players to stop updating their threat.
- The values for "total" in "/ktm test netlog" was not being calculated correctly.
- Added Leidbringer's latest German Localisation

### Changes from Test 3 to Test 4

- Added memory diagnostics! "/ktm test memory" will tell you how much memory each of the modules are paging, with average, burst, total, recent values, in kB/sec.
- "/ktm test time" is now working again
- My:40 typo causing feign death resists to be ignored. Thanks Keter.
- Combat:348 the source of non-periodic power gains was not being reported. Thanks Graguk.
- Added more colour to the command line printouts to make it clearer how to abbreviate commands. The minimum abbreviation of each command is written in blue letters.
- Added distracting shot (all ranks). Affected by global threat. (Not strongly tested)
- Added Fade (all ranks). Not affected by any threat modifiers. (Not strongly tested)

### Changes from Test 2 to Test 3

- fixed a typo in the maul code. Thanks Dimarius!
- some GUI code was changed for compatability w/ test server... but not tested yet.
- The "/script klhtest()" functionality will now work again.
- Shaman Tanking!
  - Added earth shock - 2x threat per damage.
  - Added Rockbiter (all ranks). A separate column will come up in your personal table for it. However, the value shown does not include the increased attack power that Rockbiter gives you, only the threat from actual procs. When evaluating Rockbiter Weapon, remember to take this into account. The threat added per attack will show up in "/ktm test threat".

Thanks Praetorian for the inspiration!

- Added these localisations:

  ```
  ["combatlog"]["weaponbuff"] = "You cast (.+) on your (.+)%.",  -- ITEMENCHANTMENTADDSELFSELF
  ["spell"]["rockbiter"] = "Rockbiter",
  ["print"]["data"]["rockbiter"] = "Your rank %d Rockbiter adds %d threat to successful melee attacks.",
  ```

- Turned off "Received this invalid message ..." trace, too much spamming when people are drunk.
- Added German Localisation for the new GUI. Thanks Leidbringer!
- Added a command "/ktm test local", or "ktm t l" that will print out all the missing / unknown strings for your localisation!

### Changes from Test 1 to Test 2

- Advertising feature Buffs:
  - will no longer whisper to yourself.
  - Also, will check the raid group in a random order, to quit bugging the same person all the time.
  - Also, fixed a printout typo.
  - Also, will only advertise to people who don't have the meter

- Fixed a typo at My: 304 which caused an error after a feign death.
- Clarified some tooltips.
- Onyxia threat wipe in phase 3 is disabled for this testing phase. need more anecdotal evidence! :D
- Other stuff that would be too small to mention.

Thanks Qrt, Leidbringer, et al.

Todo:
localise some stuff in net. More comments too.

## 15.x (R15)

### fixes from 15.20 to 15.21

- Feign death was not working after the first use.

### fixes from 15.19 to 15.20

fixed some spelling / grammar errors in the French Printout strings. Thanks Selrach@Curse.

Netherwind was not working for Frostbolt in the enUS locale. Thanks Duglum@Curse, Karosch@Curse.

Holy Damage was not registering on spells for paladins. Thanks Asmodei@Curse and Nirrudn@Curse.

### fixes from 15.18 to 15.19

- Added zhCN localisation
- French localisation changes for 1.10
- Put the files in a folder this time, woot!

[For Recent changes in R15 TEST versions, see "Development - My To Do List.txt"]

- Did a major code edit to decrease the memory generation of the mod. This was being caused by declaring local tables in functions, which have all been removed. Passive memory generation is now 0, and should be significantly reduced in combat. The only thing that can't be stopped is 64 bytes created by every call to string.gfind(). On certain events this can happen up to 8 times, e.g. an ability being dodged / parried. But with even a large scale aoe, there shouldn't amount to more than 3 or 4 kb/sec.
- Added localisation for French, German, Taiwanese, and Chinese Clients. It nearly killed me, but it's done. A very very big thanks to these people from Curse Gaming, in no particular order, and sorry to anyone i've left out!: CuteMiyu, Zarana, stage, erwan_oops, Kilworth, tazmanyak, Freddy, Grakamius, Selrach, Readonly.
- 1.10 patch ready!
- Changes to threat behaviour:
  - added Burning Adrenaline -75% threat mod
  - added Fetish of the Sand Reaver -70% threat mod on use
  - added +2% threat to gloves enchant
  - added -2% threat to back enchant
  - Threat will not be generated while you are mind controlled
  - Mind control shouldn't clear your threat when you go out of combat any more
  - Added black amnesty proc
  - Heals of the Master Target won't generate threat.
- Added some extra documentation. In the ReadMe folder inside the KLHThreatMeter folder, have a look at
  - "Warriors - Read Me!.txt" - notes for warriors using sunder in macros / mods
  - "Advanced Raid Commands.txt" - guide on commands for raid leaders and officers
  - "Localisation.txt" - notes on localisation
  - "How You Can Help.txt" - the name just about says it all!
- BugFixes:
  - warlocks' master demo was adding to your threat mod, not subtracting. doh! Thanks zeak@Curse
  - also, master demo was off by 100%.
  - druids in cat form no longer have -20% threat. Sorry!
  - the improved /ktm v q wasn't telling you who had older (before R13) versions
  - corrected the next attack damage of HS rank 9.
  - druid swipe was causing a lua error. Thanks Boevis@Lightbringer.
  - heroic strike rank 9: threat up to 175. Thanks Agren@? and Eldeonas@Feathermoon!

- added the command "/ktm test states" or "/ktm t s" to check the new state variables (it's obvious).

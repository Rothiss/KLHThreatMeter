# KLHThreatMeter

Updated KLHThreatMeter for Everlook

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

## Installation Instructions

1. Download from https://github.com/laytya/KLHThreatMeter/releases
2. Unzip the file.
3. Delete the current `KLHThreatMeter` folder inside `Interface/Addons` if it exists.
4. Move `KLHThreatMeter` into `Interface/Addons`

## Overview

KLHThreatMeter monitors and records your threat, and will list your threat in a table with other members of your party or raid group who are using the mod. Most class talents, abilities, and items that cause or modify threat are taken into account. There is a table for your personal threat contribution, broken into specific categories such as white damage, healing, mana gain, etc, and specific abilities such as Sunder Armor and Taunt. The mod records your own threat and sends updates into a shared channel. Other players in your raid who are also using the mod will pick up the messages and see you in their raid threat window.

In WoW, type `/ktm` for a list of useful commands.

## Advanced Raid Commands

R16: Some of this has been superceded by the GUI. There's a button for MasterTarget, enabled by default, and a button for Clearing the Raid Threat, disabled by default (click the options button then go to the raid tab, then click the checkbox to enable it).

So, you're a raid leader or officer in charge of the mod. How does it work?

---

### Step one — work out how many people have the mod

...or get everyone to upgrade to the latest version:

1. Check versions. Run the command `/ktm version query`, or a suitable abbreviation, such as just `/ktm v q`.
2. Now wait a few seconds, and the mod will print out something like

   ```
   KTM: These people are using version 14: { Adam, Bob, }
   KTM: These people are using version 13: { Cindy, Dave, }
   KTM: These people are using older versions: { Edd, Frank, }
   KTM: These people aren't using KLHThreatMeter: { Gill, Harry, }
   ```

3. Upgrade message. Run the command `/ktm version notify`, or an abbreviation such as `/ktm v n`. On people with older version, this will print out a message telling them to upgrade. However if their version is really old, it won't recognise the command, so you need to shout at them manually. Get all the people in the "using older versions" and "aren't using KLHThreatMeter" categories, and harrangue them until they install the mod.

---

### Step two — set up a master target

It is often the case that in boss fights, there are a few adds present, or waves of weaker mobs that attack from time to time. It's most important to consider threat just towards the boss. If you set up a master target, then any damage and abilities against other mobs will not register on the meter. To do this:

1. Target the boss in question.
2. Run the command `/ktm mastertarget`, or a suitable abbreviation, e.g. `/ktm mas`.

   Everyone using the mod will see a message "The master target has been set to <Mob Name> by <Your Name>." You'll also see the mob's name in the label of the raid window when it is open.

3. When the fight is over, to clear the master target, run the command `/ktm mastertarget` (with no target selected), or `/ktm mas`, and the mod will revert to its default state.

NOTE: Make sure you enable the master target on any tauntable boss. Taunt will only work properly when there is a master target.

---

### Other stuff

To clear everyone's threat, `/ktm resetraid`. This shouldn't usually be necessary; the mod should do this in most cases when it's needed.

## Warriors - Read Me!

> You only need to read on if you use a macro or mod that casts Sunder Armor.

The mod has a slight problem with Sunder Armor. The difficulty is that no message comes up in the combat log to tell when sunder has been cast. At present, the mod instead detects when you have pressed sunder armor from your action bars, then gives you a sunder. It then checks for sunder fail messages, e.g. "Your Sunder Armor was parried by x." or "not enough rage" messages, etc. If you are just using a sunder button, the mod will work fine, so stop reading!

The point is, the mod can't tell when you cast Sunder inside a macro. If you are using a macro to cast sunder, the mod will only be able to detect the events where sunder fails (e.g. is on the cooldown, or not enough rage, etc). As a result, your threat will be large and negative if you tend to spam the button. So you have to modify your macros slightly to tell the mod you are casting sunder. In general:

```
/script CastSpellByName("Sunder Armor")
```
or
```
/cast Sunder Armor
```

becomes

```
/script KLHTM_Sunder()
```

e.g. suppose your macro was previously the following, to cast revenge, and if not sunder armor:

```
/cast Revenge
/cast Sunder Armor
```

the new version would be

```
/cast Revenge
/script KLHTM_Sunder()
```

Or suppose you used this macro to cast shield slam or sunder:

```
/script if UnitMana("player") > 19 then CastSpellByName("Shield Slam") else CastSpellByName("Sunder Armor") end
```

The new macro would be

```
/script if UnitMana("player") > 19 then CastSpellByName("Shield Slam") else KLHTM_Sunder() end
```

## How You Can Help!

In R17, KLHThreatMeter now has a decent system to describe an arbitrary NPC ability that modifies your threat. We just need experienced players to name these abilities and describe their effects. We're looking for 3 things:

1. Mob abilities that affect the whole raid group. e.g. Shazzrah teleport --> resets everyone's threat.
2. Mob abilities that affect the targeted player. e.g. Ouro's Sand Blast wipes the threat of the target.
3. Mob Yells or Emotes that signal a change of phase. e.g. Nefarion yells "BURN! You wretches! BURN!" at the beginning of phase 2, which is a convenient time to reset the threat meter and set him to the master target.

In particular i am interested in trash mobs and bosses from AQ40 and Naxxramus. Currently we have Twin Emps (teleport + proximity aggro), Ouro (sand blast) and Noth (Blink), but that's it.

Any input at http://www.curse-gaming.com/en/wow/addons-3488-1-klhthreatmeter.html would be greatly appreciated.

There are also several non-core abilities that haven't been implemented — abilities that aren't normally used in raids and whose threat values are not known. Chief examples are searing pain and mind blast. If someone tells me a numerical value with a small error range, i'm happy to add the ability to the mod.

When reporting items or boss encounters, be as specific as possible, or there's really nothing i can do to help you. Examples:

Bad: the mod doesn't work for Fetish of the Sand Reaver.
Why? WTF is Fetish of the Sand Reaver! Never heard of it, what does it do? How am i meant to program this? There is no API PlayerHasJustUsedFetishOfTheSandReaver, sorry!

Good: the mod doesn't work for Fetish of the Sand Reaver. This is a trinket that reduces your threat by 90% for a limited time when used. On use, a line in the combat log reads "You gain Arcane Shroud.", when it wears off you get "Arcane Shroud fades from you.".

Bad: the mod doesn't work for Twin Emps.
Why? I'm sorry to say i'm not in an uberguild, i don't have personal experience of anything past Firemaw, which includes aq40 and the twin emperors.

Good: the mod doesn't work for Twin Emps. Firstly there are two bosses that we want to put on the master target, to distinguish from bugs that we have to kill, but we can currently only make on of them the master target. They are called "Emperor Vek'nilash" and "Emperor Vek'lor". Also, they have a spell "Twin Teleport", cast periodically, that wipes all threat and gives a small amount of threat to the closest person. In the combat log you can see "Empoeror Vek'(.+) casts Twin Teleport".

### Items / Abilities / Bosses that need more input

- Rajxx "knockback". What does he yell when he does his ignore move? It's something like "You no longer interest me, <x>." Need localised versions too.
- Grace of Earth. What comes up in the combat log when you use it?
- Would like experimental data on Earth shock (rank 1 and max rank), mind blast, searing pain, and any other "high threat" abilities that people keep bugging me about.
- Chromaggus time lapse. Does this even wipe threat any more? Deterministic? Keep in mind i haven't seen Chromaggus myself.
- Wing Buffet values for Drakes in BWL. Is -50% too high? Have you had encounters where the tanks, using R14 or later, were holding aggro but appeared to have very low threat on the meter, or lost aggro when the meter said they had much higher threat than anyone else? (Check taunt was working properly, it needs the master target to be set).
- Prophet Skeram in AQ40. Some kind of threat wipe when he clones himself? I don't really know what happens in this encounter at all!

### Kenco's Guide To Working Out Threat Values For Player Abilities

You need:

1. Player 1, of the class who casts the random ability
2. Player 2, of a class who can generate threat in very small increments. The smaller the amount of threat he can create in one attack / heal / ability, the more accurate things will be. Rogues, Warriors, Hunters are bad, they can't do this at all. Classes with heal over times are excellent; the lowest level ones have very small ticks. Next best is mages and warlocks, because with no melee weapon, their autoattacks are at most 4 damage, and they probably won't have a high unarmed skill. Paladins are good too, just tell them to pretend they are DPSing the mob :D
3. A mob to experiment on. It has to have enough HP to survive the ability that is cast on it, plus the potential damage done for player 2 to gain aggro. You also don't want it to do much damage, because it will be beating on player one for a while when player 2 is gaining threat in small quantities. I found the mobs in Wailing caverns good; as level 18 or so Elites they have enough hit points while doing low damage. Also they are in an instance, so other people can't interrupt you. Other candidates would be random level 30-40 mobs, preferably in the wilderness somewhere.

General strategy:

1. Player 1 does the unknown ability, then waits for any dot effects to wear off, and records the total damage. Mob will probably start beating on Player 1.
2. Player 2 starts doing his small heals or wimpy autoattacks.
3. When the mob aggros player 2, he records the damage / healing done when he gained aggro, and also the damage / healing done immediately before he gained aggro.

To make (3) easier, there is an undocumented feature in KLHThreatMeter, where if you run the command

```
/script klhtest()
```

The mod will automatically send a message to party / raid chat "I gained aggro on <mob name>, my threat is <x>, previously it was <y> then <z>." whenever you gain aggro on your current target. Needless to say, you don't want this to spam your raid after you have finished testing, so make sure you run the same command again after the testing is finished to deactivate it.

Also, if Player 2 is using healing spells, make sure he stand out of melee range of the mob; this will make it more accurate, since he will gain aggro when his threat exceeds 130% of Player 1's, as opposed to 110% when in melee range.

After you have some data, a small amount of number crunching is required. Alternatively, just send all the relevant numbers to me, and i can work it out. As a random unrealistic example, suppose

Player 1 casts searing pain, for 100 damage.
Player 2 heals Player 1, no aggro at 185 threat, but aggro at 189 threat. Then,

Player 2 threat is from 185 to 189.

Player 1 threat is Player 2 threat / 1.3, since player 1 was at range, i.e.
Player 1 threat is from 142.3 to 145.4

To get searing pain's actual threat, we need to remove the threat done by the damage, i.e.
searing pain threat is player 2 threat - 100
= 42.3 to 45.4 threat. And there you have it!

#### Some Random Tips

- For the first run, make sure your experiment is working correctly by testing a known value. e.g. a shadowbolt will cause only as much threat as its damage, so check that you get around 0 for its non-damage threat using the method described above.
- Make sure Player 1 uses the maximum rank of the spell, since each rank will usually have a different innate threat value. If Player 2 is healing, tell him to remove all his +healing gear to make each heal as small as possible, for greater accuracy. Also, remove any sets pieces that could cause procs for extra threat (e.g. Earthfury 5/8).
- Since the total threat generated by player 1 is pretty big, it will take too long to cast level 1 rejuvenation on him all day long. First heal him with medium sized heals, or use level 1 frost bolts, to get a rough target range. Then on the second run, use the medium attacks until you are just about to gain aggro from the rough value, then switch to the micro heals / wimpy melee attacks.
- Run the experiment a few times to check your values are consistent. This will also decrease your error range significantly. Continuing the last example, if in a second experiment we found searing pain was between 44.1 and 46.8, we can compress the range to 44.1 - 45.4.
- Patience! This is boring work, but you'll be rewarded!

## Localisation Notes

> Note: this describes the R14/R15-era API (`KLHTM_String()`). In the current (R16+) module style, localised strings are fetched via `klhtm.string.get("spell", "cower")`.

Localisation notes for test versions between R14 and R15.

For potential localisers, my implementation is a bit different to most mods. Due to the inevitable number of transcription errors i will make, there are no string constants; instead everything is put in a multilayered table. Then to get a localised string, you call the function KLHTM_String() with the table keys, and it will return it, or print out an error if the keys are wrong or whatever.

e.g. in the localisation file, there is the variable summarised as

```lua
KLHTM_Localisation =
{
	["enUS"] =
	{
		["spell"] =
		{
			["heroicstrike"] = "Heroic Strike",
		},
	},
	["frFR"] =
	{
		["spell"] =
		{
			["heroicstrike"] = "Frappe h\195\169ro\195\175que",
		},
	},
}
```

The localised version of the string "Heroic Strike" is found by calling the function

```lua
KLHTM_String("spell", "heroicstrike")
```

The mod will first check your localisation, then look for a table "spell", then look for a key "heroicstrike" in that table. The idea is just to keep things organised, and make it clear what kind of string is being called for in the code.

There are two debugging parameters for localisation. They are defined in KLHTM_Trace, which is at the top of KLHThreatMeterConsoleIO.lua. If the value 'KLHTM_Trace.LocalNoOverride' is not nil, the mod will print an error whenever there is no localisation for a particular string. In general there won't be a LUA error if there is no localisation string, because in this case the mod will use the english value. It just means that the mod might not do everything it's supposed to. LocalNoOverride is disabled by default. Uncomment line 23 of KLHThreatMeterConoleIO.lua to enable it.

The second parameter is KLHTM_Trace.LocalInvalidKey . When this is non-nil, the mod will print an error whenever a requested key does not exist in any localisation. This usually means there was a typo in the call to KLHTM_String. e.g. the code

```lua
local x = KLHTM_String("spell", "heroic strike")
```

would cause such an error, because the wrong key was used - the space between "heroic" and "strike". This is enabled by default, and will sometimes be accompanied by a lua error.

Some things are more important to localise than others. The following sections are needed for the mod to run properly:

	["spell"], ["power"], ["class"], ["boss"], ["misc"], ["combatlog"]

The following sections are used when printing information for the user. They would help but are not critical to the mod working:

	["gui"],["print"], ["threatsource"], ["talent"], ["threatmod"], ["sets"]

The following strings aren't localised:

- debug prints. e.g. KLHTM_PrintTrace("x", "y"). These are debug stuff, and there's way too many of them.
- stuff that i have forgotten. No idea what it might be.
- command line interface "/ktm ...". The current format doesn't support localisation naturally. Also i don't want to localise the actual commands, otherwise there could be tech support issues. e.g.

  X: "please help me with this error (...)"
  Y: "run '/ktm test threat', what does it say"
  X: "says that command does not exist. Huh?"

I do plan to fully localise it eventually, however.

## Implementation Notes

### R17

Firstly the combat log parsing system has been overhauled. We now generate parse strings directly from the print format strings defined in GlobalStrings.lua. So instead of having to match "You are afflicated by %s." in 5 other languages, we just use the variable AURAADDEDSELFHARMFUL. The module KTM_Regex.lua handles the conversion of print format to parsing format (e.g. the above becomes "You are afflicted bu (.+)%.") and is well documented.

Particular attention should be made to the order in which we check for different strings, because many are ambiguous. e.g. you must check for "You gain %d health from %s's %s." before "You gain %d health from %s.". The method klhtm.regex.compareregexstrings is designed to order them properly in any localisation.

### R16

Instead of having all the global variables having names like 'KLHTM_MasterTarget', the entire mod is now contained in the global variable 'klhtm', and the variables are entries in this table. The variables in each file are contained in a subtable of klhtm. For example, the variables in KTM_Combat.lua are entries in the table 'klhtm.combat', the variables in KTM_Bosses.lua are stored in 'klhtm.boss'.

At the top of each file, there will be code like

```lua
local mod = klhtm
local me = { }
mod.combat = me
```

This is adding the 'combat' module to the mod. Also, me.xyz is a variable in the file, and mod.abc.xyz is the variable 'xyz' in the module 'abc'. Everything is in lower case, and will stay so until there is an IDE which will can automatically figure out the capitals as i type, which is likely to be forever. The advantages of this new style are

- It's easy to find a method outside a file. If you see "mod.combat.dosomething()", you know the dosomething() function will be in KTM_Combat.lua, as opposed to KLHTM_DoSomething(), which could be anywhere.
- Stops me getting RSI. Banging the shift key up and down is really annoying.
- Makes the mod easily portable. In any file, the only references are to 'mod.' and 'me.', so you can practically copy-paste whole modules.

There's one special module, KTM_Core.lua, that handles all the onupdate, onevent, and onload stuff, and makes it really easy for other modules. Each individual module simply creates a method called 'onupdate', and the Core module will call it automatically. Similarly, each module optionally defines a method 'onevent' and a list of event names 'myevents', and those events will be called for you. e.g. you might have

```lua
me.myevents = { "CHAT_MSG_SPELL_SELF_BUFF", "CHAT_MSG_SPELL_SELF_DAMAGE" }

me.event = function()

	message(string.format("Received the event %s.", event))

end
```

The only requirement for file loading is that KTM_Core.lua is loaded before every other file, because it defines the variable 'klhtm', and all the other modules reference it up the top. Variables that reference other modules' static variables should be defined in the onload() method, to make sure they exist. e.g. In KTM_Data.lua, the static table 'klhtm.data.abilities' use the method 'klhtm.string.get' (which gets a localisation string) to make the keys. To be sure the 'klhtm.string.get' method has been loaded, 'klhtm.data.abilites' is defined in KTM_Data.lua's onload() method.

One exception to the above is the code in the GUI folder. Since it's new and written by someone else, it's still in the KLHTM_ format.

The files and general descriptions are:

- KTM_Data.lua - list of constants. Base threat / rage / damage values for abilities, location of talents in your trees, item links of set pieces, and helper methods for fetching the values
- KTM_My.lua - your own personal modifiers for threat and abilities. Spell Ranks. Global Threat modifiers. States such as InCombat, IsAFK, Feigning death, and bonuses from talents and gear you are wearing.
- KTM_Combat.lua - Parsing combat events, working out the threat caused by them, and adding it to your tables.
- KTM_Localisation.lua - localisation strings.
- KTM_Net.lua - Contolls the chat channel used by the mod, and methods to send commands on it.
- KTM_NetIn.lua - procesing messages that other people send on the chat channel.
- KTM_Tables.lua - stores the data in your personal threat table and the raid threat table.
- KTM_Boss.lua - mastertarget, aggrogain, and boss encounters.
- KTM_Console.lua - Processing console commands
- KTM_Output.lua - printing, including trace variables
- KTM_Main.lua - nothing much, at the moment. About to be deleted.

## Development - My To Do List

- panther boss vanish - reset threat event
- bloodlord mandorkir "Charge" --> reset threat event

1. Add a client side threat per second column to the raid threat. 5 second sliding window or so.
2. Add Battle Shout. To generalise, a way to detect arbitrary buff spells would be good.
3. Hunter and Warlock pets.
4. Better 10% / 30% guessing. At least assume warriors and rogues are in melee range.
5. Razorgore: give some threat to the last guy who was controlling him. How do we monitor this? Do we even care?
6. Work out Onyxia threat. While we're at it, let's cure cancer and world hunger too.
7. More enhancements to debug printing:
   - Automatic flood detection and control. Stopping just the section / module combo at first for a few seconds, then completely, then the whole module, etc.
   - CLUI support for adding / changing print options. If we could get it to make a list of all the sections that have been reported to checktrace, that would be cool. Broken down by messagetype too and stuff. Yeah.
8. Other stuff:
   - localise the console user interface... somehow
   - convert GUI files to module style
   - make modules more modular (less references to klhtm etc)
   - Siphon Life: do we need to add the 115 threat from application?
   - demo shout / bear equiv?
   - Options GUI:
     - remove "show rows with 0 threat" in self gui.
     - add option "hide window when solo"
     - add option "hide window when in a 5 man party"
   - Tips of the Day GUI next to options GUI.

### Some Random Values (so small, do we care?)

- mage counterspell = 300 (Bictor@Elune) (Remember it's arcane) (implementation issues)
- someone's cleanse = 40 (Padrig@Azgalor)
- Remove lesser curse = 14 (Padrig@Azgalor)

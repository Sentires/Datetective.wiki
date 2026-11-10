# Quest Scripting
Quests are a way for us to track and assign various tasks or objectives in the game. These are accomplished directly in Unity itself by using the provided ScriptableObjects.

## Quest Point
Quest Points hold a QuestInfo reference, having some way to directly influence that quests' state for the player.
Being intentionally placed in scenes, these will subscribe to the OnQuestStateChange event, ignoring changes that don't contain the same ID as the referenced QuestInfo.
Possible implementations could include trigger zones and event listeners. 

## Quest Goal
Quest goals are instantiated for their parent QuestInfo asset to track different implemented conditions depending on the class. Once their purpose is fulfilled, a QuestGoal will destroy itself.

# Inky Dialogue Scripting
The game's dialogue system runs off .ink files, which are best made using the Inky application. While this guide won't extensively show how to learn Inky, it'll provide details on how our game reads .ink files, our game's customised usages and how to avoid issues. Inky itself provides extensive documentation in the app to guide new users.

## Best Practice
You can freely write down notes for yourself or others using `/* */` to encapsulate multiple lines of text, or `//` to affect a single line. Examples are provided below.
`/* This is
Multiple lines of text
That aren't intended as dialogue to be readable by Unity*/`

`// And this can be used after a line, or on a new line, to hide the appended text from Unity`

Knots are segments of dialogue that are named using '=== Name ===', where name is whatever you've chosen. Each knot needs a unique name or it may throw errors when compiling, but naming conventions aren't established yet. It'd be helpful to mark the intended 'entry points' for a conversation with the // prefix to write a note.

## Commands
The commands tell Unity to perform a function before the following dialogue line is displayed. You can call a command by using '~ Command(var)', where Command is its name and var is the value(s) you want to change in Unity. You can find these referenced in commands.ink.
* ~ Speaker(positionIndex) - set which numbered position is speaking in the conversation. The constants define 0 (primary), secondary (1) or 'none'/indirect (-1)
* ~ Character(name, positionIndex) - set a named speaker at the numbered position. You can use the primary (0) or secondary (1) positions, but not none/indirect (-1)
* ~ Portrait(positionIndex, moodIndex) - set the numbered portrait variant (mood) of a character at the numbered position. Currently we support 5 moods, referenced from 0 to 5 or using the predefined constants.
* ~ Alias(positionIndex, alias) - apply a temporary display name to the character at the referenced position. Using an empty string ("") or referencing ALIAS_NONE will reset their display name.

Characters maintain temporary details such as mood or an alias until you either replace their speaker position with a different character or the whole dialogue tree concludes/exits. 

## Constants
These values are predefined references to expected command inputs. For example, SPEAKER_PRIMARY/SPEAKER_SECONDARY are the numbered positions a speaker can use in the conversation. To display text without focusing on a particular character, you can just use SPEAKER_NONE. Characters also have referenced names you can use such as CHAR_DETECTIVE for "Juno", and every streamlined mood can have their number referenced using MOOD_NEUTRAL, MOOD_HAPPY, etc. You can find these referenced in constants.ink.

## Examples
This is a modified version of Chantal's concept dialogue for Juno.
```// Entrance Knot
=== Juno ===
~ Character(CHAR_DETECTIVE, SPEAKER_PRIMARY)
~ Character(CHAR_CLOWN, SPEAKER_SECONDARY)
~ Alias(1, "Ceasar")
~ Portrait(SPEAKER_PRIMARY, MOOD_NEUTRAL)
~ Portrait(SPEAKER_SECONDARY, MOOD_NEUTRAL)

~ Speaker(SPEAKER_SECONDARY)

(Say something to Juno)
+[Introduction] -> Juno_Introduction
+['What are your likes and dislikes?'] -> Juno_Likes_Dislikes
+['You're cute'] -> Juno_Flirt
+['I don't think you're telling me the whole truth...'] -> Juno_Confrontation

=== Juno_Introduction ===
~ Speaker(SPEAKER_PRIMARY)
~ Portrait(SPEAKER_PRIMARY, MOOD_HAPPY)
~ Portrait(SPEAKER_SECONDARY, MOOD_HAPPY)
Name's Juno. Pleasure's all mine.

I just happened to be in the area, couldn't help but be a little curious with what happened here. What about you?
-> Juno

=== Juno_Likes_Dislikes ===
~ Speaker(SPEAKER_PRIMARY)

~ Portrait(SPEAKER_SECONDARY, MOOD_HAPPY)
Juno: A rather straightforward way to get to know me, huh?

~ Portrait(SPEAKER_PRIMARY, MOOD_HAPPY)
Hmm... I guess you could say I'm into older media and hardware. I like the practicality of dial up phones and taking notes by hand. There's just something about the feeling of it that modern technology doesn't have... also touchscreens suck when you like to wear gloves, haha...

~ Portrait(SPEAKER_PRIMARY, MOOD_SAD)
~ Portrait(SPEAKER_SECONDARY, MOOD_ANGRY)
They adjust their aforementioned gloves while they speak, seemingly looking a little bitter about the ordeal they choose to put themselves through.

~ Portrait(SPEAKER_PRIMARY, MOOD_HAPPY)
~ Portrait(SPEAKER_SECONDARY, MOOD_NEUTRAL)
Juno: 'Guess that answers what I'm not fond of too. It's not just about the tech, but also the human connection you can lose 'cos of it. I'd much rather speak to someone face to face over a coffee than an online meeting. You get me?'
-> Juno

=== Juno_Flirt ===
~ Speaker(SPEAKER_PRIMARY)
~ Portrait(SPEAKER_PRIMARY, MOOD_SHOCK)
~ Portrait(SPEAKER_SECONDARY, MOOD_FLUSTER)
Juno: '..! Heh, you really get to the point, don't you. Th-thanks... you're not winning me over that easily though.'

~ Portrait(SPEAKER_PRIMARY, MOOD_FLUSTER)
Despite trying to play it off, Juno's cheeks are visibly redder than before.
-> Juno

=== Juno_Confrontation ===
~ Speaker(SPEAKER_PRIMARY)

~ Portrait(SPEAKER_PRIMARY, MOOD_ANGRY)
~ Portrait(SPEAKER_SECONDARY, MOOD_SHOCK)
Juno: '...

~ Portrait(SPEAKER_PRIMARY, MOOD_SAD)
I will when the time is right. You trust me, don't you?'

~ Portrait(SPEAKER_SECONDARY, MOOD_SAD)
Their tone is reassuring, but you've never seen their face so serious before.

-> END //Ending instead of looping?
```

# Inky Narrative Quests

Players are not locked into interacting with objects/NPCS in a set order unless there is a QUEST and/or PUZZLE trigger blocking them, in which case dialogue will hint towards what the player must accomplish to continue.

The below order of events is written following a possible path if the player were to interact with every possible object/NPC in a given area (beginning from the game’s starting area, OFFICE) before moving on to the next directly accessible area.

OFFICE 
Interactable objects:
- Desk(?) (double check where case file is)
- Corkboard
- PC (QUEST, PUZZLE)
- Bin (QUEST)
- Cabinet
- Exit Door (add in inky)

Interactable NPCS:
- N/A

Bin
Interacting with the Bin prior to the Desk triggers generic flavour text. 
Interacting with the Bin after interacting with the Desk will prompt the player to complete the PAPER PUZZLE. 

PC 
Interacting with the PC prior to the Desk triggers generic flavour text. 
Interacting with the PC after completing the PAPER PUZZLE will unlock further text and access to visuals of the suspects’ case files. 

Once the player has interacted with the PC post-MINIGAME, they will be prompted to exit via the door in the OFFICE, leading into the next area, LAFAYETTE STREET.

LAFAYETTE STREET
Interactable objects:
- Front of Bakery
- Front of Aquarium

Interactable NPCS:
- Jestar (QUEST)

Jestar
Interacting with Jestar triggers initial introductory dialogue and gives the player an optional objective to search for and obtain his uniform from within the AQUARIUM. This NPC appears in civilian clothes in his pixel and talk sprites. If the player obtains the uniform and returns to Jestar, new dialogue is triggered as well as a fade in and fade out switching out the civilian sprites for his clown costume sprites. 
This new dialogue includes branching options for the player to choose between.

(Note to self, ask Jack if having the dialogue branch completed can then remove the option to repeat the dialogue and then instead trigger generic text when attempting to interact with the NPC again) 

BAKERY
Interactable objects:
- Counter
- Lost and Found Box (QUEST)
- Shelf
- Table
- Door to Aquarium

Interactable NPCS:
- Briar (QUEST)

Lost and Found Box
If the Lost and Found Box is first interacted with while Briar is in the bakery, generic text plays which ends with a note to the player that they should return to it once Briar has left the area. 
If the Lost and Found Box is then interacted with once Briar has left the area (triggered by completing dialogue with her), new generic text plays linking it to evidence. 
If the Lost and Found box is first interacted with after Briar has already left the premise, generic text plays linking it to evidence immediately, with no need to return to it. 

Briar
Interacting with Briar triggers dialogue with branching options for the player to choose from. 

ALLEYWAY
Interactable objects:
- Bakery back door (add in inky)
- Aquarium back door (add in inky)
- Fence (QUEST)
- Breaker (QUEST)
- Dumpster (PUZZLE)
- Cardboard Box 

Interactable NPCS
- N/A

Fence
Interacting with the Fence prior to entering the AQUARIUM triggers generic flavour text. 

Interacting with the Fence after entering the AQUARIUM and being notified that the breaker needs to be accessed to switch on the power triggers additional text that prompts the player to find a key. 

Interacting with the Fence after obtaining the key unlocks the breaker area. 

Breaker
Interacting with the Breaker notifies the player that the lights in the AQUARIUM are now on. Re-entering the AQUARIUM results in the assets being changed to the fully lit version of the area.  

Dumpster
Interacting with the Dumpster triggers the SLIDING PUZZLE. Completing the sliding puzzle results in evidence pixel art appearing on the map and generic text being triggered.

STORAGE ROOM
Interactable objects:
- Locker
- Flour

Interactable NPCS:
- N/A

Before begin able to directly access the Aquarium, the player is forced to complete the MAZE PUZZLE. Upon completing said puzzle, they are brought into the storage room, which then leads into the Aquarium rooms. 

AQUARIUM
Interactable objects:
- Corpse
- Police Tape
- Fish Tank
- Stage
- Chairs
- Clown Costume

Interactable NPCS:
- N/A

ANDRONE STREET

Interactable objects:
- Front of Yacht Club
- Front of Cafe
- Box Cutter

Interactable NPCS:
- Dakota (QUEST)
- Briar (QUEST)

Dakota 
Interacting with Dakota triggers dialogue with branching options for the player to choose from. 
If the player has interacted with the Fence prior to interacting with Dakota, generic text will automatically play when on Adrone Street prompting the player to speak with him again to access the key for it. 
If the player has not interacted with the Fence prior to interacting with Dakota, generic text is triggered when interacting with him again until the Fence has been interacted with and the player returns to Androne Street. 

Briar
Briar does not appear on Androne Street until the following interactions have been triggered
- (double check list on inky)
- Briar in Bakery
- Box Cutter
- 
- 
-  
Interacting with Briar triggers the date segment: a fade out which then fades in to a background of the cafe interior instead of Androne Street, and a chain of dialogue with multiple branching options. 

Once the date segment is completed, the player is prompted to return to the end of Lafayette Street to return to the Office. 

OFFICE (return)
Interactable objects:
- Corkboard (PUZZLE)

Corkboard
Interacting with the Corkboard triggers generic flavour text followed by the WIRES PUZZLE. 
Completing the puzzle results in generic text concluding who the killer is and presenting the player with one final branching option, turning in the culprit or letting them go. 
Each branch has generic text describing the player’s chosen ending, completing the game.
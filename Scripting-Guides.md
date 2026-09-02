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

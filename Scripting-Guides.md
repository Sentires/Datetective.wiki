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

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
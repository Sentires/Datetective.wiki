# Quest Scripting
Quests are a way for us to track and assign various tasks or objectives in the game.

## Quest Point
Quest Points hold a QuestInfo reference, having some way to directly influence that quests' state for the player.
Being intentionally placed in scenes, these will subscribe to the OnQuestStateChange event, ignoring changes that don't contain the same ID as the referenced QuestInfo.
Possible implementations could include trigger zones and event listeners. 

## Quest Goal
Quest goals are instantiated for their parent QuestInfo asset to track different implemented conditions depending on the class. Once their purpose is fulfilled, a QuestGoal will destroy itself.
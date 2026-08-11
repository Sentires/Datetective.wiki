* Tech Lead - Jack
* Design Lead - Alana 

# Reporting Bugs
When reporting bugs, use the template below:
```

**Describe the bug**

A clear and concise description of what the bug is.

**Version**
- In which version/build of the game did this happen?
(your builds should be somehow labelled - possibly just exe name)

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Desktop System (please complete the following information):**
- OS: [e.g. Windows10, Windows8.1, MacOSX]

**Additional context**
Add any other context about the problem here.

```

# Setting up Unity
Our unit already provides a guide for the software(s) needed for this, so I suggest following that:
```
Unity 2022.1.7:
-
The easiest way to install this is to install Unity Hub - this allows you to easily have multiple versions of Unity installed. Get it from here: https://unity3d.com/get-unity/download
Then browse to the download page for all versions of Unity, and click on the green Unity Hub button next to 2022.1.7: https://unity3d.com/get-unity/download/archive 
When installing, you want to install the editor, the documentation, and build support for whichever platform you're on - windows, mac etc. You don't need anything else - for instance you don't need Visual Studio as you'll be using the smaller, cut down Visual Studio Code.


Code Editing Software:
-
Recommended: Visual Studio Code: https://code.visualstudio.com/
Optional: Notepad++: https://notepad-plus-plus.org/download/v7.5.8.html

Version Control:
-
Github Desktop: https://desktop.github.com/
```

Avoid using a different version of Unity unless the tech lead tells you otherwise. 

# Using the Unity repository
GitHub Desktop allows for us to add, remove and modify parts of the game by interacting with the dedicated Unity repository.

When you open and use the repository in Unity (or make changes in the folder itself), it typically results in one or more 'changes' depending on how many files were modified. Navigating to the GitHub Desktop app will reveal a list of 'changes' you've made to the left. Clicking on an item's check-box allows for you to pick what changes you'd like to 'commit'. To commit, you need to provide a named summary (required) and a description (context preferred), allowing for you to then click 'commit to main'. Your commits get stored on your PC until you click the button labelled 'push origin', so always double check that you've done so. If the repository itself changes (due to somebody else pushing changes), you'll be prompted to pull/fetch. Any discrepancy between the main fork (the repo you cloned) and your cloned files will be listed as a change, so make sure you pull changes to avoid losing or overwriting work.

Due to the collaborative nature of our project, you should always alert others when you intend on modifying files and pushing changes. If two people modify and push the same file, the second person will experience a 'conflict' that needs to be resolved. For complex file types like art, scenes and prefabs, this usually results in somebody losing their work. Use the game-repo-activity channel to inform others if a folder/file is currently being worked on.

Before you commit changes, ALWAYS double check what items you've selected for the check-boxes. Most people in the team will only add, remove or modify specific files like art assets, therefore they should only select and commit those listed changes. It's especially important that you avoid committing changes to scenes, prefabs or Unity project settings unless you've been assigned that task. Feel free to ask the tech lead if you're unsure about what changes you should commit. For many assets/files and folders, you'll also see a '.meta' version. If your changed item is accompanied by one of these, you should select both. Unity relies on these .meta files to correctly interpret its accompanied file or folder.

# Unity folder structure
Most team members will only interact with the 'Assets' folder in file explorer or Unity, however subfolders can change as the project grows.
Currently (11/08/2026), you should know the following folders and their purposes:
* Art - Artwork/sprites, animations, materials, etc. Currently, we do not store map-related assets here.
* InkDialogue - Anything related to .ink narrative files.
* Prefabs - Mainly stores objects we've configured from scripts, assets and components. Avoid unless your task includes modifying these.
* Resources - Currently used for script-relevant assets, most members can ignore this.
* Scenes - Game scenes are configured with maps, characters and a lot of other complex data. Avoid unless your task includes modifying these.
* Scripts - C# scripts and other niche code/configs.
* Tilesetter - Used to import raw RPG maps from Tilesetter. These files typically get derived into map prefabs, so consult with our designed Unity developers before removing or modifying these files.
* Settings - Various configs integral to the game's core functionality.
* TextMesh Pro - Various resources used for text fonts, shaders and emoticons.
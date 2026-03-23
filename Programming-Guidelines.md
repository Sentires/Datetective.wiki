# Programming Guidelines
## Overview
1. File Hierarchy
2. Namespaces

## File Hierarchy
C# files should be placed in either the Runtime or Editor folder depending on its purpose. Editor scripts only impact the Unity Editor experience, while Runtime scripts are included in the build. For the purposes of our assignment, all tools and systems made for our game will be under the 'TheDates' assembly.

## Namespaces
C# scripts included in the 'TheDates' assembly should always have, at minimum, 'TheDates.Editor' or 'TheDates.Runtime' as their namespace. For organisation, scripts will typically have an additional tag or two on the namespace depending on the 'system' and folder its found in. Examples are provided below. Some namespaces may be shortened in the future to avoid excessively long namespaces.
* TheDates.Runtime.General.Classes
* TheDates.Runtime.Dialogue
* TheDates.Editor.Drawers

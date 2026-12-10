# Testing

## Tests Overview

This page will contain all the documented tests for the project for both on physical mobile devices as well as in the editor. Tests will have all appropriate data recorded with them.

## Test #1

### Device Details

Device: iPhone 18 Pro Max.  
Processor: Apple A20 Pro.  

Screen Size: 6.9 inches.   
Resolution: 2868 x 1320.   
Pixel Density: 460 PPI. 

### Test Description

A general test to see if all new tower features are working correctly on mobile. This is mainly to check if any existing systems were affected by new changes.

### Outcome

All features work as expected as well as new haptic responses that were added. Some visual and one significant bug occurred. The level complete screen appears when the last wave begins rather than upon completing it.

### Defects

The button to reveal the tower panel for placing towers is obstructed by the dynamic island (iPhone camera cutout) when playing in that specific device orientation. Level completion is displayed before the level is complete.

## Test #2

### Device Details

Device: iPhone 18 Pro Max.  
Processor: Apple A20 Pro.  

Screen Size: 6.9 inches.   
Resolution: 2868 x 1320.   
Pixel Density: 460 PPI. 

### Test Description

Testing on a physical device to see if toggle haptics option functions as expected. Additionally, test how new sprite and adjusted UI layout look on mobile.

### Outcome

Haptics can be toggled in the settings panel which works as expected allowing the player to pick a preference. New assets and UI looks great on mobile and all fits within the safe area and aspect ratio.

### Defects

The game can be viewed in portrait mode which is not an intended way to play, the game does not function properly this way. Some UI doesn't look stylistically seamless with the screen that is outside the safe area.

## Test #3

### Device Details

Device: iPhone 18 Pro Max.  
Processor: Apple A20 Pro.  

Screen Size: 6.9 inches.   
Resolution: 2868 x 1320.   
Pixel Density: 460 PPI. 

### Test Description

Testing if the game handles losing focus correctly. The game should automatically pause when minimised or something overlaps it (like iOS control centre).

### Outcome

The game pauses as expected in different unfocused scenarios. When the control centre or notification screen is pulled down the game is paused. When the game is swiped up to see the different applications it also pauses. The game is visibly paused upon returning to the game.

### Defects

No unexpected defects occurred, however the game does not currently address when the game is force closed during gameplay.


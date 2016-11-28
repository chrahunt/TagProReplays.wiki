Manual tests to be carried out as-needed:

Record some replays with other players in it on various maps with powerups, rolling bombs, juke juices.
- 10 of them across 3 games

Record replay after changing duration from default
Record replay after changing record key.
Record replay after changing FPS.

Import some replays
- successfully import 40 replays
- successfully import 200 replays

Export some replays
- export 1 - validate the text content
- export 5 - validate the zip

Rendering
- Render a short replay and make sure it looks ok
-- Make sure the menu reflects the rendering status in real time
-- When the rendering is finished it should end with a check
- Render multiple short replays and ensure they do the above in sequence.
- Render a long replay and ensure that no error occurs

Menu interface:
Movie download
- The downloaded movie should be playable and the same one that was clicked on in the menu

Replay deletion
	- Replay should be deleted, removed from menu, and not come back on refresh.
		○ Metadata should be removed from the background page local storage
		○ No error should be present on the background page

Replay sorting
	- make sure sorting works with replays on the relevant facets

Replay renaming
- rename replay from the main menu, the relevant line should be replaced with the new name

Setting textures
- Try to set combinations of textures in the settings texture picker
- After setting a custom texture, ensure it shows up in the previewer when the 'use custom textures' box is checked. - FAILED, duplicate
- Make sure custom textures show up in rendering.

Setting settings
- After setting some settings they should persist on page refresh.
-- record key, FPS, duration, 
- Settings should persist across tagpro server websites.

Rendering with textures
Viewing with different textures

Actual replay recreation:
- player spawns should show up
- players that switch teams should be the correct color

Replay list interface
- shift-click selection

Replay menu
- The menu with no replays should have a 'no replays' message displayed
- Importing a replay into an empty menu should remove the message and display the imported replay
- Deleting all replays should display the 'no replays' message

Replay previewing
- It should be possible to preview a replay
- Replay preview should be a consistent and realistic speed
- preview an imported replay
- preview a saved replay
- Using different options
-- show spin
-- show splats
-- show clock and score
-- with custom textures

Replay preview interface
- Deletion of a replay should work the same as deletion of the single replay.
- Previewer interface should allow:
-- Clicking the middle of the progress bar should pause the replay and pressing play again should restart it
-- Playing cropped replay with neither start nor end selected explicitly
-- Cropping replay
-- Cropping and replacing replay
--- with new name
--- overwriting old
-- Renaming replay

Recording:
- Using record key
- Using record button
- Recorded replay should have duration set in settings
- Recording should not happen if extension is disabled
- Recorded replay should trim off beginning from pre-game
Pressing and holding the recording hotkey should only record on initial keypress

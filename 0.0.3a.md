# Changelog | 0.0.3a

## New Features
- Added all missing UI elements from the Banjo pause menu (e.g., Jiggys, Mumbo Tokens).
- Introduced a new cutscene when entering Gruntilda's Lair.
- Reworked Main Menu scene with new random music rotations and visual changes.
- Fully functional save/load system implemented in the backend.
- Transition system between maps now works seamlessly without loading screens.
- Reworked Main Menu loading system; both Continue and New Game options are fully functional.
- Added all Bottles' mole hills in Spiral Mountain and more trees.
- New moves added: `C + attack`, `C + mouse wheel down`, `C + mouse wheel up`.
- 4-player split screen option with fixed Y-axis on controllers.

## Updates
- Half reworked Mumbo's Mountain with new textures and some models.
- Fixed enemy AI follow/movement speed to synchronize with animations.
- Added pushback to the player from enemies via Rigidbody script.
- Fixed Banjo's health value and AI's health value.
- Skybox now works for all levels that utilize it.
- Topper, Bawl, and Cauliwobble now have mostly correct AI with animations.
- Correct player respawn per level if death occurs with lives remaining.
- Fixed all teleportation issues between maps (SM-GL1/GL1-SM/GL1-MM/MM-GL1).
- Added all the MM items into the spawns (e.g., Notes, Mumbo Tokens) which now work with the UI and save/load system.

## Bug Fixes
- Fixed Cauliwobble honeycomb spawner in Spiral Mountain.
- Fixed isClimbing script from always running up walls.
- Addressed issues with water mechanics.
- Fixed various issues related to map teleportation.

## Ongoing Work
- Dialogue systems for new zones.
- NPCs, triggers, and objects for Mumbo's Mountain (MM).
- NPCs, triggers, and objects for Gruntilda's Lair (GL1).
- Music triggers in sub-zones.
- Swimming animations and player controller.

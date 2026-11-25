# Incompatibilities

## Sounds

Mount Frost Walker crashes the game while the Sounds mod's Frost Walker sound is on. Freezing a circle of water starts that sound many times at once.

Turn that sound off. The ice still freezes, and it still melts.

In the Sounds mod settings, open World and turn off Frost Walker.

Or open `config/sounds/world.json` and set `"shouldPlay": false` inside `frostWalkerSoundEffect`.

Putting `minecraft:frosted_ice` on the ignored-blocks list leaves this sound on.

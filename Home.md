This is the to-do list for Camoto.  If you find anything that's incomplete or doesn't work yet, please add it to this page so we don't lose track of it!

## General ##
These issues are not specific to any games.

- **[High] There is no standalone editor that can load files outside of a game.**
- There is no palette editor.
- There is no B800 (text screen) editor.
- There is no sound editor.

#### Music ####
- **[High] PCM instruments cannot be edited, and attempting to create a new one crashes the Studio.**

## Game-specific ##
#### Duke Nukem I ####
- Tiles aren't yet mapped completely.
- **[Easy] Studio prompts to open each tileset as the format isn't identified correctly.**
- Backdrops won't open, because the header bytes indicate there are zero tiles.  Create a new type `duke1-drop` based off `ccaves-sub` to override this.  Or create a special image type similar to `CosmoBackdropImageType` so the resulting single image can be used as a map backdrop in the level editor.
- Sound effects cannot be opened (Studio) or edited (libgamemusic).

#### Duke Nukem II ####
- Images for map actors are not drawn, and show up as question marks.
- Teleporters (e.g. E1L1) cannot be edited.
- [Low] Map backdrop is fixed and shrunk to fit, rather than being parallaxed (if that option is set in the map file.)
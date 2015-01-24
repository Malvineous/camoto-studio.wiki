This is the to-do list for Camoto.  If you find anything that's incomplete or doesn't work yet, please add it to this page so we don't lose track of it!

## General ##
These issues are not specific to any games.

- **[High] There is no standalone editor that can load files outside of a game.**
- There is no palette editor.
- There is no B800 (text screen) editor.
- There is no sound editor.

#### Music ####
- **[High] PCM instruments cannot be edited, and attempting to create a new one crashes the Studio.**
- IMF, MIDI and other non-tracked files need to be optimised on load so that each note is as close as possible instead of hundreds of "rows" apart.
- Map MIDI channel aftertouch to/from note volume commands
- Add test to confirm saving a song with identical patches (only differing in .rhythm flag) get merged into the one entry.

#### Tilesets ####
- Need to be able to right-click on a tile to export or replace it, so you don't have to do that to the whole tileset.
- Need to be able to insert and delete tiles.
- **[Easy] Cosmo Actors tileset has background transparency, but the tileset viewer doesn't show them as transparent.**

## Game-specific ##
#### Cosmo's Cosmic Adventures ####
- **[Easy] Studio prompts about actor tilesets possibly being in the wrong format, but they all load fine.**
- Some actor images are wrong (start of E1L1).
- Player start point shows up as question mark - should be handled as generic start point.
- **[Easy] Actors all appear one tile too low.**

#### Duke Nukem I ####
- Tiles aren't yet mapped completely.
- **[Easy] Studio prompts to open each tileset as the format isn't identified correctly.**
- Backdrops won't open, because the header bytes indicate there are zero tiles.  Create a new type `duke1-drop` based off `ccaves-sub` to override this.  Or create a special image type similar to `CosmoBackdropImageType` so the resulting single image can be used as a map backdrop in the level editor.
- Sound effects cannot be opened (Studio) or edited (libgamemusic).

#### Duke Nukem II ####
- Images for map actors are not drawn, and show up as question marks.
- Teleporters (e.g. E1L1) cannot be edited.
- [Low] Map backdrop is fixed and shrunk to fit, rather than being parallaxed (if that option is set in the map file.)

#### Major Stryker ####
- No level editor.
- Files from epsiodes 2 and 3 need to be added to the XML, along with all levels from episode 1.

#### Trugg ####
- mus-dsm-dsik: Implement pitch bends

#### Vinyl Goddess From Mars ####
- Music: When a tom-tom note is played, the frequency must be immediately updated on the other three single-operator percussive channels.  Currently the pitch is not updated until the next notes are played, so the hi-hat and snare may sound incorrect on songs that use the tom-tom.
- Handle default melodic and percussive instruments if we can find a song that uses them.  Maybe make decode-midi start with patch 255 instead of patch 0 so it's clear when no patch has been set.
- Figure out the correct default percussion pitch.  [The docs](http://www.shikadi.net/moddingwiki/AdLib_MIDI_Format) say two octaves below middle-C for tom+cymbal, and seven semitones above that for hihat/snare, but that doesn't sound the name.  Vinyl's crush.mus comes out at 0.147Hz (OPL block 0 fnum 3) for the hihat/snare which is definitely not seven semitones above two octaves below middle-C...

#### Word Rescue ####
- Actors all appear too low - looks like the coordinates are of the bottom of the images rather than the top.
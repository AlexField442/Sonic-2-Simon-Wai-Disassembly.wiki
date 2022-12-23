Generally, you should be using MainMemory's program [SonLVL](http://info.sonicretro.org/SonLVL) for level editing, as INI files are packed within the disassembly and allow near-complete editing of every level (excluding, currently, objects for Dust Hill and Chemical Plant). However, in the off chance you aren't able to use the tool (e.g. not using Microsoft Windows or are unable to use the latest .NET version), you can refer to here for hex editing.

## Layout Editing
At this point, _Sonic 2_ still uses the same layout engine as _Sonic 1_, meaning much of the principle regarding it is the same.
* Every single layout begins with what I'm calling a "layout header", which specifies the "width" and "height" of the level; that is, how many chunks per row to load, and how many rows to have. For example, inputting **03 02** would make the game load 4 chunks horizontally, and three chunks vertically (since the game also considers **00** a valid number).
* After that is a simple string of values that represent every individual chunk (128x128 region); with the above code, to produce the intended result, you'd follow that up with a string of 12 hex values (e.g. **00 01 02 03 04 05 06 07 08 09 0A 0B**), which loads all the chunks wanted.
* Uncompressed in data, with separate foreground and background data.

Of note, the prototype will, by default, repeat the level data once it ends when it loads the it into RAM, which is done to prevent backgrounds from degrading the further the player progresses through the level (e.g. Hidden Palace).

The final game drastically changed the system, likely for space optimization; the header system is gone, meaning each layout file has to be 8192 bytes (128 bytes dedicated to one of the 32 rows, as well as foreground/background data being interleaved with each other every row). However, to make up for it, each stage is compressed with Kosinski, meaning repeating data can easily be shrunk down and result in a smaller file size.

## Object Editing
## Ring Editing
The ring coding by this point nearly matches the final game, barring the missing "perfect" feature (in which the game rewards you 50,000 points for collecting all the rings in an act); as a result, the format is the same as the final, and is as follows:
* Each set of rings are represented via four bytes; the first two are dedicated to the X position, and the third and fourth are dedicated to both the ring "set" (bit 1), and the Y position (bits 2-4).
* Every file MUST end with **FF FF 00 00** to prevent the ring manager from overflowing into further ring data.

Each level can, at most, support up to 255 rings (obviously not including ring monitors or rings dropped when hit). Although not related to the format, the rings object (Obj25) still has some leftover spawning code from _Sonic 1_, despite being now useless.
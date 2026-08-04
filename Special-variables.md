# Description and usage

In addition to the variables that you declare in the `volatile` and `persistent` code sections,
some special built-in variables are also available. In general, they may be used just like declared
variables; however, some are read-only. Attempting to write to a read-only special built-in variable
may or may not result in an error in the gqc compiler, but the write attempt will have no effect for 
read-only variables.

Special variables follow a particular pattern: they are all capital letters, they start with `GQI`
for `int` types, and they start with `GQS` for `str` types.

# Special variables

## Special `int` variables:

* `GQI_GAME_ID` (**read-only**) - the numeric ID of the game
* `GQI_PLAYER_ID` (**read-only**) - the numeric ID of the player/badge
* `GQI_MENU_ACTIVE` - `1` if a menu is open, `0` if no menu is open. Setting it to `0` will close
  a menu that's already open, without triggering the menu event; however, changing it from `0` to `1` 
  will trigger **undefined** behavior. Don't do it.
* `GQI_GAME_COLOR` - The integer color value of the cartridge (see explanation below). It's writable,
  but please don't write to it unless you have a very specific and interesting reason to do so.
* `GQI_BGANIM_X`, `GQI_BGANIM_Y`, `GQI_FGANIM1_X`, `GQI_FGANIM1_Y`, `GQI_FGANIM2_X`, `GQI_FGANIM2_Y` - The positions
  of the background animation and two available foreground animations, respectively. X is the horizontal distance from
  the left of the screen, and Y is the horizontal distance from the top of the screen. All animation position values are 
  reset to 0 during stage transitions.
* `GQI_FGMASK1_X`, `GQI_FGMASK1_Y`, `GQI_FGMASK2_X`, `GQI_FGMASK2_Y` - The positions of the two available foreground
  masks (`play fgmask(1)` / `play fgmask(2)`), which pair with `GQI_FGANIM1_X/Y` / `GQI_FGANIM2_X/Y` respectively to
  composite a masked sprite. Reset to 0 during stage transitions.
* `GQI_LABEL1_X`, `GQI_LABEL1_Y`, ... `GQI_LABEL4_X`, `GQI_LABEL4_Y` - The positions of the corresponding labels, if set. Reset to 0 during stage transitions.
* `GQI_LABEL_FLAGS` - A bitfield of configuration options for the labels. The least significant byte is for label 1 and the most significant byte is for label 4. Reset to 0 on stage transitions.
* `GQI_FW_VERSION` (**read-only**) - the running firmware's version number, or `0`/undefined on the original 2024
  fleet firmware. Don't read this directly — call the `fw_version()` operator instead, which handles detecting
  whether the running firmware populates this variable at all. `gqc` refuses to compile a write to it.

### `GQI_GAME_COLOR` values

* 0 - unassigned
* 1 - black
* 2 - white
* 3 - red
* 4 - orange
* 5 - yellow
* 6 - green
* 7 - blue
* 8 - purple
* 9 - cyan
* 10 - pink
* 11 - brown
* 12 - dark gray
* 13 - gray

## `GQI_LABEL_FLAGS` bit values

* `BIT0` (`1`) - Text color (1 = white, 0 = black)
* `BIT1` (`2`) - Opacity (1 = opaque, 0 = transparent)
* `BIT2`-`BIT7` - Reserved

So, to set label 2 to white text with transparent background, you would run:

```
GQI_LABEL_FLAGS = GQI_LABEL_FLAGS & ~(255 << 8); // Clear the flags for label 2
GQI_LABEL_FLAGS = GQI_LABEL_FLAGS | (1 << 8); // Set BIT0 in the LABEL2 byte to 1
```

## Special `str` variables

* `GQS_GAME_NAME` - name of the current game (defined in the game definition block)
* `GQS_PLAYER_HANDLE` - the player-supplied name/handle of the badge holder
* `GQS_LABEL1`, `GQS_LABEL2`, `GQS_LABEL3`, `GQS_LABEL4` - When these special variables hold non-empty string values, a label containing that string is drawn at the coordinates set by the corresponding (`GQI_LABELn_X`, `GQI_LABELxY`) values. Cleared during stage transitions.
* `GQS_TEXTMENU_RESULT` - The result of the most recent text entry by the player, available in a `menu` event invoked by a `textmenu`.
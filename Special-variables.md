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
* `GQI_MENU_ACTIVE` - `1` if a menu is open, `0` if no menu is open. Setting it to `0` will close
  a menu that's already open, without triggering the menu event; however, changing it from `0` to `1` 
  will trigger **undefined** behavior. Don't do it.
* `GQI_GAME_COLOR` - The integer color value of the cartridge (see explanation below). It's writable,
  but please don't write to it unless you have a very specific and interesting reason to do so.
* `GQI_BGANIM_X`, `GQI_BGANIM_Y`, `GQI_FGANIM1_X`, `GQI_FGANIM1Y`, `GQI_FGANIM2_X`, `GQI_FGANIM2_Y` - The positions
  of the background animation and two available foreground animations, respectively. X is the horizontal distance from
  the left of the screen, and Y is the horizontal distance from the top of the screen. All animation position values are 
  reset to 0 during stage transitions.
* `GQI_LABEL1_X`, `GQI_LABEL1_Y`, ... `GQI_LABEL4_X`, `GQI_LABEL4_Y` - The positions of the corresponding labels, if set. Reset to 0 during stage transitions.
* `GQI_LABEL_FLAGS` - A bitfield of configuration options for the labels. The least significant byte is for label 1 and the most significant byte is for label 4.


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

## Special `str` variables

* `GQS_GAME_NAME` - name of the current game (defined in the game definition block)
* `GQS_PLAYER_HANDLE` - the player-supplied name/handle of the badge holder
* `GQS_LABEL1`, `GQS_LABEL2`, `GQS_LABEL3`, `GQS_LABEL4` - When these special variables hold non-empty string values, a label containing that string is drawn at the coordinates set by the corresponding (`GQI_LABELn_X`, `GQI_LABELxY`) values. Cleared during stage transitions.
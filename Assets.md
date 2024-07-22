# Assets

In GameQueer, **assets** are pre-defined game components that may be referenced from anywhere
in the game logic. There are three types:
* Animations (visual sequences displayed on the OLED display)
* Light cues (color patterns displayed on the LEDs beside the display)
* Menus (Multiple-choice options available with a configurable prompt)

Animations are created as video files that can be read by ffmpeg. The GameQueer compiler
will automatically convert these video files into a format that can be displayed on the badge.

Light cues are created as text files that describe the colors and patterns of the LEDs. The
GameQueer compiler will read these text files and convert them into a format that can be
displayed on the badge.

Menus are defined entirely in the `.gq` game code file. They specify up to 6 choices that may
be selected by the player. Each menu choice has a `str` label, displayed on the screen and 
selectable by the player, and an `int` value, which is not displayed but is available to the
game code as `GQI_MENU_VALUE` once selected.
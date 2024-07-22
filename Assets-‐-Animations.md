Any path specification that can be processed by ffmpeg may be used as the source for an
animation. Extensive testing has only been done with .mp4 files, but other formats should
work as well. The GameQueer compiler will automatically convert the video file into a format
that can be displayed on the badge.

Place the source video file in the `assets/animations` directory of your workspace. Games
will reference animations by their filename, relative to that directory. For example, if
you create `assets/animations/test.mp4`, you can import it in a game source file as
`test.mp4`. If you create `assets/animations/subdir/test.mp4`, you can import it as
`subdir/test.mp4`. Multiple games (and, in fact, multiple animations within a single game)
can reference the same animation file.

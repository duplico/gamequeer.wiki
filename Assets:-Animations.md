Any path specification that can be processed by ffmpeg may be used as the source for an
animation. Extensive testing has only been done with .mp4 files, but other formats should
work as well. The GameQueer compiler will automatically convert the video file into a format
that can be displayed on the badge.

Place the source video file in your game's own `<name>/assets/animations` directory (each
game is self-contained at `<name>/<name>.gq` alongside its own `assets/`, not a shared
directory across the workspace). Games reference animations by their filename, relative to
that directory. For example, if your game is `foo/foo.gq` and you create
`foo/assets/animations/test.mp4`, you can import it in `foo.gq` as `test.mp4`. If you create
`foo/assets/animations/subdir/test.mp4`, you can import it as `subdir/test.mp4`. Multiple
animations within a single game can reference the same animation file; two different games
each keep their own separate copy under their own `assets/`, even if the source content is
identical.

There are two options for source files. If the file has the extension `.bmp`, `.jpg`, or
`.png`, then it will be treated as a single image displayed for a customizable duration.
Otherwise, the file is assumed to be a video animation, and it will be sent to ffmpeg. If
ffmpeg cannot process the file, there will be an error.

The asset section for animations looks like this:

```
animations {
    foo <- "foo.gif"; // Animated gif with default options

    bar <- "bar.mp4" { // Video file, with custom options
        dithering := "sierra2_4a";
        frame_rate = 25;
        w = 128;
        h = 128;
    }

    baz <- "baz.bmp" { // Single frame animation
        duration = 100; // 1 second
        w = 64;
        h = 128;
    }
}
```

Animations take the following parameters, all optional:

* `dithering` (`str`) - The dithering algorithm to use. Defaults to `"none"`. Note that if the input file is a static image, the only permitted algorithms are `none` and `floyd_steinberg`. The complete list of supported algorithms for video animations is:
  * `bayer` (unsupported for single-frame animations)
  * `heckbert` (unsupported for single-frame animations)
  * `floyd_steinberg`
  * `sierra2` (unsupported for single-frame animations)
  * `sierra2_4a` (unsupported for single-frame animations)
  * `none` (default)
* `frame_rate` (`int`) - The frame rate to use for the generated animation. It should be a factor of 100, or else it will be rounded to the nearest factor of 100. Default is `25`. Ignored for single-frame animations.
* `w` and `h` (`int`) - Width and height of the generated animation. If you include one, it's recommended (but not required) to use both.
* `duration` (`int`) - Only allowed for single-frame image sources. The duration, in 10ms system ticks, to display the image before the animation "ends." Defaults to `100` (1 second). Ignored for video animations.
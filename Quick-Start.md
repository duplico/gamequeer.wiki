# Quick start for game dev environment

This guide assumes you want to use VS Code on Windows 11 with WSL2, and that your WSL2 installation supports X11.

## Install dependencies

* Install WSL2: `wsl --install`
* Install Ubuntu (or your distro of choice): `wsl --install Ubuntu`
* Install Docker with the WSL2 backend following the instructions at https://docs.docker.com/desktop/wsl/
* Install other package dependencies in WSL2: `sudo apt install ffmpeg make git`

## Clone the gamequeer repository

```
cd $HOME
git clone git@github.com:duplico/gamequeer.git
```

## Build the dev container and important tools inside it

```
cd gamequeer
make all
```

## Create a game development workspace for yourself

First, activate the dev container:

```
make builder-run
```

Now, inside the container, create your game dev workspace:

```
python -m gqc init-dir game-workspace
```

## Check that it opens properly in VS Code

Quit the container and open the project in VS Code.

```
exit # Quit the container
code $HOME/gamequeer # Or whatever path you chose
```

You may need to install the "Dev Containers" extension, from Microsoft. Do that first.
That may be auto-suggested.

Then, in the bottom right, you may see a popup:

![image](https://github.com/user-attachments/assets/5b11f287-b4fa-4cf9-b25d-9cb71e45ebf3)

Click "Reopen in Container".

If that doesn't appear, press CTRL+SHIFT+P (or your platform's equivalent to open the
command palette) and enter `>Dev Containers: Reopen in Container` (note: the `>` will
likely be pre-populated).

## Build and run an example game

In the root project directory, you'll find an `examples` directory, which contains some sample games and assets. We'll look at the sample game called `tutorial_1.gq`, a self-contained game directory located at `examples/tutorial_1/tutorial_1.gq`.

Let's try compiling that game. You can either use the Terminal in VS Code, or your own terminal emulator. Regardless, make sure you're inside the dev container. This will happen automatically after running "Reopen in Container" in VS Code. You can also run `make builder-run` from the root of the gamequeer repository to open a command line in the dev container.

```
# (inside the container)
cd /workspaces/gamequeer/examples

# Run EITHER this make command, which builds every example game (including tutorial_1):
make

# OR this python command, which builds just tutorial_1 (this is what make runs under the hood):
python -m gqc compile tutorial_1/tutorial_1.gq -o build/tutorial_1
```

After the game is compiled, notice that it has placed some intermediate artifacts in the `examples/build` directory. `examples/build/assets` includes some cached intermediate forms of the animations. `examples/build/tutorial_1` contains two files: `map.txt`, which shows a detailed overview of the generated memory layout; and `tutorial_1.gqgame`, which is the binary image of the compiled game.

Now, let's try running the game! NOTE: Running the container via the `make builder-run` command has a higher likelihood of the graphics display working. You may need to adjust your X permissions, for example by running `xhost +` on your host Linux environment (which is normally a bad practice, but can help with testing).

```
gamequeer build/tutorial_1/tutorial_1.gqgame
```

This should result in a tiny 128x128 window popping up and showing some black and white animations!

![image](https://github.com/user-attachments/assets/7b5e2afb-370a-438b-854c-edcca510fde4)

Use your keyboard to send emulated input!

* Keyboard `L`: A button
* Keyboard `K`: B button
* Keyboard `A`: Rotate the d-dial left (counterclockwise) one click
* Keyboard `D`: Rotate the d-dial right (clockwise) one click
* Keyboard `S`: Click the d-dial like a button

In this particular game, you have 10 seconds to press the "A" button (`L` on the keyboard) as many times as you want. Each time you hit A, you get a point, and a black and white LED lighting cue plays on the edges of the screen.

After 10 seconds, a timer fires and transitions the game to a new stage, which shows a menu. Choose the menu option with left/right, and use the A button to select. If you select `Yes`, the game will restart. If you select `No`, it will stay in the heart animation game over screen.

# Troubleshooting

## Docker issues

If you see:

```
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.

For details about using Docker Desktop with WSL 2, visit:

https://docs.docker.com/go/wsl2/
```

Then make sure Docker Desktop is running, and that Docker Desktop is configured to use WSL2 (the default), in Settings > General > Use WSL 2.
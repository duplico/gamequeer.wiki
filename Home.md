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

Quit the container and 

```
exit # Quit the container
code $HOME/gamequeer # Or whatever path you chose
```

In the bottom right, you should see a popup:

![image](https://github.com/user-attachments/assets/5b11f287-b4fa-4cf9-b25d-9cb71e45ebf3)

Click "Reopen in Container".

# Create a simple game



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
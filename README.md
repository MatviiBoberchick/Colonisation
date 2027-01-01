# Colonisation

**v0.1.0-beta.1 · Linux**

The Royal British Cat Fleet has landed on your keyboard. Five British grey cats
take turns claiming your terminal to the sound of *The British Grenadiers*.
The takeover lasts 30 seconds. Press **Esc**, **q** or **Ctrl+C** to reclaim
your terminal at any time.

## Quick start

On Arch Linux, install the dependencies and open Kitty.

```sh
sudo pacman -S --needed git python python-pillow kitty mpv
```

Clone the first beta and run it inside Kitty.

```sh
git clone --branch v0.1.0-beta.1 https://github.com/MatviiBoberchick/Colonisation.git
cd Colonisation
./colonisation
```

On other Linux distributions, install Python 3 and Pillow 9.1 or later.
For a virtual environment, run `python -m pip install -r requirements.txt`
inside the activated environment. Audio is optional and uses mpv or ffplay.

## Controls and options

| Command | Effect |
| --- | --- |
| `./colonisation --duration 60` | Reach 100% in one minute |
| `./colonisation --mute` | Play the animation silently |
| `./colonisation --graphics kitty` | Force full-colour photos in a compatible terminal |
| `./colonisation --graphics blocks` | Render photos with coloured text blocks |
| `./colonisation --version` | Print the installed version |
| `./colonisation --help` | Show all options |

The animation shuffles the photos and places them around the screen.
Use at least 32 columns and 12 rows. At 54 columns and 26 rows, the header
also shows a Union Flag made of text characters. The final frame stays on
screen for 1.5 seconds before the original terminal returns.

## Run from any directory

From the project directory, create a symbolic link to the script.

```sh
mkdir -p ~/.local/bin
ln -s "$PWD/colonisation" ~/.local/bin/colonisation
```

If your shell cannot find `colonisation`, add `~/.local/bin` to your PATH.
In Fish, run `fish_add_path ~/.local/bin`. In Bash, add
`export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` and open a new shell.

## Media

The program reads lowercase `.jpg` files and the first `.wav` file next to
the script. Keep the files together if you move the project. Without a WAV
file or a supported player, the animation runs silently.

The supplied recording is tagged *The British Grenadiers fife and drum*
by Danny Stevenson.

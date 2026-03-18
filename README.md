# Docs

Read up fella.

> We will refer to games/apps as cabinets.

## How To Setup Andrew Arcade

Follow the steps carefully.

1. Download a [DietPi](https://dietpi.com/) image.
2. Flash the DietPi image onto a micro sd card using a tool like the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
3. Plug the micro sd card into your Raspberry Pi 5.
4. Connect periferals to the Raspberry Pi 5.
5. Boot up the Raspberry Pi 5.
6. Follow DietPi's instructions to setup your device.
    1. Make sure to setup an internet connection as it will be needed.
    2. You will only need to setup the root account, the setup script will handle creating the "arcade" user.
7. Login as root.
8. Execute the Andrew Arcade setup script by running:
```bash
curl -sSL https://raw.githubusercontent.com/Andrew-Arcade/driver/main/scripts/setup.sh | sudo bash
```
9. Boom! The device should automatically restart and launch into the driver app.

## How To Contribute Your Game

It is very simple to prepare your game as a cabinet for Andrew Arcade. You just have to follow these steps carefully.

1. Build your game for linux.
2. Place the build into a folder in your repo.
3. Create your cabinet's metadata.
    1. Make a new file "cabinet.json" in the root of your repo.
    2. Copy the template from below and modify it to match your game.
4. Add your repo to the ["cabinets.json"](https://github.com/Andrew-Arcade/driver/blob/main/cabinets.json) file in the driver's root folder.
5. Make a PR so maintainers can review your cabinet and make sure everything is setup correctly. If everything is good, we will accept your cabinet into Andrew Arcade!

<details>
  <summary>"cabinet.json"</summary>

    The driver will reference this metadata to display and run your cabinet correctly.

    template:

    ```json
    {
    "display_name": "Example Game",
    "description": "A fun example game for Andrew Arcade.",
    "icon": "icon.png",
    "launch": {
        "command": "./example-game.arm64",
        "arch": "arm64"
    }
    }
    ```

    | Field | Description |
    | ----- | ----------- |
    | `display_name` | Name shown in the launcher UI |
    | `description` | Short description shown in the launcher |
    | `icon` | Path to icon image, relative to app repo root |
    | `launch.command` | Command to execute to start the app, relative to app repo root |
    | `launch.arch` | Target architecture: `arm64` (native) or `x86_64` (runs via box64) |

</details>
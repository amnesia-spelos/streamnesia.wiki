## Installing Streamnesia

> ⚠️ It is recommended to do this on the latest [Steam version](https://store.steampowered.com/app/57300/Amnesia_The_Dark_Descent/) of Amnesia - The Dark Descent.

> ℹ️ To minimize errors, it is also recommended to [clean your game](https://youtu.be/4Vi-AcGFhJo).

- Download the [latest release](https://github.com/petrspelos/Streamnesia/releases) of Streamnesia for your operating system.

![Image showing where to download Streamnesia.](https://i.ibb.co/M1RzKb3/1.png)

- Extract the files from the archive into your Amnesia - The Dark Descent install directory.
    - It is recommended to use [7zip](https://www.7-zip.org/) to extract Streamnesia files.
    - You Amnesia directory is usually similar to `C:\Program Files (x86)\Steam\steamapps\common\Amnesia The Dark Descent`

- Depending on the [Streamnesia Mode](https://github.com/petrspelos/Streamnesia/wiki/modes) you want to run, additional setup may apply.

## Twitch Poll Setup

_If you'd like to integrate your Streamnesia with Twitch, the following setup applies:_

- It is recommended to use [OBS](https://obsproject.com/) as your Streaming software.
- Create a new Twitch account for your Streamnesia bot
- Get a **bot key** by logging into https://twitchapps.com/tmi/ **with your Bot Twitch account**.
- Run `streamnesia-twitch-payload.bat` in your Amnesia directory once to generate `bot-config.json`
- In your Amnesia directory inside the `streamnesia/` folder, edit the `bot-config.json` to fill in the following:
    - `BotApiKey`: The bot key generated in one of the previous steps
    - `BotName`: The username of your Twitch bot account
    - `TwitchChannelName`: The name of your Twitch channel where you're going to stream
# Using Streamnesia

> [!IMPORTANT]
> This guide assumes you have the latest version of Streamnesia installed.
>
> For installation & update instructions see [this guide](https://github.com/amnesia-spelos/streamnesia/wiki/setup).

## 1) Open Amnesia's installation directory

![streamnesia-gif-1](https://github.com/user-attachments/assets/81b4d5e1-e6e9-432d-a9eb-0368435d7f89)

## 2) Launch `streamnesia/Streamnesia.exe`

![streamnesia-gif-4](https://github.com/user-attachments/assets/4bd4d97e-c54b-473e-97c6-bb64e30f8bd8)

> [!NOTE]
> If you run into `Windows Protected your PC` popup, click "More info" then "Run Anyway"
>
> ![windows-protected-your-pc-2-462263610](https://github.com/user-attachments/assets/90de72ed-f07a-4c69-a1de-9243a6de2c2c)
>
> This is because Streamnesia is not signed with a developer certificate. We're working on that...


## 3) Open the UI in your browser

By default, Streamnesia hosts its UI on your [LAN](https://www.cisco.com/c/en/us/products/switches/what-is-a-lan-local-area-network.html) (same WiFi / cable internet connection).

This means you can access the UI from **any device connected to the same network**.

![image](https://github.com/user-attachments/assets/b4250369-49af-457e-af50-19695a882589)

> [!WARNING]
> The URL and QR code in the screenshot is only an example and will not open your UI
>
> **You need to go to the URL displayed in YOUR Streamnesia.exe**

You can open the UI from another device by either scanning the provided QR code or typing the provided local IP address and port (_red underline_) into your browser.

### What if my console doesn't generate a QR code?

In rare situations, Streamnesia fails to print the QR code and only displays general info messages:

![image](https://github.com/user-attachments/assets/81ba32ec-3a6a-484c-af82-01d9a9e8cfe2)

In such case you can still use the UI by going to [localhost:5000](http://localhost:5000).

If you would still like to use the UI from another device you're first going to have to find [your local IP address](https://windowsforum.com/threads/how-to-find-your-local-ip-address-in-windows-simple-steps-for-beginners.364142/#-the-simplest-way-using-command-prompt) and replace `localhost` with it before entering the URL into another device's browser.

### If everything went well, you should see a UI similar to this:

![image](https://github.com/user-attachments/assets/f860b840-620f-4728-8e86-bd6a6a71e778)


## 4) (optional) Twitch stream setup

> [!NOTE]
> Setting up twitch is best done on your PC as opposed to a phone, because you will have to open multiple web pages

- Go to settings

![streamnesia-gif-5](https://github.com/user-attachments/assets/ecefaee3-5ee7-4039-9c3c-528b5879524f)

- Open twitch token generator in a new tab

![streamnesia-gif-6](https://github.com/user-attachments/assets/f64414b8-bc13-4a9e-b66c-2579cd9a5df5)

- Select "Bot Chat Token"

![1](https://github.com/user-attachments/assets/b61c447e-e07a-4b0a-a502-0fc9dd521cf0)

- Log in and Authorize with your Twitch account

![2](https://github.com/user-attachments/assets/1256e895-993b-46b0-802a-bfe07fd97f38)

- Verify you're human

![3](https://github.com/user-attachments/assets/ded7a079-069b-45ec-9e1a-ec6133d4836e)

- Copy the Access Token Value

![4](https://github.com/user-attachments/assets/b2f7b113-ad53-49eb-94ed-5a646c717aa2)

> [!IMPORTANT]
> Do not share your access token with anyone! It's practically your password.

![image](https://github.com/user-attachments/assets/6503d181-21d8-498c-9ec8-736a3ba7b806)

- Paste your access token into the `Twitch bot API key` section
- Fill in `Twitch bot name` with the username of the account you used to generate the token
- Fill in `Twitch Channel` with the name after `twitch.tv/` of the channel where you will be streaming

> [!IMPORTANT]
> Remember to save your changes!
>
> ![streamnesia-gif-7](https://github.com/user-attachments/assets/15cbcfb1-c849-4326-8a83-d06419dc3b27)

- Return back to 'Home'

![streamnesia-gif-8](https://github.com/user-attachments/assets/897cf3b1-4cfe-45c0-b12f-20ec964520c9)

## 5) Load Payloads

> [!WARNING]
> Make sure the game is not running. Otherwise you payload assets won't load until you restart the game!

![streamnesia-gif-9](https://github.com/user-attachments/assets/983cc320-9dc6-4bcb-a816-e6866d63bc78)

## 6) Launch Amnesia: The Dark Descent

Launch the game your usual way. Either through Steam or by running Amnesia.exe

## 7) Connect Amnesia

With the game running and in focus, click the "Connect" button inside the "Connect Amnesia" widget of the UI's home screen.

The game must be running. This is why it's better to use another device for the UI.

![streamnesia-gif-10](https://github.com/user-attachments/assets/22f4d264-53f6-4237-8099-a76ed170cd8a)

## 8) If you aren't planning on streaming, launch Local Chaos and enjoy

If you are not trying to stream, click the `Start Local Chaos` button and start playing Amnesia.

By default, random payloads will execute every 20 seconds. You can change this behavior through Settings.

## 9) (optional) Connect twitch bot

If you're streaming on Twitch, now is the time to connect your twitch bot with the "Connect" button under the "Twitch bot" widget.

![streamnesia-gif-11](https://github.com/user-attachments/assets/3444acd4-4e39-4ad1-8678-ec60a93b9e50)

## 10) (optional) Setup OBS overlay

In order for your viewers to see the choices, set up your OBS overlay.

- In OBS add Browser source pointing to `localhost:5000/overlay`

> [!IMPORTANT]
> Do not forget the `/overlay` part

![streamnesia-gif-12](https://github.com/user-attachments/assets/f1ed2a18-d9f0-49ce-a74e-17462ee49eba)

- Set the resolution to `1920` by `1080` for smaller UI
- Alternatively, you can set it to `1280` by `720` for bigger UI

> [!WARNING]
> If you restart Streamnesia, you should refresh the browser source to connect to the currently running instance!
>
> ![streamnesia-gif-13](https://github.com/user-attachments/assets/e8bc4a12-51c4-4a91-99a3-1fb7c89d6761)

## 11) (optional) Start Twitch Chaos mode

Start the Twitch Poll mode by clicking `Start Twitch Poll` in the UI, then start playing.

![streamnesia-gif-14](https://github.com/user-attachments/assets/1f9df5f1-4f0c-4cd0-8045-f85e4a65ccee)

After this, your twitch viewers can view and vote for payloads displayed on screen.

There are more things your Twitch chat can do, for the full list see [Twitch Poll Features](https://github.com/amnesia-spelos/streamnesia/wiki/twitch-features).
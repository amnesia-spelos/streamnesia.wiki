# Twitch Poll Features

> [!NOTE]
> This guide assumes you have read [Installing & Updating Streamnesia](https://github.com/amnesia-spelos/streamnesia/wiki/setup) and [Using Streamnesia](https://github.com/amnesia-spelos/streamnesia/wiki/usage).
>
> Although, if you are here just to see what can be done, that's perfectly fine, too! ☺️

## Welcome Message

When the Twitch Poll mode starts up correctly, the bot sends a welcome message to your twitch chat with basic instructions:

![image](https://github.com/user-attachments/assets/f2635faa-df3a-46e4-ad43-ffb2126e72ba)

## Voting

![image](https://github.com/user-attachments/assets/a797fa93-0340-4ac2-b8cf-543d43d0ab73)

In order for a viewer to vote for a specific payload that is shown on screen, they must send **a message containing only the payload number**.

![image](https://github.com/user-attachments/assets/45d1eaf4-0b99-4a77-b8e7-f0a15d2a4290)

The payload number is displayed on screen in the yellow box. Accepted values are: `0`, `1`, `2`, and `3`.

> [!NOTE]
> If twitch prevents you from sending the same message multiple times, adding a `+` before your number is also valid (ie. `+0`, `+1`, `+2`, and `+3`)

After the vote round is over (indicated by the red progress bar filling up), the payload with the most votes gets executed.

> [!NOTE]
> In case of no votes, a random payload gets executed.
>
> In case of a tie, a random one of the tied payloads gets executed.

## Pockets

> [!WARNING]
> This feature requires Streamnesia 3.2 or newer

Any viewer can put one of the currently shown payloads into their pocket for later use.

This is done by sending `!pocket X` where `X` is a payload number (`0`, `1`, `2`, or `3`)

Example:

![image](https://github.com/user-attachments/assets/9eb27a4d-1898-4bd0-9337-0b613aaba278)

Once a viewer has a payload in their pocket, they can execute it at any time simply by typing `!pocket` (without any number):

![image](https://github.com/user-attachments/assets/0ba631b4-4386-46ce-96cb-df3bd112e837)

A viewer can put a payload into their pocket **once every 5 minutes**:

![image](https://github.com/user-attachments/assets/04ed54fd-25a4-45ae-a56f-961dc05d5201)

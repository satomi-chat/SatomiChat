# SatomiChat: multistream chat for Twitch, YouTube, TikTok and Kick

**English** · [Русский](README.ru.md)

SatomiChat is a free multistream chat app for Windows and macOS. It shows Twitch, YouTube, TikTok LIVE, Kick, Rumble, VK Video Live, GoodGame and W.TV chat in one window and puts the same chat into OBS as one Browser source.

**[Website](https://satomi.chat)** · **[Download on Steam](https://store.steampowered.com/app/4245350/SatomiChat/)** · **[Help](https://satomi.chat/help)**

<img src="images/multichat-window.webp" width="420" alt="SatomiChat window with Twitch, YouTube, TikTok, Kick and VK Video chat in one feed">

## What it does

- **One feed for every chat.** Each message has its platform icon, viewer badges and emotes, 7TV included. Follows, subs, raids, TikTok gifts and Super Chats are colored cards in the same feed.
- **Chat overlay for OBS.** One link shows every platform. It runs from the cloud, so it keeps working when the app is closed.
- **Chat over the game.** On Windows the window becomes a transparent layer on top of the game and clicks go through it. Handy with one monitor.
- **Text to speech.** Reads chat aloud, with filters by role and a separate voice for each viewer.
- **Replies and moderation.** One field writes to Twitch, Kick and VK Video Live at once or to a single channel. Delete, time out and ban on Twitch and Kick.
- **Donations next to messages** from 13 services.
- **Go-live posts.** When you start streaming, a post goes to Discord, Telegram, Bluesky or VK.

## Supported platforms

You don't need to sign in to read chat: add the channel by its name, link or key.

| Platform | Read chat | Reply | Moderate | Viewer count |
|---|---|---|---|---|
| Twitch | yes | yes | yes | yes |
| YouTube | yes | no | no | yes |
| TikTok LIVE | yes | no | no | yes |
| Kick | yes | yes | yes | yes |
| Rumble | yes | no | no | yes |
| VK Video Live | yes | yes | no | yes |
| GoodGame | yes | no | no | yes |
| W.TV | yes | no | no | yes |

## How to add the chat to OBS

1. Install SatomiChat from [Steam](https://store.steampowered.com/app/4245350/SatomiChat/) and add your channels in **Broadcasts & chats**.
2. Open **Chat Widget** in settings. In the **Link for OBS** block, click **Copy**.
3. In OBS, add a **Browser** source to your scene and paste the link into **URL**.
4. Set the size. About 400 × 600 works for a feed, full width × 80 for a single line.

<img src="images/obs-chat-overlay.webp" width="720" alt="Chat from several platforms on top of a game in OBS Studio, added as a Browser source">

The same link works in Streamlabs Desktop and any other app with a browser source. There are 24 themes, and you can choose which platforms to show. Full guide: [Chat in OBS](https://satomi.chat/help/obs/chat-widget).

Other widgets for OBS: [viewer count](https://satomi.chat/help/obs/online-widget), [text to speech as a separate audio source](https://satomi.chat/help/obs/tts-widget) and a [chat dock](https://satomi.chat/help/obs/chat-dock) for reading and moderating inside OBS.

## Chat on top of the game with one monitor

Turn on **Game Mode** in settings, run the game in borderless windowed mode and press `Ctrl+G`. Only the messages stay on screen, and clicks go to the game. With Game Capture in OBS viewers don't see this layer. Guide: [Game mode](https://satomi.chat/help/game/game-mode).

<img src="images/chat-over-game.webp" width="560" alt="Transparent Twitch, YouTube and Kick chat on top of Dota 2">

## Text to speech for stream chat

SatomiChat reads chat from every platform, 50 messages a day for free. Choose who gets read, skip links and bots, replace words, and give a regular viewer their own voice. Guide: [Text to speech](https://satomi.chat/help/tts/enable).

<img src="images/tts.webp" width="420" alt="Choosing a text to speech voice for a viewer from the message menu">

## Donation services

Streamlabs, StreamElements, Ko-fi, Patreon, Fourthwall, Throne, Buy Me a Coffee, MemeAlerts, DonationAlerts, DonatePay, Donatty, DonateX and Donate.Stream. How to connect: [Donation services](https://satomi.chat/help/donations/connect).

## Free and Satomi Pro

| | Free | Satomi Pro |
|---|---|---|
| Platforms | all 8 | all 8 |
| Channels on each platform | 1 | up to 10 |
| Text to speech per day | 50 messages | up to 5,000 |
| OBS chat themes | Standard | all 24 |
| Go-live posts | the first one | every stream |
| Game mode, moderation, donations | yes | yes |

Satomi Pro is $9.99 a month or $83.99 a year, paid through Steam. Prices differ by country.

## Requirements

Windows 10 or 11 (64-bit), or macOS 12 and later on Apple and Intel Macs. Steam is needed to install and run the app. Game mode is Windows only for now.

## FAQ

**Can SatomiChat stream to several platforms?**
No, it works with chat. Send the video with OBS and a multistream plugin or service, and SatomiChat will collect the chat from all of them.

**Can I use it with Restream or Streamlabs?**
Yes. SatomiChat connects to your channels on the platforms, so it doesn't matter what you stream with.

**Does TikTok chat need a stream key?**
No. Enter your TikTok username and go live, chat and gifts will appear in the feed.

**Is it open source?**
No. This repository holds the description and images. The app is on [Steam](https://store.steampowered.com/app/4245350/SatomiChat/).

**Where do I get help?**
In the [help center](https://satomi.chat/help), translated into 31 languages, and in the [Steam discussions](https://steamcommunity.com/app/4245350/discussions/).

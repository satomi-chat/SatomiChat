# SatomiChat: multistream chat for Twitch, YouTube, TikTok and Kick

**English** · [Русский](README.ru.md)

SatomiChat is a free multistream chat app for Windows and macOS. It shows chat from Twitch, YouTube, TikTok LIVE, Kick, Rumble, X, VK Video Live and 12 more platforms in one window and puts the same chat into OBS as one Browser source.

**[Website](https://satomi.chat?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=en)** · **[Download on Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=en)** · **[Help](https://satomi.chat/help?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=en)**

<img src="images/multichat-window.webp" width="420" alt="SatomiChat window with Twitch, YouTube, TikTok, Kick and VK Video chat in one feed">

## What it does

- **One feed for every chat.** Each message has its platform icon, viewer badges and emotes, 7TV included. Follows, subs, raids, TikTok gifts and Super Chats are colored cards in the same feed.
- **Chat overlay for OBS.** One link shows every platform. It runs from the cloud, so it keeps working when the app is closed.
- **Chat over the game.** On Windows the window becomes a transparent layer on top of the game and clicks go through it. Handy with one monitor.
- **Text to speech.** Reads chat aloud, with a profanity filter, a choice of who gets read on each platform and a separate voice for each viewer.
- **Replies and moderation.** One field writes to Twitch, Kick and VK Video Live at once or to a single channel. Delete, time out and ban on Twitch and Kick.
- **Stream title and category.** Change them on Twitch, Kick and VK Video Live at once or on one platform. Kick allows it only while you're live.
- **Donations next to messages** from 17 services.
- **Go-live posts.** When you start streaming, a post goes to Discord, Telegram, X, Bluesky or VK.

## Supported platforms

You don't need to sign in to read chat: add the channel by its name, link or key. X is the exception: you connect your own channel by signing in. Details: [Adding channels](https://satomi.chat/help/start/add-channels?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=platforms&utm_term=en).

| Platform | Read chat | Reply | Moderate | Viewer count |
|---|---|---|---|---|
| Twitch | yes | yes | yes | yes |
| YouTube | yes | no | no | yes |
| TikTok LIVE | yes | no | no | yes |
| Kick | yes | yes | yes | yes |
| Rumble | yes | no | no | yes |
| X | yes | no | no | yes |
| VK Video Live | yes | yes | no | yes |
| CHZZK | yes | no | no | yes |
| SOOP | yes | no | no | yes |
| GoodGame | yes | no | no | yes |
| W.TV | yes | no | no | yes |
| RUTUBE | yes | no | no | no |
| Picarto | yes | no | no | yes |
| Nimo TV | yes | no | no | yes |
| Vimeo | yes | no | no | no |
| VPZone | yes | no | no | yes |
| Tach | yes | no | no | yes |
| Prime.gs | yes | no | no | yes |
| Stream.Space | yes | no | no | yes |

RUTUBE and Vimeo show the viewer count only to the channel owner.

## How to add the chat to OBS

1. Install SatomiChat from [Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=en) and add your channels in **Broadcasts & chats**.
2. Open **Chat Widget** in settings. In the **Link for OBS** block, click **Copy**.
3. In OBS, add a **Browser** source to your scene and paste the link into **URL**.
4. Set the size. About 400 × 600 works for a feed, full width × 80 for a single line.

<img src="images/obs-chat-overlay.webp" width="720" alt="Chat from several platforms on top of a game in OBS Studio, added as a Browser source">

The same link works in Streamlabs Desktop and any other app with a browser source. There are 24 themes, and you can choose which platforms to show. Full guide: [Chat in OBS](https://satomi.chat/help/obs/chat-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=en).

Other widgets for OBS: [viewer count](https://satomi.chat/help/obs/online-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=en), [text to speech as a separate audio source](https://satomi.chat/help/obs/tts-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=en), a donation goal and a [chat dock](https://satomi.chat/help/obs/chat-dock?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=en) for reading and moderating inside OBS.

## Chat on top of the game with one monitor

Turn on **Game Mode** in settings, run the game in borderless windowed mode and press `Ctrl+G`. Only the messages stay on screen, and clicks go to the game. With Game Capture in OBS viewers don't see this layer. Guide: [Game mode](https://satomi.chat/help/game/game-mode?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=game&utm_term=en).

<img src="images/chat-over-game.webp" width="560" alt="Transparent Twitch, YouTube and Kick chat on top of Dota 2">

## Text to speech for stream chat

SatomiChat reads chat from every platform, 50 messages a day for free. Choose who gets read, separately for each platform if you like, turn on the profanity filter, skip links and bots, replace words, and give a regular viewer their own voice. Guides: [Text to speech](https://satomi.chat/help/tts/enable?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=tts&utm_term=en), [Who and what to read aloud](https://satomi.chat/help/tts/filters?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=tts&utm_term=en).

<img src="images/tts.webp" width="420" alt="Choosing a text to speech voice for a viewer from the message menu">

## Donation services

Streamlabs, StreamElements, Ko-fi, Patreon, Fourthwall, Throne, Buy Me a Coffee, MemeAlerts, DonationAlerts, DonatePay, Donatty, DonateX, Donate.Stream, TipeeeStream, Tipply, Donatello and Donatik. How to connect: [Donation services](https://satomi.chat/help/donations/connect?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=donations&utm_term=en).

## Free and Satomi Pro

| | Free | Satomi Pro |
|---|---|---|
| Platforms | all 19 | all 19 |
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
No. This repository holds the description and images. The app is on [Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=faq&utm_term=en).

**Where do I get help?**
In the [help center](https://satomi.chat/help?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=faq&utm_term=en), translated into 31 languages, and in the [Steam discussions](https://steamcommunity.com/app/4245350/discussions/).

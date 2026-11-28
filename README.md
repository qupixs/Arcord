# Arcord

Arcord is a Windows desktop companion for Discord, built to work alongside Archopy. It includes a local profile preview, bot based messages, channel summaries, Rich Presence and Spotify lyrics.

## Screenshots

### Profile studio

![Arcord profile studio](https://media.discordapp.net/attachments/1576349701316550666/1576353645832699944/customprofile.png?ex=6b0c9d3c&is=6b0b4bbc&hm=e62f10308550601a365c02e7c84bd21016e354fdbbbce9d765cd4286fcdb4038&format=webp&quality=lossless&width=1024&height=593)

### Channel summaries

![Arcord channel summaries](https://media.discordapp.net/attachments/1576349701316550666/1576353646776684735/summarychannel.png?ex=6b0c9d3c&is=6b0b4bbc&hm=9fb4e990bf7152ed45e77e337b7f963fc1eab8b1e7650212f33b0b1d92bdba0a&format=webp&quality=lossless&width=1024&height=594)

### Quick messages

![Arcord quick messages](https://media.discordapp.net/attachments/1576349701316550666/1576353646214389850/Quick_messages.png?ex=6b0c9d3c&is=6b0b4bbc&hm=b39354d11251f86b171c469ba6f0197a7240ecd9cca31f8553c5d01271e83eb2&format=webp&quality=lossless&width=1024&height=595)

### Listening activity and lyrics

![Arcord Spotify lyrics activity](https://media.discordapp.net/attachments/1576349701316550666/1576353644989911050/Capture_decran_2026-11-28_212330.png?ex=6b0c9d3c&is=6b0b4bbc&hm=20b6cc9370efb5d74813742db5c5c12699fa3b01e3839d4268ca431dc289de96&format=webp&quality=lossless&width=1024&height=594)

### Rich Presence activity

![Arcord Rich Presence](https://media.discordapp.net/attachments/1576349701316550666/1576353644469813400/activity.png?ex=6b0c9d3c&is=6b0b4bbc&hm=9e34e0359b28dbf30d64c710dfc859547d6869a9a5ae24a90ab53bb639882dec&format=webp&quality=lossless&width=1024&height=587)

## Download and install on Windows

Arcord currently supports Windows only.

1. Open the [Arcord Releases page](https://github.com/qupixs/Arcord/releases).
2. Open the newest release at the top of the page.
3. Under **Assets**, select `Arcord-1.0.0-windows-x64.exe` to download it. Your browser may show the download in its Downloads list.
4. Open the downloaded `.exe` file. Windows may ask you to confirm that you want to run a downloaded application. Check that the app is Arcord, then choose **Run**.
5. Arcord opens as a desktop application. Keep the executable in Downloads or move it to another folder. To make a desktop shortcut, right click the file, choose **Show more options**, then **Create shortcut**, and move that shortcut to the desktop.

The release is a standalone application file. It does not need a separate .NET installation or setup wizard. Arcord saves settings and its Spotify sign in on the computer under `%LOCALAPPDATA%\Arcord`.

## Work with Archopy

We recommend installing [Archopy](https://github.com/qupixs/Archopy) alongside Arcord. Both apps can share Archopy's Light or Dark theme.

1. Install and run Archopy once so it creates its settings file at `%LOCALAPPDATA%\Archopy\settings.json`.
2. Open Arcord and select **Settings**.
3. In **Appearance**, select **Sync with Archopy** and choose **Apply appearance**.
4. Arcord follows changes to Archopy's Minimalist Light or Dark setting and applies the selected card surface style. If Archopy is saved elsewhere, use **Browse…** to select its `settings.json` file.

You can choose the standalone Light or Dark themes instead if you do not use Archopy.

## Connect Discord

Arcord's features use different connections. Set up only the connections you want to use.

### Personal server list

To load your personal server list, create or select a Discord application in the [Discord Developer Portal](https://discord.com/developers/applications).

1. In Arcord, open **Settings**.
2. Under **Authorized Discord app**, enter the application's **Application ID** from **General Information**.
3. Copy the **Registered loopback redirect URL** shown in Arcord. Add it under **OAuth2 → Redirects** for the same application in the Developer Portal, then save.
4. Back in Arcord, select **Authorize server access** and approve the requested access.

The redirect step is required for personal server access. Arcord uses the approved access token for the current session.

### Channel summaries and bot messages

These features use a Discord bot that belongs to an application you manage.

1. In the Discord Developer Portal, create an application and add a bot in its **Bot** settings.
2. In the bot settings, enable **Message Content Intent** if you want channel summaries to read message text.
3. Add the bot to each server you want it to read. Grant **View Channel** and **Read Message History** in selected channels.
4. In Arcord, open **Settings**, paste the bot token in **Bot token**, then select **Connect bot**. Arcord keeps the token for this running session.
5. Open **Channel summaries** to load servers and channels. Open **Quick message** to enter a recipient's user ID and load the bot's conversation history.

Discord can restrict which recipients a bot can message. Use bot messages for conversations you are allowed to start and in accordance with Discord's Developer Terms and policies.

### Spotify lyrics and Discord activity

1. In Arcord, save your Discord application's ID in **Rich Presence** or **Settings**.
2. Sign into the Discord desktop application.
3. In **Lyrics**, select **Connect Spotify** and approve read only playback access.
4. Select **Follow Spotify and publish lyrics automatically**. The activity appears while Spotify is playing. If synced lyrics are available, Arcord updates the two lyric lines using the playback position.
5. Select **Stop Spotify activity** to keep listening without sharing the activity. Pausing Spotify clears the activity, and it returns on playback if following is still enabled. **Disconnect Spotify** also clears it.

Arcord recommends update intervals of 30 to 60 seconds. Shorter intervals may be rate limited by Discord. You can change the interval.

## Local profile preview

**Profile studio** builds a local mock profile preview. **Render profile** opens the preview in Arcord. It does not edit or publish a Discord account profile. Use renders only for private customization and clearly identified mockups. Do not use them to impersonate someone, mislead people, or present a mockup as a genuine Discord profile. Use Quick message responsibly and do not use it for spam, harassment, or unsolicited mass messages. Follow [Discord's Terms](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines).

## Build from source

To build Arcord yourself, install the .NET 10 SDK, download this repository as a ZIP from GitHub and extract it, then open PowerShell in the extracted `Arcord` folder. Run:

```powershell
dotnet run --project .\Arcord.csproj
```

To create the standalone Windows x64 release:

```powershell
dotnet publish .\Arcord.csproj -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o .\bin\Release\Arcord-1.0.0
```

The published `Arcord.exe` is in the output folder. The source repository also includes a GitHub Actions release workflow. Once the source is in the `qupixs/Arcord` repository, pushing a version tag such as `v1.0.0` will build the release and attach the executable automatically.

## License and contact

Arcord's original source code and assets are provided under [LICENSE](LICENSE). You may use and modify the source for your own use. You may not redistribute the source or modified copies. Please use the original published release. Modified clients are unsupported.

Some bundled badge images and other assets come from third party projects and may have separate terms. Refer to their sources before reusing those assets.

For licensing questions or other enquiries, email [qupix.dev@proton.me](mailto:qupix.dev@proton.me).

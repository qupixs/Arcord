# Arcord

**Important**: I will have to register as a business to allow spotify connections. Spotify lyrics may not work.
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

## Local profile preview ADVICE

**Profile studio** builds a local mock profile preview. **Render profile** opens the preview in Arcord. It does not edit or publish a Discord account profile. Use renders only for private customization and clearly identified mockups. Do not use them to impersonate someone, impersonate bots, mislead people, or present a mockup as a genuine Discord profile. Use Quick message responsibly and do not use it for spam, harassment, or unsolicited mass messages. Follow [Discord's Terms](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines).

## Build from source

To build Arcord yourself, install the .NET 10 SDK, download this repository as a ZIP from GitHub and extract it, then open PowerShell in the extracted `Arcord` folder. Run:

```powershell
dotnet run --project .\Arcord.csproj
```

## License and contact

You may use and modify the source for your own use. You may not redistribute the source or modified copies. Please use the original published release. Modified clients are unsupported and I will not respond to messages if you have issues with a modified client.

For questions or other enquiries, email [qupix.dev@proton.me](mailto:qupix.dev@proton.me).
Project belongs to @qupixs, project showcases on Instagram: @qupixs
The discord used in the showcase images is NOT the support discord, use email above.

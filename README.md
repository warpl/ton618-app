# TON 618, the app

[Français](README.fr.md)

Describe an idea. Your AI builds the Roblox game with your vault, then the app puts it in Studio and tests it.

## Open
- **Windows, installer**: [download the latest version](https://github.com/warpl/ton618-app/releases/latest), then open `TON618-Installateur-….exe`. No administrator rights needed. Your projects stay if you uninstall.
- **Linux**: `TON618-Linux-….AppImage` works on most distributions (`chmod +x`, then open it) and updates itself. On Ubuntu and Debian, take the `.deb` instead. The app works with [RuStudio](https://github.com/rustudio-org/rustudio) (a native Studio, no Wine) and with Roblox Studio in [Vinegar](https://vinegarhq.org): open it once before you install the plugin. RuStudio cannot run a test with several players yet.
- The app is not signed yet, so Windows may show “Windows protected your PC” (More info, then Run anyway).

## Link
1. The app opens on one page: your key. Without a key, nothing else opens. Paste your **TON 618 App** key and click “Open”. All 450,312 notes download, open and link on their own. No Obsidian needed, but you need [Python 3](https://www.python.org/downloads/): your AI uses it to read the notes.
   - The key starts with `TON618-APP-`. On Discord, press **TON 618 App** or type `/myapp`.
   - It is not the vault key. The vault key opens Obsidian, the App key opens the app.
   - It works on one computer. To change, press **Reset key** on Discord.
   - The app checks your key again at least once every 7 days. You need internet for that.
   - V1 starts fresh: on the first launch it signs you out and asks for your App key again. Your projects stay.
   - The key you paste is not kept, and no agent gets it.
2. Install at least one AI and sign in: Claude Code, Codex, Gemini CLI or OpenCode. The app uses your own account and its limits.
3. Click “Install the plugin”, then close and reopen Studio. Accept the connection to 127.0.0.1. After an app update, just restart Studio.

## The tabs
- **Autopilot** (on by default, under the home bar and in Agents): you write one request and your AI does everything. It searches the vault, builds, calls up to three helpers, puts it all in the open place, plays the game, reads the errors, fixes and tries again. Agents talk to each other, and a file has one author at a time. “Stop everything” stops it all. It never publishes your game. Images, sounds and Blender models need your Roblox key in Settings. A team uses your subscription faster.
- **Images in the chat**: an agent can show you an image from the project or what it sees in Studio. Click it to see it full screen, zoom and move to the next one.
- **Permissions**: when Claude needs your OK, a card shows the full command or file. Choose Allow, Refuse or Always. “Always” covers only that exact action, and Settings can forget it. With no answer for an hour, it is refused. Codex, Gemini and OpenCode cannot ask: they stay blocked. “Auto-allow”, off at first, stops the questions: Claude then runs commands and changes files without asking, so keep a copy of what matters.
- **Write while it works**: your message waits in a queue and leaves when your AI has finished. “Send now” (or `Ctrl+Enter`) interrupts it: it reads your message first, then goes on.
- **Your images**: pick several at once, paste them with `Ctrl+V` or drop them in the chat. Ten per message.
- **Undo**: “Undo these changes” under a reply puts the whole game back as it was before it. “Redo” brings it back.
- **Sound effects**: your agents make them with Quasar, inside the app. Listen to them in Assets. Putting them online needs your Roblox key.
- **Find it again**: `Ctrl+K` searches your projects and all your chats. Pin a project to keep it first. `Ctrl+1` to `Ctrl+6` open an agent.
- **Your Claude limit** shows at the top after the first reply, with a Claude subscription.
- **Agents**, with autopilot off: your AI searches the vault first, then shows a plan. Untick a step, change the plan, or click “Build”. A small change is done right away. You can turn both off in Settings.
- **Vault**: your note titles. Pick some to give to Claude.
- **Assets**: 3D models, Blender models, screens, images, sounds, GIFs. With autopilot off, nothing goes into Studio without your OK.
- **Map**: the systems of your game, read from the code. Drag to move, scroll to zoom, click a family to get closer, click a card to open its code.
- **Test**: the game runs in Studio and the app says what passed or failed. Your agent can play too.
- **Publish**: sends your place to Roblox. Always your click, never an agent’s.
- **Stats**: players, Robux, play time, returns, ratings, and advice when a number shows it.
- **Notes, Versions, Team, Settings**: top right. `Ctrl+K` goes anywhere.
- **The interface**: black liquid glass panels that react to your mouse, with the menu in a dock at the bottom.
- **The opening**: you fly through the galaxy when the app starts. One click or key skips it, and Settings can turn it off.

Keep a copy of your place before the first test.

## Blender
Optional. Install [Blender](https://www.blender.org/download/) (3.6 or newer) and the app finds it. It always runs in the background (`blender -b`): no window ever opens. Your AI’s scripts can only make shapes and colors. To enter Studio, a Blender model goes through Roblox first, so you need your Roblox key.

## Animation, textures, shop, videos, meter
- Blender bosses and creatures can be animated (idle, walk, attack): you see it in Assets, and they arrive in Studio with joints. Models can use Studio's textures (wood, slate, lava…), visible in Studio only.
- **Shop** (in Publish): your AI proposes a game pass or product with its price. You create it on Roblox in two clicks; the Open Cloud key needs `game-pass:write` and `developer-product:write`.
- **Vertical video** (in Assets): 8 seconds of your model turning, ready for TikTok.
- **Meter** (in Agents): tokens used today on this game, when the AI reports them (Claude).

## What needs something from you
All optional, in Settings. Keys are encrypted on your computer and no agent sees them.
| For | You need |
|---|---|
| Publishing, putting models, images and sounds online | a Roblox Open Cloud key (assets read and write, places write) and your user or group number |
| Seeing your stats | the same key, plus “universe-analytics” read |
| Painted images | a Gemini key, paid to Google |
| Realistic sounds and music | an ElevenLabs key, paid to ElevenLabs |
| Announcing on Discord | your channel’s webhook address |
| Dictation | one 208 MB download. Your voice stays on your computer |

## Updates
The app looks here for new versions. It downloads them quietly, checks them, and installs them only when you click.

Not affiliated with Roblox, Anthropic, OpenAI, Google or Blender.

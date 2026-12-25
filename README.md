# YouTube Ads Optimizer

Five skills for people who run video ads on YouTube. Your AI assistant reads campaign results, shows which videos and audiences to keep, fix or stop, and lists the places where the ads appeared. It also writes scripts and new first seconds, and compares ad formats for your goal. Answers from account data come with dates and numbers, and with a note on what was not checked.

This plugin is independent of Google and YouTube. They do not make, sponsor or endorse it.

"Optimizer" means that the skills suggest changes and prepare them. Bids and budgets are not touched, and nothing runs in the background.

## How to start

1. Install the plugin.
2. Decide what the assistant can work with. The account data of YouTube ads is in Google Ads:
   - **From files:** export the tables for campaigns, video ads, audiences or placements from Google Ads and add them to the chat.
   - **Live:** set up an MCP connector for Google Ads in your AI app.
   - **Without account data:** for a script, an opening or a format, a short description or your product page is enough.
3. Ask a question from the list below. The skill tells you if it needs an export, a connection or a text.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Compare my YouTube videos from last month and tell me which to pause."
- "Turn this page into a 15 second video ad."
- "Viewers skip my ad. Write four new openings."
- "I have one vertical video and want more site visits. Which campaign type should I use?"
- "On which channels did my ads run, and which ones do not fit?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `youtube-ads-performance-check` | "Check my YouTube campaigns" | Keep, fix, stop or too little data for each video and audience, and the point where viewers drop off |
| `youtube-ads-where-shown` | "Show my placements" | Channels, apps, sites and groups of people with their cost, and exclusions for you to approve |
| `youtube-ads-video-script` | "Script for a 30 second ad" | A scene plan with seconds, picture, voice and on-screen text |
| `youtube-ads-first-seconds` | "New hooks for my ad" | Four openings with different ideas, and a plan for a fair comparison |
| `youtube-ads-format-guide` | "Shorts, bumper or in-feed?" | A first and a second choice, and a checklist of files and texts |

## What data each skill uses

| Skill | Data |
|---|---|
| `youtube-ads-performance-check` | Campaigns, video ads and audiences from Google Ads |
| `youtube-ads-where-shown` | Placements, demographics and present exclusions from Google Ads |
| `youtube-ads-video-script`, `youtube-ads-first-seconds` | Facts about your product, from its page or from you |
| `youtube-ads-format-guide` | Your goal, your budget and the videos you have |

If your assistant can search the web, it also looks up formats, limits and campaign names in Google's help pages.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Three of the skills never change anything in an account. `youtube-ads-performance-check` can pause an ad and `youtube-ads-where-shown` can add an exclusion, if your connector allows it. Both show you the full list first, with the present and the new value, and wait for your yes. Then they make the changes one by one and check each of them. This is an instruction and not a technical lock, so check the permissions of your connector and connect only what you need.

The plugin does not create campaigns, set budgets, or make, edit or upload videos. It does not watch your account between chats and cannot say in advance how many views or sales an ad will bring.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right Google Ads account. You can also add an export.
- **"Too little data" for many videos:** their cost is still too low for a fair verdict. Choose a longer period.
- **No view rate:** TrueView views are not counted for bumper and non-skippable ads.
- **Placements cost less than the campaign:** very small placements are left out by Google. The skill tells you which share of the cost is visible.
- **Pausing or excluding does not work:** some connectors only read. You can make the change yourself in Google Ads.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.

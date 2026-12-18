# Apitory Agent Skills — Connected

Small parts that make your AI a little smarter at one job.
These ones connect to an official API with your own key,
so read this first. The key is yours, the billing account
is yours, and nothing here stores your key or your data.
If you're unsure, ask your AI to read one before
installing and check that it's safe. Enjoy your AI life!

Tools for improving your account together with your
AI. Your AI does the work; these parts teach it how
to go about it.

This is the connected line. For skills that connect to
nothing and need no key, see the clean line:
[Apitory/agent-skills](https://github.com/Apitory/agent-skills)

## Promises (connected line)

- Official APIs only. No scraping, no unofficial routes.
- Your key stays yours. It lives in your environment
  variable or MCP client settings, never in these files,
  never in a ledger, never in chat.
- The ledger follows the provider's terms. For Google
  Maps that means Place ID, your note, and the check
  date only. Place details are fetched fresh each time,
  with Google Maps source links shown.
- Data is a means, improvement is the value. Every
  account skill runs the same loop. Ledger your own
  numbers, name what grew and why, name the weakness,
  pick one next action, then compare the result next
  time.
- One pain per skill, kept as short as the job allows.
- Billing is honest and yours. Free ranges, prices, and
  the options that bill at a higher rate are written
  down before you run anything, with a budget alert as
  part of setup.

## Skills

| Skill | Use when | Input | Output | Cannot |
|---|---|---|---|---|
| [maps-place-ledger](skills/maps-place-ledger/SKILL.md) | Building a list of places to visit or contact, or checking whether saved places changed | A search request and your own Google Maps API key | A ledger of Place ID, your note, priority, and last checked date | Work without your key; store or redistribute Google Maps content |
| [tiktok-shop-ledger](skills/tiktok-shop-ledger/SKILL.md) | You sell on TikTok Shop and want stock, order, and next-action lists in one place | An authorized TikTok Shop and Partner Center app | A store ledger of low stock, waiting orders, and listing problems | Search the whole TikTok market, other sellers, or trending products |
| [amazon-store-ledger](skills/amazon-store-ledger/SKILL.md) | You sell on Amazon or earn through Associates and want stock, order, and next-action lists | A Professional selling account with SP-API access, or a qualifying Associates account | A store ledger of low stock, waiting orders, and listing problems | Search the whole Amazon market or other sellers; work without the required account or sales record |
| [youtube-channel-ledger](skills/youtube-channel-ledger/SKILL.md) | Tracking your channel's videos and counts, or checking what is public in a topic | Your own YouTube Data API v3 key | A channel ledger of videos by topic with counts and check dates | Upload, edit, or read private channel data with a key alone |
| [instagram-account-ledger](skills/instagram-account-ledger/SKILL.md) | Tracking what you posted on Instagram and how it performed | A Business or Creator account and a Meta app | An account ledger of posts by group with metrics and check dates | Read personal accounts, or other people's accounts without App Review and Business Verification |
| [x-account-ledger](skills/x-account-ledger/SKILL.md) | Tracking what you posted on X and how it performed, with the cost counted first | An X developer app owned by your account, plus pay-per-use credits | An account ledger of posts by topic, with items read and their cost | Read for free; like, follow, or quote through the self-serve API |
| [pinterest-account-ledger](skills/pinterest-account-ledger/SKILL.md) | Tracking what you pinned and how it performed | A Pinterest business account and an approved developer app | An account ledger of pins by board or topic with metrics and check dates | Read other people's accounts, or skip Pinterest app review |
| [bluesky-account-ledger](skills/bluesky-account-ledger/SKILL.md) | Tracking what you posted on Bluesky and how it performed | Nothing for public posts; an app password or OAuth if you authenticate | An account ledger of posts by group with like, repost, and reply counts | Read impressions or private analytics; Bluesky offers no analytics API |
| [threads-account-ledger](skills/threads-account-ledger/SKILL.md) | Tracking what you posted on Threads and how it performed | A Meta app with the Threads use case, and your account as a Threads Tester | An account ledger of posts by group with metrics and check dates | Read other people's accounts or insights without Meta App Review |

## Examples

| Skill | Pain | Ask your AI |
|---|---|---|
| [maps-place-ledger](skills/maps-place-ledger/SKILL.md) | Your outreach list goes stale and you revisit closed places. | "Build my visit list for cafes in this area, and note who I contacted and when each place was last checked." |
| [tiktok-shop-ledger](skills/tiktok-shop-ledger/SKILL.md) | Some products never sell and you do not know which to fix first. | "Ledger my shop products by sales and stock, and name the ones to fix or drop first." |
| [amazon-store-ledger](skills/amazon-store-ledger/SKILL.md) | Stock-outs and bad reviews reach you after the damage. | "Ledger my products by stock and rating, and flag low stock and new low ratings first." |
| [youtube-channel-ledger](skills/youtube-channel-ledger/SKILL.md) | Videos do not grow and every upload feels like a guess. | "Compare my best and worst videos and name the common points of what grew." |
| [instagram-account-ledger](skills/instagram-account-ledger/SKILL.md) | You post often but do not know what people save. | "Ledger my posts by group and show which kind gets saved and shared most." |
| [x-account-ledger](skills/x-account-ledger/SKILL.md) | Some posts get replies and most vanish, with no pattern you can see. | "Ledger my posts by topic and show which kind earns replies, counting the read cost first." |
| [pinterest-account-ledger](skills/pinterest-account-ledger/SKILL.md) | Pins get saved but bring no visits you can trace. | "Ledger my pins by board and show which boards perform and which went stale." |
| [bluesky-account-ledger](skills/bluesky-account-ledger/SKILL.md) | Likes come in but conversations do not start. | "Ledger my posts by group and show which kind earns replies, not just likes." |
| [threads-account-ledger](skills/threads-account-ledger/SKILL.md) | Posts get seen but replies stay rare. | "Ledger my posts by group and show which kind earns replies and follows." |

Each skill also carries an Ideas section: nine seeds for ways to use the ledger. Ask your AI to run any of them — as many as you like.

## Install

With the skills CLI:

```bash
npx skills add Apitory/agent-skills-connected
```

Or copy the skill folder into your agent's skills
directory (for example `~/.claude/skills/` or
`~/.codex/skills/`).

## Setup: maps-place-ledger

This skill talks to the official Maps Experience agent
tools MCP server at `https://mapstools.googleapis.com/mcp`.
You need your own Google Maps Platform API key.

1. In Google Cloud Console, enable the Maps Experience
   agent tools service (`mapstools.googleapis.com`) and
   create an API key. Google also offers a no-cost Maps
   Demo Key for prototyping, with daily quota limits.
2. Restrict the key to this API only.
3. Set a billing budget alert on your Google Cloud
   account before the first search.
4. Put the key in the `GOOGLE_MAPS_API_KEY` environment
   variable, or in your MCP client's settings as the
   `X-Goog-Api-Key` header for
   `https://mapstools.googleapis.com/mcp`. Never paste
   the key into a chat with your AI.

### What it costs

Prices as of 2026-12-18, from Google's official docs.
Check the current prices before relying on them:
https://developers.google.com/maps/ai/maps-experience-agent-tools

- Essentials: 10,000 requests a month at no charge,
  then $7 per 1,000 requests.
- Pro: 5,000 requests a month at no charge, then $14
  per 1,000 requests. A request bills as Pro when it
  uses a Pro option, and an AI can set those options
  on its own. Pro options include `search_along_route`
  (every request), `page_size` above 5,
  `include_extended_details`, traffic-aware routing,
  more than 10 intermediate waypoints, pollen, and
  historical air quality.
- The skill stays on Essentials by default and tells
  the model not to use Pro options unless you ask.
- Resolving place names or Maps URLs to Place IDs is
  billed at no charge.

### What the ledger may keep

Google's terms allow keeping Place IDs without a time
limit. Coordinates may be kept at most 30 days. Place
names, addresses, phone numbers, ratings, and reviews
must not be stored or redistributed, so the ledger
never writes them down. Details are fetched fresh when
you review the ledger, and Google Maps source links are
shown right after the results. Do not use this with a
model that caches, stores, or trains on inputs.

Not yet verified with a real key. The procedure follows
Google's official documentation as of 2026-12-18, but
no live run has been made from this repo yet.

## Setup notes: tiktok-shop-ledger

Official TikTok Shop Partner API only. You need a
seller account, a Partner Center developer registration,
and a shop that authorizes your app. App developers
submit company information and a business certificate.
US and UK partners also pass a compliance and legal
review that can take three weeks or more. There is no
official way to search the whole TikTok market, other
sellers, or trending products, and this skill does not
offer one. It reads the authorized shop's products and
orders and ledgers IDs and counts, with no buyer
personal details. Not yet verified with a real shop.

## Setup notes: amazon-store-ledger

Official Amazon APIs only. The own-store door is SP-API,
which needs a Professional selling account and an
approved developer profile. The Associates door is the
Creators API, which replaced PA-API and needs Associates
registration plus 10 qualifying sales in the past 30
days. Without the required account or sales record,
this skill cannot run, and it says so instead of
offering a workaround. There is no official whole-market
product search here. Not yet verified with a real store.

## Setup notes: youtube, instagram, x

YouTube Data API v3 is free and quota-limited. Default
daily allowances as of 2026-12-18 are 100 search calls,
100 uploads, and 10,000 units for everything else, with
most reads costing 1 unit. A key reads public data.
Private channel data and writes need OAuth.

The Instagram API serves Business and Creator accounts
only. Standard Access covers accounts you own or manage
with no App Review. Serving other people's accounts
needs Advanced Access, meaning App Review and Business
Verification. Meta charges nothing per call.

The X API has no free tier. It is pay-per-use credits.
As of 2026-12-18, owned reads of your own account cost
$0.001 per item, other post reads $0.005, profile reads
$0.010, and creating a post $0.015 or $0.200 with a URL.
Check current prices in the Developer Console and set
spend warnings before reading.

None of these three has been verified with a real
account from this repo yet. Procedures follow the
official documentation as of 2026-12-18.

## Setup notes: pinterest, bluesky, threads

The Pinterest API v5 is free and serves business
accounts. Trial access allows about 1,000 requests
a day for development. Standard access needs app
review with a video demo. It reads your own pins,
boards, and analytics only.

Bluesky runs on the official AT Protocol. Public
posts can be read with no key, no review, and no
fee. Authenticated access uses an app password or
OAuth, never your main password. There is no
analytics API, so impressions and profile views do
not exist as numbers to read. Likes, reposts,
quotes, and replies are all the ledger gets.

The Threads API needs a Meta app with the Threads
use case. Your own account works through a Threads
Tester invitation with no App Review. Other
people's accounts and insights need Meta App
Review. Meta charges nothing per call.

None of these three has been verified with a real
account from this repo yet. Procedures follow the
official documentation as of 2026-12-18.

## License

MIT. See [LICENSE](LICENSE).

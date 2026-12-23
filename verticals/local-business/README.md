# Windsor.ai for Local Business

Report on and manage the online presence of a local business, or of every location a brand or agency runs, from Claude through [Windsor.ai](https://windsor.ai). It reads Google Business Profile views, calls, direction requests, website clicks, search keywords and reviews per location. It puts the business's ads, website and social results in the same report: Google Ads, Meta Ads, TikTok Ads, Nextdoor Ads, Google Search Console, Google Analytics 4, CallRail, Trustpilot, Square, Instagram, TikTok, Facebook Pages and YouTube.

For LinkedIn, Threads, CRM, e-commerce and the other Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). Install one or the other: with both, Claude sees two sets of tools for the same accounts.

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Fix shared skills and commands in the main repository and rebuild; edit only the files under `verticals/local-business/` there for anything specific to this plugin.

## What This Plugin Does

- **Location reports:** views on Google Search and Maps (mobile and desktop), calls, direction requests, website clicks, bookings and food orders per location, with the change against the previous period and actions per 1,000 views to compare locations of different sizes
- **Search keywords:** the monthly keywords that find each location, split into searches for the business name and other searches
- **Reviews:** new reviews, star ratings, reviews with no reply and the median reply time per location, the all-time rating next to them, and what low-rated reviews have in common
- **Answer reviews after you approve:** find Google reviews without an owner reply, draft replies and publish the ones you approve
- **Keep the listing current:** opening hours, holiday hours, temporary closure, description, website, phone numbers, categories, attributes, services, service area and photos
- **Posts:** local posts with a call-to-action button on Google Business Profile, posts and Reels on Instagram and Facebook Pages, video posts on TikTok and video uploads on YouTube
- **Answer comments after you approve:** reply to, hide or delete Instagram and TikTok comments, reply to or hide Facebook Page comments, and reply to or moderate YouTube comments
- **Social results:** reach, views, engagement, follower change and the best posts of the business's Instagram, TikTok, Facebook Page and YouTube accounts, next to the location's Google Business Profile numbers
- **Ads:** spend, clicks and results from Google Ads, Meta Ads and TikTok Ads, and spend and clicks from Nextdoor Ads
- **Change ads after you approve:** create, edit, pause or enable campaigns, ad groups or ad sets, and ads on Google Ads, Meta Ads and TikTok Ads, and set budgets, bids and targeting. New campaigns are created paused unless you ask otherwise
- **Website and calls:** Google Search Console clicks and queries, Google Analytics 4 sessions, CallRail calls, Trustpilot reviews and Square sales (read-only)

Claude shows every review reply, post, listing change and campaign change and waits for your yes before it runs. Replies and posts are public as soon as they run, except a scheduled Facebook Page post and a YouTube video, which gets the privacy status you choose (private by default) and an optional publish time. Some listing changes, such as a new address, can send a location back into Google's verification; Claude says so before it asks. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/windsor-mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-local-business-plugin
/plugin install windsor-local-business@windsor-local-business
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-local-business-plugin
claude plugin install windsor-local-business@windsor-local-business
```

## Setup

After installing, run `/mcp`, select `windsor-local-business` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/local-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/local-report` | Views, calls, direction requests, website clicks, search keywords and reviews per location for the last 30 days, with the business's social results, and ad spend and Search Console clicks where connected |
| `/review-replies` | Google reviews without an owner reply, with drafted replies, published after you approve |
| `/social-report` | Reach, engagement, follower change and the three best posts per platform for the last 30 days |
| `/publish-post` | Draft one post, adapt it per platform and publish it after you approve every version |
| `/comment-inbox` | Instagram, TikTok, YouTube and Facebook Page comments with no answer from the account, with drafted replies, posted or hidden after you approve |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/local-business-get-started` | Sign in, connect locations and social accounts, match them, first report |
| `/local-business-insights` | Location reports, comparisons, search keywords, reviews and ratings |
| `/google-business-profile` | Google Business Profile fields, listing changes and their limits |
| `/social-media-publish` | Local posts and social posts |
| `/social-media-engage` | Google reviews, and Instagram, TikTok, YouTube and Facebook Page comments |
| `/social-media-insights` | Social reports across platforms |
| `/instagram`, `/tiktok-organic`, `/facebook-organic`, `/youtube` | Platform-specific fields, actions and limits |
| `/google-ads`, `/facebook-ads`, `/tiktok-ads` | Ad reports and campaign, budget, bid and targeting changes |
| `/google-search-console`, `/google-analytics-4` | Website clicks and queries from Google Search, sessions and key events |

## Agent

- **Local Business Analyst** handles multi-step work: why calls or direction requests fell at one location, how locations compare, what customers search to find each one, what low-rated reviews have in common, or a monthly review across every location. It proposes review replies, posts, listing changes and campaign changes; you confirm them in the main conversation. Read-only: it cannot call write tools.

## Supported Platforms

Google Business Profile · Google Ads · Meta Ads · TikTok Ads · Nextdoor Ads · Google Search Console · Google Analytics 4 · Instagram (Business and Creator accounts) · TikTok · Facebook Pages · YouTube · CallRail · Trustpilot · Square

## Examples

```
> How did each of our five locations do last month: calls, direction requests and website clicks against the month before?

> Which location gets the fewest calls per 1,000 views on Google Maps?

> What did people search on Google to find our Lyon branch in November?

> Reply to every Google review from the last 30 days that has no answer yet

> Post this video of the new menu to TikTok now, and upload it to our YouTube channel to go public on Friday at 12:00

> Set holiday hours for all locations: closed on 25 and 26 December, 10:00 to 14:00 on 31 December

> Put last month's Google Ads spend next to the calls and direction requests of each location

> Did the weeks with more Instagram posts have more calls at the downtown location?
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-local-business`, re-authenticate and sign in again.
- **A location is missing:** ask Claude to "connect my Google Business Profile" for a link, and sign in with a Google account that has access to that location.
- **No reviews show for a location:** Google returns reviews only for verified locations.
- **A reply or listing change is refused:** turn on write actions at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's MCP server at `mcp.windsor.ai/local/`, which reads data from and makes approved changes to the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by Google, Meta, TikTok, YouTube, Nextdoor, CallRail, Trustpilot or Square.

## Links

- [Windsor.ai](https://windsor.ai)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT

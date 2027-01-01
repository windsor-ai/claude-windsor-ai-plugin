# Windsor.ai for YouTube & Video

YouTube channel analytics in Claude through [Windsor.ai](https://windsor.ai). The plugin's server has its own video tools, so Claude asks for a channel's performance, its top videos, its audience, its traffic sources or a video's retention curve directly, and compares your channel with public channels you follow.

For posting, comment replies and Instagram, TikTok and Facebook reports, use the [Windsor.ai for Social Media plugin](https://github.com/windsor-ai/claude-windsor-social-media-plugin). For YouTube ads and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin).

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Edit only the files under `verticals/video/` there.

## What This Plugin Does

- **Channel performance:** daily views, minutes watched, average view duration, likes, comments, shares, subscribers gained and lost
- **Top videos:** ranked by views, watch time or engagement in any date range
- **Audience:** age and gender, country, device and subscribed status
- **Traffic sources:** views by source (search, suggested videos, external sites and more) for the channel or one video, and for the whole channel the YouTube search terms and sites behind each source
- **Retention:** where viewers drop off in a video
- **Competitors:** subscribers, total views and recent videos of up to 10 public YouTube channels you follow in Windsor.ai

## What the Server's Tools Can Do

The reports in this plugin only read. The `windsor-video` server also has seven tools that change your own YouTube channel. Each of these tools tells Claude to run it only after you confirm the exact change:

- `upload_video_from_url` **uploads** a video from a public URL. The video is private unless you choose another setting.
- `update_video_details` **changes** the title, description, tags, category, privacy or scheduled publish time of a video. New tags replace the whole tag list.
- `reply_to_video_comment` **posts** a public reply as your channel.
- `moderate_video_comment` **holds, publishes or rejects** someone else's comment. When it rejects a comment, it can also ban the author. A rejected comment cannot be published again.
- `delete_video_comment` **deletes** a comment that your channel posted.
- `add_video_to_playlist` and `remove_video_from_playlist` **change** your playlists.

These tools work on YouTube only. The server cannot change anything on Instagram, TikTok or Facebook. `get_connect_url` returns a link that you open yourself to connect a channel to Windsor.ai. The [write actions documentation](https://windsor.ai/documentation/mcp/write-actions/) covers all Windsor.ai connectors.

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-video-plugin
/plugin install windsor-video@windsor-video
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-video-plugin
claude plugin install windsor-video@windsor-video
```

## Setup

After installing, run `/mcp`, select `windsor-video` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/channel-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/channel-report` | Views, watch time, subscribers gained and lost, and the top videos of the last 30 days |
| `/competitor-channels` | Public channels you follow compared: subscribers, views and recent videos |

## Skills

| Skill | Use it for |
|-------|------------|
| `/video-get-started` | Sign in, connect a channel or follow a public one, first report |
| `/video-insights` | Channel performance, top videos, audience, traffic sources, retention and competitors |

## Agent

- **Video Analyst** handles multi-step work: why views or watch time dropped, which topics and traffic sources drive growth, where viewers leave a video, how you compare with competitors. Read-only: it cannot call the tools that change a channel.

## Examples

```
> How did my YouTube channel do in the last 28 days compared with the 28 days before?

> Which 10 videos brought the most watch time this quarter?

> Where do the views of my newest video come from?

> Where do viewers drop off in my last tutorial?

> Compare my channel with @competitor1 and @competitor2: subscribers and what they posted this month
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-video`, re-authenticate and sign in again.
- **No channel shows up:** ask Claude to "connect my YouTube channel" for a link, or connect it at [onboard.windsor.ai](https://onboard.windsor.ai).
- **A competitor channel is missing:** follow it in Windsor.ai first; ask Claude for the link.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's video MCP server at `mcp.windsor.ai/video/`, which reads data from the channels you have connected or followed in Windsor.ai and makes the changes you approve on your own YouTube channels. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by YouTube or Google.

## Links

- [Windsor.ai](https://windsor.ai)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT

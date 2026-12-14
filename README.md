# IQ Slider for X

A personal Chrome extension that filters your X **For you** feed with a cheap LLM:

- **IQ range**: a two-handle slider. The low handle hides posts without real information or argument; the high handle hides heavy posts when you just want to unwind.
- **Bait tolerance**: hide rage bait, engagement farming and culture-war takes.
- **Funny posts always pass**: lets genuinely funny posts skip the IQ range (bait is still capped).
- **Moods**:

  | Mood | IQ range | Bait | Funny posts |
  |---|---|---|---|
  | Teach me | 118+ | ≤ 2 | no pass |
  | Balanced | 102+ | ≤ 4 | pass |
  | Nonsense | up to 110 | ≤ 4 | pass |
  | Custom | whatever you last dialed in, saved | | |

  Moving any slider switches to Custom and saves it; picking a preset and then Custom brings your mix back.
- **Topics** (20, with health, history, arts, self-help and gaming): tap a chip to cycle *more* (2 points easier bar), *less* (always hidden) and neutral. Politics, culture war and celebrity start hidden.
- **Score chips**: each kept post gets a chip with a ring meter, its IQ, topic and a bait flag. Hover or click for the substance / bait / fun meters, the model's reason, why it passed, and one-click More/Less for that topic.
- **Histograms** above the sliders show how this session's posts are distributed, so you can see what a slider move will cut.
- **Hides ads** everywhere on X, and "Who to follow" blocks inside the feed.
- **Replaces the right sidebar** (Live on X, Today's News, What's happening, Who to follow, Premium) with one control panel. Search stays.

Each post is scored once on topic, substance, bait and fun. The sliders then filter those scores locally, so moving them is instant and costs nothing. Scores are cached for 14 days.

## Install

1. Open `chrome://extensions` and turn on **Developer mode** (top right).
2. Click **Load unpacked** and pick this folder (the one with `manifest.json`).
3. The settings page opens. Pick a provider, paste your API key, and click **Test connection**.
4. Reload x.com. The panel appears under the search box.

Clicking the extension's toolbar icon, or **Settings** in the panel, reopens the settings page.

## Providers

| Provider | Endpoint | Default model | Key |
|---|---|---|---|
| OpenCode Go | `https://opencode.ai/inference/go/openai/v1` | `deepseek-v4.1-flash` | [opencode.ai/console](https://opencode.ai/console) |
| OpenRouter | `https://openrouter.ai/api/v1` | `deepseek/deepseek-v4.1-flash` | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) |

Both use OpenAI-style chat completions with JSON mode and thinking turned off. If a model rejects one of those options, the extension drops it and retries. Any model ID can be typed into the Model field; on OpenCode Go only the chat-completions models work (DeepSeek, MiMo, GLM, Hunyuan, LongCat, MiniMax free), not the ones served over Anthropic Messages or OpenAI Responses.

**Cost:** roughly 250–300 tokens per post with DeepSeek V4.1 Flash, about **$0.05 per 1,000 posts** at $0.15/$0.60 pricing. A heavy day of 1,500 posts is under 10 cents. Posts arrive a page at a time (20–35) and are scored in even batches of up to 24, so the fixed instructions are paid for once per batch. The settings page shows posts, calls, tokens in/out, prompt-cache hits, cost today and cost per 1,000 posts. To cut cost further, pick a cheaper model or provider, for example OpenRouter's cheapest DeepSeek V4.1 Flash host or MiMo V2.6 Flash.

**OpenCode Go caveat:** OpenCode's docs say Go is designed for OpenCode and other coding agents, and that traffic is monitored for abuse. Feed classification isn't coding-agent traffic, so heavy use could get flagged. OpenRouter has no such restriction.

## Publishing to the Chrome Web Store

```bash
./scripts/package.sh
```

That runs the tests and builds `dist/iq-slider-<version>.zip` with only the files the extension needs. Everything the dashboard asks for (description, permission justifications, data-use answers, test instructions) is in [store/listing.md](store/listing.md). The screenshots and promo tile are in `store/`. The privacy policy is published at https://nishmeet.com/extensions/iq-slider/privacy (source copy: [PRIVACY.md](PRIVACY.md); keep the two in sync). Bump `version` in `manifest.json` before each new upload.

## Privacy

Post text, author handles, image alt text and link titles from your For you feed go to the provider you pick. Nothing else does. Your API key stays in `chrome.storage.local` on this machine. Don't publish the extension with a key in it.

## When X changes its site

All selectors for X's page are in [src/content/dom.js](src/content/dom.js), and feed parsing is in [src/content/timeline.js](src/content/timeline.js). If posts stop being scored, check that the page hook still sees `HomeTimeline` responses (see [src/page/hook.js](src/page/hook.js)). The content script also falls back to reading text from the page.

## How filtering stays smooth

X's feed is a virtualized list: it measures each post and positions the rest from those sizes. Hiding a post after X has measured it makes the feed jump, go briefly blank, or stall. So the extension decides first:

- **Score before X draws.** The page hook holds each `HomeTimeline` response while its posts are scored, and releases it as soon as they all have scores (cached posts are instant). Posts hidden in "remove" mode, ads and Who-to-follow modules are taken out of the response, so X never lays them out.
- **Report removed posts as seen.** X keeps recommending posts the reader hasn't seen, and a removed post is never seen. Measured on a real feed, 15-30 of every ~31 posts were repeats after a few pages, so a strict filter ran the feed dry. The hook adds removed posts to the next request's `seenTweetIds`, the list X's own app uses for this. That is the only change the extension makes to a request.
- **Unscored posts wait for later.** The first page waits up to 6 s and shows anything still unscored. Later pages wait up to 4.5 s; in remove mode, posts still unscored are held back and not reported as seen, so X sends them again on a later page, scored by then.
- **Never stall.** X's infinite scroll stops when a page adds nothing new to its list (it ignores posts it already has). A page with no new survivor keeps one removed post X hasn't had yet, hidden on the page as it mounts.
- **Never move what you're looking at.** If a post was already on screen when its score says hide, it is never shown in full. If it starts on screen, it slides shut, away entirely in remove mode (the default) or to the hidden bar in collapse mode, so only the posts below it move, and they glide up. If it starts above the screen, shrinking it would pull everything in view upward, so it stays at its height, blurred under the bar, and slides shut once its top is back on screen.
- Responses for newer posts at the top of the feed ("Show N posts") pass through untouched.

## Layout

```
manifest.json
src/page/hook.js            holds X's timeline API responses until posts are scored, hands X a filtered copy (page world)
src/content/                content script: timeline parser, DOM helpers, feed filter, score chips, sidebar, panel
src/background/             service worker: batching queue, prompt, providers, score cache
src/shared/core.js          topics, moods, defaults, filter rule, provider config
options/                    settings page
dev/                        tests, mock X page, fixture
```

## Development

```bash
node dev/test.js && node dev/test-background.js && node dev/test-gate.js
```

[dev/mock-x.html](dev/mock-x.html) runs the real content scripts on a rough copy of X's home page, with a fake background that scores by keyword. Serve the project root (`python3 -m http.server 8765`) and open `http://localhost:8765/dev/mock-x.html`. After editing the extension, click reload on `chrome://extensions` and refresh x.com.

## License

MIT. See [LICENSE](LICENSE).

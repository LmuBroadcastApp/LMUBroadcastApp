# Streaming Chat

The streaming chat panel shows live chat from Twitch and YouTube inside the **Driving** overlay. Both services can run at the same time, and their messages are merged into one feed. The panel is read-only — it never sends messages.

The panel is part of the driving page (`http://localhost:6432/driving/index.html`), not the broadcasting page.

---

## Quick start

1. Open **Panels → Custom overlays → Driving style**.
2. Expand **Streaming chat** and enable **Enable**.
3. Configure at least one service:
   - **Twitch** — enter the channel name.
   - **YouTube** — enter the channel handle and a YouTube Data API v3 key.
4. Adjust **Position**, **Scale**, **Width**, **Height**, **Font size** and **Transparent** as needed.
5. Show the driving overlay in the app, or add `http://localhost:6432/driving/index.html` to OBS.

The panel stays hidden until it is enabled and at least one service is configured. Empty service fields disable that service.

---

## Running both services

Twitch and YouTube connect independently. If both are configured, their messages appear in the same feed in arrival order and the status line combines any connection messages.

Twitch is connected over IRC and messages normally appear immediately. YouTube is polled, so messages can appear a few seconds after they are sent.

---

## Twitch

### What you need

- The Twitch channel name, for example `lmu_broadcast` from `https://www.twitch.tv/lmu_broadcast`.
- No Twitch account, login or OAuth token.

### Setup

1. Open **Panels → Custom overlays → Driving style → Streaming chat**.
2. Under **Twitch**, enter the channel name in **Channel**.
   - Use the name only, not the full URL (`lmu_broadcast`, not `https://www.twitch.tv/lmu_broadcast`).
   - A leading `#` is ignored.
3. The panel connects anonymously to Twitch IRC over WebSocket and reconnects automatically if the connection drops.

Chat restrictions such as followers-only or subscribers-only do not prevent reading the chat.

---

## YouTube

### What you need

- The YouTube channel handle, for example `@YourChannel`.
- A YouTube Data API v3 key from a Google Cloud project.
- A public live stream with live chat enabled.

### Create the API key

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Go to **APIs & Services → Library**, search for **YouTube Data API v3** and click **Enable**.
3. Go to **APIs & Services → Credentials → Create credentials → API key**.
4. Under **API restrictions**, restrict the key to **YouTube Data API v3**.
5. Copy the key and paste it into **Streaming chat → YouTube → API key**.

Application restrictions are optional. If you use HTTP referrer restrictions, allow the overlay origin (`http://localhost:6432`) or the requests will be rejected.

No OAuth or billing is required for reading public chat. The key is stored in the app configuration and is only sent to `googleapis.com`.

### Setup

1. Under **YouTube**, enter the handle in **Channel handle**.
   - `@YourChannel` and `https://www.youtube.com/@YourChannel` both work.
2. Enter the API key in **API key**.
3. The panel finds the channel, looks for the current live stream and starts polling its live chat.
4. When the channel is offline, the panel retries every 5 minutes.

The stream must be publicly discoverable and have live chat enabled. Private or unlisted streams may not be detected.

### Quota

The free YouTube Data API quota is **10,000 units per day** and resets at midnight Pacific Time. The streaming chat panel uses:

| Request | Units | When |
|---------|-------|------|
| `channels.list` | 1 | Once per channel handle |
| `search.list` | 100 | Each live-stream lookup, including offline retries |
| `videos.list` | 1 | Once per detected live stream |
| `liveChatMessages.list` | 5 | Each chat poll, roughly every 5–10 seconds while live |

The search lookup is the expensive part. Leaving YouTube enabled while the channel is offline still consumes about 100 units every 5 minutes. The free quota is usually enough for a few hours of live chat per day; if you stream longer, use a dedicated Google Cloud project and request more quota from Google.

A key belongs to one project, so using the same key for several channels or streams shares the same quota.

---

## Limitations

- The panel keeps the last 10 messages.
- Twitch emotes are rendered as images. YouTube emotes and member badges are not rendered.
- YouTube messages are polled, so they can be delayed by a few seconds.
- YouTube live-chat detection uses `search.list`, which is quota-expensive. Disable the panel when you are not streaming.
- The panel is only shown on the driving overlay page.

---

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Panel is not visible | **Enable** is on, at least one service is configured, the driving overlay is open, and the game is running in real time |
| Twitch stays on **Connecting…** | Channel name is correct, the PC is online, and Twitch IRC is reachable |
| Twitch connects but shows no messages | The channel is live and has chat enabled; try opening the channel in a browser |
| **API key required** | The YouTube **API key** field is empty |
| **Channel not found** | The handle is correct; use the `@handle`, not a custom channel URL |
| **No active live stream** | The channel is live, the stream is public, and live chat is enabled |
| **YouTube quotaExceeded** | The daily quota is exhausted; wait for the reset or use a key from another project |
| **YouTube keyInvalid** or **YouTube forbidden** | YouTube Data API v3 is enabled, the key is complete, and key restrictions allow the API |
| YouTube messages arrive late | Polling is working; small delays are expected |

---

## Privacy and security

- The Twitch connection is anonymous and read-only.
- The YouTube API key is stored in the app configuration. Do not share your config file or commit the key.
- Restrict the key to **YouTube Data API v3** and rotate it if it is exposed.

---

See also: [Overlays](overlays.md) for the full overlay settings reference.

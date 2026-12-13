# CD Shelf

**A tactile 3D CD case media shelf for Home Assistant. Works on any touchscreen but optimised for stretched bar displays.**

CDShelf puts your old CDs back on display. It turns any touchscreen into an interactive, browser-based CD rack connected to your Home Assistant media players and Spotify account. Browse your albums by their spines, tap to flip open a 3D jewel case with tracklists and cover art, and launch playback directly on your speakers.

Low res gif:
https://github.com/carolra79/cdshelf/blob/main/CDShelf%20Example.gif 

Stretched Bar Display version (index1.html)
<img width="720" height="405" alt="image" src="https://github.com/user-attachments/assets/38d446ac-7bec-4d3e-977a-9a34d879660b" />

Standard Size Display version (index.html)
<img width="721" height="323" alt="image" src="https://github.com/user-attachments/assets/4df81c39-26e0-4caf-a621-77b1e1ce7c9d" />

Karaoke.html (standard) and Karaoke1.html (stretched bar)
<img width="928" height="244" alt="image" src="https://github.com/user-attachments/assets/b4e4b949-86b2-4dce-977e-f9e6df3f389c" />

---

## Features

* **Tactile CD Case Rack:** Smooth horizontal scrolling tuned for ultra-wide 32:9 bar displays (such as the Corsair XENEON EDGE 14.5" 2560×720).
* **3D Jewel-Case Flip:** Tap any spine to pull out and flip the CD case in 3D CSS (`?flip=0` fallback mode available for lower-power hardware).
* **Multi-Speaker Playback:** Works with Home Assistant media players configured for Spotify (including Sonos, Google Cast, Spotcast, and Music Assistant).
* **Karaoke & Synced Lyrics:** Displays synced (`.lrc`) and plain lyrics from LRCLIB alongside playback controls, with per-user explicit-track filtering (`karaoke_hide_explicit`).
* **Built-In Dim & Wake Mode:** Automatically dims the display when idle and wakes on touch—ideal for always-on bedside or desk kiosks.
* **Zero Backend Dependencies:** Runs as static HTML/JS served directly from Home Assistant's `/config/www/` folder.
> **Display Sizing Note:** Default CSS variables (`--case-h: 648px`) are tuned for `2560×720` screens. For shorter bar monitors (e.g., `1920×515`), adjust `--case-h` and `--spine-w` at the top of `index1.html` (or `index.html` if customizing the standard layout).

---

## Prerequisites

1. **Home Assistant** (2024.x or newer)
2. **Spotify Premium Account** + a free app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
   * Add your CDShelf URL (e.g., `http://localhost:8123/local/cdshelf/index.html` or your HTTPS Home Assistant URL) to **Redirect URIs**.
3. **Speaker Integrations:**
   * **For Sonos:** Official Home Assistant **Sonos** integration.
   * **For Amazon Echo / Alexa:** Official **Spotify** integration + **Spotcast** (`Mincka/spotcast` via HACS) + **Alexa Media Player** (`alandtse/alexa_media_player` via HACS).
   * **For Google:** Google Cast Integration

---

## Installation

### 1. Copy Files to Home Assistant
Create a `cdshelf` folder inside your Home Assistant `/config/www/` directory and copy the web files into it:

```text
For stretched bar display:

/config/www/cdshelf/
├── index1.html
├── karaoke1.html       # Optional lyrics/karaoke view
└── users.json          # Created from users.json
```

```text
For standard monitor/dashboard:

/config/www/cdshelf/
├── index.html
├── karaoke.html        # Optional lyrics/karaoke view
└── users.json          # Created from users.json
```
### 2. Configure Spotify Developer

1. Install the [Spotify integration](https://www.home-assistant.io/integrations/spotify) in Home Assistant. You can use the same Spotify developer app for CDShelf, just include the CDShelf redirect URIs alongside `https://my.home-assistant.io/redirect/oauth`.

2. Under **Redirect URIs**, add the exact URL where you will open CDShelf (click **Add** after each):

   * **Local kiosk / on-device browser:** `http://127.0.0.1:8123/local/cdshelf/index.html` *(Note: Spotify requires the explicit `127.0.0.1` loopback IP rather than `localhost`, so open CDShelf via `127.0.0.1` on the kiosk as well).*

   * **Remote / HTTPS Home Assistant URL (optional):** `https://<YOUR_HA_DOMAIN>/local/cdshelf/index.html`.

3. Under **Which API/SDKs are you planning to use?**, select **Web API**, accept the Developer Terms of Service, and click **Save**.

4. Open your app's **Settings** (`Basic Information`) and copy the **Client ID** (and **Client Secret** if configuring the Home Assistant Spotify integration).

5. *(Multi-user / family setups)* Open **User Management** in the app dashboard and add the Spotify email addresses of any household members (up to 5 users in Development Mode) who will log in on CDShelf.

### 3. Create the Spotify Token Helper(s)

In Home Assistant, go to **Settings → Devices & Services → Helpers → Create Helper → Text** and create an `input_text` entity (defaulting to `input_text.cdshelf_<id>`) with a maximum length of `255` characters to persist each user's Spotify refresh token across kiosk reboots. Create one helper per Spotify user—CDShelf populates and refreshes the token automatically.

### 4. Configure `users.json`

Edit `users.json` with your speaker entity IDs and Spotify Client ID and any additional configuration. 

```
{
  "ha_speaker": "media_player.<speaker_entity>",
  "playback_engine": "media_player",
  "spotcast_device_id": "",
  "spotcast_account": "",
  "karaoke_hide_explicit": true,
  "users": [
    {
      "id": "name1",
      "name": "Name1",
      "spotify_client_id": "name1_clientid",
      "karaoke_hide_explicit": false
    },
    {
      "id": "name2",
      "name": "Name2",
      "spotify_client_id": "name2_clientid",
      "karaoke_hide_explicit": false,
       "ha_speaker": "media_player.<alternate_speaker_entity>"
    },
    {
      "id": "name3",
      "name": "Name3",
      "spotify_client_id": "name3_clientid",
      "karaoke_hide_explicit": true
    }
  ]
}
```

#### Supported Configuration Keys

| **Key**                     | **Level**        | **Values & Behavior**                                                                                                                                                                                                                    |
| --------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ha_speaker`**            | Top-level & User | Home Assistant `media_player.*` entity ID (e.g., `"media_player.kitchen_google_speaker"`). A user-level value overrides the top-level default.                                                                                           |
| **`playback_engine`**       | Top-level & User | **`"media_player"`** (standard `media_player.play_media`), **`"sonos"`** (Sonos queue-aware playback), **`"spotcast"`** (`spotcast.start`), or **`"music_assistant"`** (`music_assistant.play_media`). Defaults to `"sonos"` if omitted. |
| **`spotcast_device_id`**    | Top-level & User | *(Optional)* Spotify Connect device ID used only when `playback_engine` is `"spotcast"`. Leave blank (`""`) or omit to target `ha_speaker` by entity ID instead.                                                                         |
| **`spotcast_account`**      | Top-level & User | *(Optional)* Named Spotcast account from your Home Assistant `spotcast` config when `playback_engine` is `"spotcast"`.                                                                                                                   |
| **`karaoke_hide_explicit`** | Top-level & User | `true` or `false`. Hides explicit tracks in Karaoke mode; user-level values override the top-level setting.                                                                                                                              |
| **`id`**                    | User only        | Unique lowercase identifier used for local storage keys and the profile dropdown.                                                                                                                                                        |
| **`name`**                  | User only        | Display name shown in the profile switcher.                                                                                                                                                                                              |
| **`spotify_client_id`**     | User only        | Each person's Spotify Developer App Client ID for OAuth login.                                                                                                                                                                           |
| **`ha_refresh_helper`**     | Top-level & User | Specify here if the user's Spotify token helper does not follow `input_text.cdshelf_<id>`.                                                                                                                                               |

### 5. Open in Browser or Kiosk Mode

Navigate to:

* Standard display: `http://<YOUR_HA_HOST>:8123/local/cdshelf/index.html`
* Stretched bar display: `http://<YOUR_HA_HOST>:8123/local/cdshelf/index1.html`


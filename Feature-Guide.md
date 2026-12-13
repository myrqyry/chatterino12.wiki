# Feature guide

### Use native chat
Organize rooms with the split notebook, tabs and favorites. Supported Twitch, Kick, YouTube and TikTok public-room paths differ in credentials and capability. Public read-only rooms have connection status and reconnect controls; provider authentication and account actions are not interchangeable. Favorites and confirmed recent rooms are hidden in Streamer Mode, which also suspends new recent-room recording.

### Follow the OBS theme
Open **General → Interface → Theme → Follow OBS theme**. The native dock inherits the active Qt palette, including Colorway and other OBS themes. Separate Chatterino JSON themes remain available. Preferences and accounts are independent of a standalone Chatterino installation.

### Share selected rooms with Overlay Kit
Open the desired rooms. In **Tools → Chatterino12 Settings**, enter only rooms you want to share (for example, twitch:example). Enable the read-only local overlay stream and automatic discovery, keep the documented default port 5220, then save. Room-name discovery is a separate opt-in. In Overlay Kit, use the normal matching-channel browser-source URL and Automatic feed selection; grant local network permission only to the trusted editor. Native-only mode fails rather than silently falling back.

### Protect accounts and live control
Incoming actions and event outputs are disabled by default. Use per-room permissions and read-only grants; keep paired HTML files and token-bearing links private. Reapply settings to disconnect clients; rotate tokens when revoking old links. The browser bridge exposes no network-accessible action API.

## Detailed references

- [README](https://github.com/myrqyry/chatterino12/blob/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2/README.md)
- [OBS SETTINGS](https://github.com/myrqyry/chatterino12/blob/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2/docs/OBS_SETTINGS.md)
- [CHAT EVENT BRIDGE](https://github.com/myrqyry/chatterino12/blob/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2/docs/CHAT_EVENT_BRIDGE.md)
- [DISTRIBUTION](https://github.com/myrqyry/chatterino12/blob/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2/docs/DISTRIBUTION.md)

---

Documented against [public source f5006ad](https://github.com/myrqyry/chatterino12/tree/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/chatterino12/blob/main/README.md).

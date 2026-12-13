# Troubleshooting

- Dock absent: verify the plugin installation, experimental marker, matching OBS/Qt ABI and startup logs; restart rather than hot-reloading.
- Room disconnected: inspect its own connection state and provider-specific authentication or URL requirements.
- Overlay discovery unavailable: check explicitly shared rooms, loopback port, saved permissions and browser local-network access. A grant alone does not establish provider health.
- Privacy: do not share configuration, tokens, paired HTML or screenshots containing account information.
- Linux has exercised native dock behavior and real chat, but complete authenticated-provider coverage, Windows/macOS module packaging and stable binary releases are not established.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/chatterino12/issues)

---

Documented against [public source f5006ad](https://github.com/myrqyry/chatterino12/tree/f5006ad2dfd4ea1179bffc2c61e411eac436e2d2) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/chatterino12/blob/main/README.md).

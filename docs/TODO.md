# Zensical migration TODO

Tracked here per the fleet migration's standing rule: anything the Zensical
cutover drops that a human should know about, without an agent guessing at
a reimplementation. This file is auto-excluded from the build via
`exclude_docs: **/TODO.md` in `mkdocs.yml`.

## Dropped: og:image:width / og:image:height on social cards (cosmetic only)

The old `hooks/social_image.py` (removed, replaced by `overrides/main.html`)
read each MicroSim screenshot's real pixel dimensions and injected
`og:image:width` / `og:image:height` meta tags alongside `og:image`. A Jinja
template override can't read an image file's dimensions at render time, so
`overrides/main.html` emits `og:image` / `twitter:image` without the
dimension hints.

This is cosmetic, not a functional regression: Open Graph consumers (Slack,
Teams, iMessage, etc.) render the unfurl fine without explicit width/height
— they use the tags only as a layout hint to avoid a reflow. No action
needed unless a future social-card tool wants that hint back.

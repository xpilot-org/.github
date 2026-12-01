<img src="xpilot-icon.png" alt="XPilot" width="72" align="right">

# XPilot

**Multiplayer space action since 1991.** Thrust, shoot, and steal the
ball in a 2D gravity world, against pilots anywhere on the Internet.
XPilot was one of the first action games people played with each other
online, and it is still flying.

### ▶ Play now: [play.xpilot.org](https://play.xpilot.org)

Pick a live server and join from your browser tab. No install.

## Bringing XPilot to the web era

XPilot was built before the web. These four repos bring it to today's
internet without breaking the Classic, NG, TNG, or Infinity servers and
clients people already run. The full story is at
[www.xpilot.org/modern/](https://www.xpilot.org/modern/).

| Repo | What it is |
| --- | --- |
| [**xpilot-web**](https://github.com/xpilot-org/xpilot-web) | The umbrella: protocol specs (HTTPS meta, WebTransport / WebSocket), the `xpilot-edge` sidecar that gives any server browser play, reference server patches, and the roadmap |
| [**xpilot-play**](https://github.com/xpilot-org/xpilot-play) | The [play.xpilot.org](https://play.xpilot.org) portal: live lobby, one-click Join, Direct Connect |
| [**xpilot-js**](https://github.com/xpilot-org/xpilot-js) | XPilot JS, the native TypeScript + Canvas browser client |
| [**xpilot-meta**](https://github.com/xpilot-org/xpilot-meta) | The HTTPS meta server at `meta2.xpilot.org`, which lists every live game |

## Classic XPilot

- [**xpilot-classic**](https://github.com/xpilot-org/xpilot-classic): the
  Classic 4.5.5 source with its history, and
  [Linux releases](https://github.com/xpilot-org/xpilot-classic/releases/latest)
- [**xpilot.org**](https://github.com/xpilot-org/xpilot.org): the
  [www.xpilot.org](https://www.xpilot.org) website, with the game's
  history, maps, and community pages

## Run a server

Start `xpilots` and it registers with `meta.xpilot.org`. To let browsers
join directly, run the [`xpilot-edge` sidecar](https://github.com/xpilot-org/xpilot-web/tree/main/sidecar)
next to it. Maintaining a fork? The
[reference patches](https://github.com/xpilot-org/xpilot-web/tree/main/patches)
add HTTPS meta to Classic, NG, TNG, and Infinity, and we're happy to help.

Contact: [maintainers@xpilot.org](mailto:maintainers@xpilot.org)

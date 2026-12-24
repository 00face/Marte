# Marte Suite

Marte and Phobos are complementary userscripts for itch.io. Install either one on its own, or install both for their shared suite controls.

## Components

### Marte — itch.io Power Suite

Marte curates itch.io pages with game, creator, comment, and tag filtering; background page loading; tag inspection; and tools to review or back up your settings.

### Phobos — itch.io Desktop Companion

Phobos adds configurable library layouts, theme controls, and jam, feed, and devlog tickers. It includes an optional local bridge for pairing and game-install workflows. Bridge requests stay on loopback (`127.0.0.1`). Phobos also exposes optional integration hooks for Deimos; Deimos is distributed separately and is not included in this repository.

## Install the userscripts

Use a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/), [ScriptCat](https://scriptcat.org/), or [Violentmonkey](https://violentmonkey.github.io/) and open either install link:

- [Install Marte](https://raw.githubusercontent.com/00face/Marte/main/marte.js)
- [Install Phobos](https://raw.githubusercontent.com/00face/Marte/main/phobos/phobos.js)

Review and accept the permissions requested by your userscript manager. Marte needs access to itch.io and its subdomains for live tag lookups. Phobos requests loopback access for its optional bridge. Chromium based browsers may require **Allow User Scripts** to be enabled for the manager.

Both scripts declare their GitHub raw URLs as update and download sources, so compatible userscript managers can check for updates from this repository.

## Set up the optional Phobos bridge

The browser userscript provides Phobos's page features without the local bridge. To use bridge features, install Node.js 22.3 or newer, Python 3, and Zenity for the native pairing prompt, then run:

```sh
node ./phobos/phobos.js setup
```

Setup exports the bundled browser userscript, runs local diagnostics, and starts the loopback bridge. Import the exported `.user.js` file once in Tampermonkey or Violentmonkey. Keep the bridge running while using its paired features. Run `node ./phobos/phobos.js --help` for the available commands and options.

## Development checks

```sh
node --check marte.js
node --check phobos/phobos.js
```

These checks confirm JavaScript syntax. They do not replace browser and userscript-manager testing.

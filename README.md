# Forager ZMK Module

PandaKB firmware and ZMK module for the [Forager split keyboard](https://github.com/carrefinho/forager).

Use `main` for XIAO-compatible controllers with S140 7.3.0. For a NoLogo Super nRF52840 with XIAO pinout, a `NICENANO` boot drive and S140 6.1.1, use the [super-nrf52840 branch](https://github.com/PandaKBLab/forager-zmk-module/tree/super-nrf52840).

[ZMK Studio](https://zmk.dev/docs/features/studio) is supported and enabled by default.

Featuring the awesome [zmk-rgbled-widget by caksoylar](https://github.com/caksoylar/zmk-rgbled-widget).

# Usage

Add these lines to `config/west.yml` in your `zmk-config` repository:

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: pandakb
      url-base: https://github.com/PandaKBLab
    - name: caksoylar
      url-base: https://github.com/caksoylar
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: main
      import: app/west.yml
    - name: forager-zmk-module
      remote: pandakb
      revision: main
    - name: zmk-rgbled-widget
      remote: caksoylar
      revision: main
  self:
    path: config
```

Then add `forager_left` and `forager_right` shields to your `build.yaml`:

```yaml
---
include:
  - board: xiao_ble//zmk
    shield: forager_left rgbled_adapter
    snippet: studio-rpc-usb-uart
  - board: xiao_ble//zmk
    shield: forager_right rgbled_adapter
```

For more information on ZMK Modules and building locally, see [the ZMK docs page on modules.](https://zmk.dev/docs/features/modules)

To customize behavior of the RGB LED, see [rgbled-widget documentation.](https://github.com/caksoylar/zmk-rgbled-widget)

## Keymap Editor

The repository includes `config/forager.keymap` and `config/forager.json` for
[Keymap Editor](https://nickcoutsos.github.io/keymap-editor/). Connect this
repository in the editor and select the Forager keymap. Changes saved by the
editor update the config keymap, which takes precedence over the shield's default
keymap when building this repository. The JSON layout follows the shield's
34-key physical layout. Push the changes to GitHub to trigger a firmware build.

The shield keymap remains the default for other repositories using this project
as a module; changes to the config keymap do not update that default.

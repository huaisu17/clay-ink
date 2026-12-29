# Clay & Ink

English | [Chinese](README.zh-CN.md)

Two Claude-inspired color themes for Mira. **Paper** pairs warm ivory with terracotta. **Ink** uses charcoal and a softer apricot accent. Both include chat bubbles, sidebar and composer colors, syntax highlighting, and a 16-color ANSI terminal palette.

![Color samples for Paper and Ink](pro.mira/cover.png)

The illustration previews the palettes. Mira keeps its own fonts and layout.

## Install

1. In Mira, open **Settings → Plugins** and install **Clay & Ink** when listed. To try it directly, download the [v1.0.0 archive](https://github.com/huaisu17/clay-ink/archive/refs/tags/v1.0.0.zip) and unzip it. Under **Add your own → Add from local folder**, select the folder containing `plugin.json`.
2. Open **Settings → Appearance & Language** and choose **Clay & Ink · Paper** or **Clay & Ink · Ink**.
3. To switch back, choose your previous theme. You can then uninstall the plugin under **Plugins**.

## Scope and verification

The plugin contains theme data and artwork. It requests no permissions, runs no scripts, and has no network or model dependencies.

The editable JSON files live in [pro.mira/themes](pro.mira/themes). Run `mirasim-publish plugin check .` from the repository root to check the package. Both themes pass Mira's 13 text contrast checks.

Independent community project, unaffiliated with Anthropic or Mira. No Claude logos or font files are included. [MIT license](LICENSE).

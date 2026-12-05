# KlipperScreen Server (link only)

A dummy plugin: it installs no service and no scripts.

Its only purpose is to add a **KlipperScreen Server** button to the dashboards of
**api-server** (SoC) and **Mode Monitor** (Tunneled), pointing to:

`http://opencreatorsbc.local:8085`

## Requirements

A KlipperScreen remote view must already be running on the SBC on port `8085`.
This plugin does not provide it.

## Install (on the Creator 5)

```sh
oc-plugin install https://github.com/pappicio/klipperscreen-server
```

The button appears after reloading the api-server page, and within about a minute
on Mode Monitor.

To use a different address or port, edit `open_link` in `opencreator-plugin.json`.

## Remove

```sh
oc-plugin remove klipperscreen-server
```

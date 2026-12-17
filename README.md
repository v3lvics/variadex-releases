# Variadex release feed

Public Velopack update feed for the Variadex launcher. The private source repository publishes
launcher update metadata, installers, and packages here. Keep prior release assets so existing
delta updates remain usable.

The current app catalog is the generated `index.json` in
[`unknown-566/variadex-apps`](https://github.com/unknown-566/variadex-apps). Its `apps/<id>/`
metadata and releases control what appears in Discover. `catalog.json` here is a compatibility
snapshot for Variadex 0.2.14; current launcher versions read the generated app index instead.

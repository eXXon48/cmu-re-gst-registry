# GStreamer registry

`cmu-re-gst-registry` · Revised Store package · Mazda CMU150, firmware 74.00.324A

GStreamer keeps its plugin registry in a tmpfs home, so every boot rescans all plugins. GST_REGISTRY points it at the package directory on data_persist, so Android Auto sets up its session faster.

## Why

GStreamer 0.10 keeps its plugin registry in the home directory of the user, which on this unit is `/root`, a link into tmpfs. So the registry is lost at every power-off and every boot rescans all plugins, which delays the first media pipeline, Android Auto audio among them. `GST_REGISTRY` points it at the package directory on `data_persist`, so the scan is done once.

## What it changes

| File | How | Why |
|---|---|---|
| `/etc/profile` | 3way | GStreamer 0.10 takes its home from the passwd entry (/root, a link into tmpfs), so its plugin registry is lost on every boot; GST_REGISTRY points it at the package directory on data_persist, and every service started by the service manager inherits it |

New files (in the package directory on `data_persist`): `gst/README`.

`xml-node` edits address single nodes by XPath; `3way` edits are small diffs against the stock file. The Store merges them with every other installed package, refuses a real clash, and takes them back out on uninstall. No stock file is replaced as a whole.

## Install and uninstall

Install from the Revised Store app on the unit, then restart. Uninstall the same way: after the restart the unit behaves as stock again.

Safety: every change is recorded in the Store's vanilla index, so the boot-loop tripwire reverts it on its own if the unit fails to boot several times in a row. No package edits the boot script above the tripwire line.

## Requires

- `cmu-re-store (>= 0.13.4)`

## Part of

- `cmu-re-speedup-boot`

## Develop

```sh
sh test/run.sh                                  # manifest and payload checks
sh tools/mkpkg.sh <version> <rvp-pack> out.rvp   # build the .rvp
```

Releases: a `dev/vN` tag on `develop` gives a dev prerelease, a `vN` tag on `main` a release; CI packs the `.rvp` and attaches it to the GitHub release.

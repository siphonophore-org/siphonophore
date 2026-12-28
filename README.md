<img src="brand/siphonophore/banner.svg" alt="Siphonophore: Purpose-built plugins that extend Jellyfin administration" width="100%">

# Siphonophore

The heart of Siphonophore and its Jellyfin plugin repository.

## Installing

1. In Jellyfin, open **Dashboard > Plugins > Repositories**, select **Add Repository**, enter the URL of the channel you want and select **Save**.
2. Open the **Catalog** tab, find the plugin and select **Install**.
3. Restart Jellyfin when it asks.

### Stable

Releases that are ready for everyday use. Start here.

```
https://repo.siphonophore.org/stable
```

### Unstable

Test builds that are still being tried out, and only those. Test builds can break things, so keep a backup of your Jellyfin data.

```
https://repo.siphonophore.org/unstable
```

Add only one of the two. Each lists only its own builds, and an unstable build always sorts after every stable release, so with both added Jellyfin offers the unstable builds.

## Projects

| | Project | What it does | Docs |
| --- | --- | --- | --- |
| <img src="brand/necto/logo.svg" width="40"> | [Necto](https://github.com/siphonophore-org/necto) | Tools to keep your Jellyfin server reachable, secure and healthy. | [necto.siphonophore.org](https://necto.siphonophore.org) |
| <img src="brand/zooid/logo.svg" width="40"> | [Zooid](https://github.com/siphonophore-org/zooid) | Keeps your whole collection of Jellyfin servers in sync with one another. | [zooid.siphonophore.org](https://zooid.siphonophore.org) |
| <img src="brand/bract/logo.svg" width="40"> | [Bract](https://github.com/siphonophore-org/bract) | Generates custom artwork for videos and folders in your Jellyfin library. | [bract.siphonophore.org](https://bract.siphonophore.org) |
| <img src="brand/pneuma/logo.svg" width="40"> | [Pneuma](https://github.com/siphonophore-org/pneuma) | A clean Kodi skin for Jellyfin, with rows, pages and a player of its own. It installs in Kodi from its own repository, not from the two channels here. | [kodi.siphonophore.org](https://kodi.siphonophore.org) |
| <img src="brand/stolon/logo.svg" width="40"> | [Stolon](https://github.com/siphonophore-org/stolon) | Shared components and services for Siphonophore's Jellyfin plugins. It is a library the plugins build on, not a plugin to install. | |

Necto, Zooid and Bract are the plugins the two channels list.

## Releasing

Each plugin publishes its own GitHub releases. This repository turns them into the two manifests that `repo.siphonophore.org` serves.

| Channel | URL | Lists | Version |
| :--- | :--- | :--- | :--- |
| Stable | `https://repo.siphonophore.org/stable` | Every published release that is not a pre-release | `JJ.JJ.F.B`, such as `12.4.0.0` |
| Unstable | `https://repo.siphonophore.org/unstable` | Every pre-release, and no stable release | `JJ.JJ.YYYY.N`, such as `12.4.2026.1` |

`JJ.JJ` is the Jellyfin version the release targets. An unstable version holds the year and a count that goes up by one with each unstable build, so it sorts after every stable release and after the builds before it.

### Stable Release

1. On the plugin's `unstable` branch, set `version` and the `changelog` in `build.yaml`, and push.
2. Run **Sync Branches** with `promote` from the plugin's Actions tab. It moves `main` to `unstable`. A bug fix is made on `main` instead, and the sync carries it to `unstable`.
3. Every push to `main` builds the zip into a draft release named `v<version>`. Start **Create/Update Release Draft** by hand when the push only changed `build.yaml`.
4. Open the draft, check its notes and its zip, and publish it.
5. The plugin's **Publish Plugin** workflow sends this repository a `plugin-released` event, and the stable manifest lists the release.

### Unstable Release

**Release Unstable** in each plugin builds its `unstable` branch and publishes it as a pre-release.

* It runs every Friday at 15:00 UTC, and skips when nothing changed since the last unstable build.
* Start it by hand from the plugin's Actions tab to release on any other day. It takes no input.
* It takes the last unstable build's count plus one, and the count starts at 1 each year. Only published pre-releases with a zip count, so a failed run takes no number.
* It sets the version for its own build only, so `build.yaml` keeps the stable version.
* Releases are immutable once published, so it builds into a draft and publishes the draft once the zip is in.
* Its notes list the commits since the last unstable build.

### Manifests

[scripts/build_manifests.py](scripts/build_manifests.py) builds both manifests from each plugin's releases, and the [Publish workflow](.github/workflows/publish.yaml) runs it. It runs every six hours, when [plugins.json](plugins.json) changes, when a plugin sends a `plugin-released` event, and by hand from the Actions tab. A release without a zip is left out.

A plugin sends the event with this step, which needs a `SIPHONOPHORE_DISPATCH_TOKEN` secret, a fine-grained token with **Contents: Read and write** on this repository. Without it a release is listed on the next six-hourly rebuild.

```yaml
- name: Update the Siphonophore repository
  env:
    GH_TOKEN: ${{ secrets.SIPHONOPHORE_DISPATCH_TOKEN }}
  run: gh api repos/siphonophore-org/siphonophore/dispatches -f event_type=plugin-released
```

`repo.siphonophore.org` is two Cloudflare redirect rules. `/stable` sends to `manifest.json` and `/unstable` to `manifest-unstable.json` on this repository's `main` branch. GitHub caches the raw files for up to five minutes, so a release can take that long to appear.

To list a new plugin, add it to [plugins.json](plugins.json) with its repository, GUID and catalog details. Each release needs a plugin zip whose `meta.json` carries the same GUID and a `targetAbi`. A plugin shows in a channel once it has a release there.

A new project also needs its artwork in [brand](brand), an entry in [data/brand.json](data/brand.json), a row in the tables on this page, and its card on the [organization profile](https://github.com/siphonophore-org/.github/tree/main/profile).

## Brand

[brand](brand) holds only images: each project's logos and artwork, which every repository and the plugin catalog load from here. Every logo is a placeholder until the final artwork is made.

| | Project | Color |
| --- | --- | --- |
| <img src="brand/siphonophore/logo.svg" width="40"> | Siphonophore | `#0B3D4F` |
| <img src="brand/necto/logo.svg" width="40"> | Necto | `#00A4DC` |
| <img src="brand/zooid/logo.svg" width="40"> | Zooid | `#AA5CC3` |
| <img src="brand/bract/logo.svg" width="40"> | Bract | `#E0763A` |
| <img src="brand/pneuma/logo.svg" width="40"> | Pneuma | `#30A46C` |
| <img src="brand/stolon/logo.svg" width="40"> | Stolon | `#6E7781` |

| File | Use |
| --- | --- |
| `logo.svg` | The square mark. It is the only file drawn by hand, and the SVGs below are built from it. |
| `banner.svg` | The banner at the top of the project's README: its name and subtitle on a color band, over its logo. |
| `catalog.svg` | The 16:9 image the Jellyfin plugin catalog shows: the logo on the project's color. |
| `catalog.png` | The same image at 1920×1080, which a plugin's build puts in its zip as the installed plugin's image. Plugins only. |
| `card.svg` | The project's tile on the organization profile. It follows the reader's light or dark theme. Siphonophore itself has none. |

To change the artwork:

1. Replace `brand/<project>/logo.svg`. It needs a `viewBox`.
2. Change the name, subtitle, colors, or card text in [data/brand.json](data/brand.json) if they change too.
3. Run `python3 scripts/build_brand.py` to build the banner, catalog image, and card again.
4. Export `catalog.svg` to `catalog.png` at 1920×1080 for each plugin.
5. Commit them with the logo.

# OneDev for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [OneDev](https://onedev.io/) —
an open-source DevOps platform with Git hosting, code review, issue
tracking and CI/CD pipelines in a single container — for TerraMaster NAS
devices running TOS 7.0+.

OneDev is an open-source DevOps platform: it hosts Git repositories,
reviews code, tracks issues and runs CI/CD pipelines from a web UI on
port 6610. Packaged from the official OneDev Docker image (MIT license).
On first start OneDev shows the setup wizard; create the admin account
there — this package sets no default password. The Git-over-SSH port
6611 is not published by this package. Docker-based CI job execution
needs the host Docker socket, which this package deliberately does not
mount; mount it yourself if you want Docker-based job execution.
OneDev runs on Java and uses more memory than most apps on this store,
so keep enough free RAM on the NAS.

## Package contents

The submitted package (`onedev-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development Guide,
Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `onedev-fe2131art.lang` | Multilingual listing text (26 languages) |
| `onedev-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`1dev/server:17.2.9` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image runs as root
by design and mounts the data folder at `/opt/onedev`, where the
embedded database, repositories, search index, configuration and the
admin account live; the entrypoint fills an empty server home from the
image on first boot, as documented upstream. The image ships no
built-in healthcheck; the package probes `/` with the image's own
`curl`, which answers 200 once the web server is up, including while
the first-run setup wizard is pending.

Web UI port: **18098** (host) → 6610 (container). The Git-over-SSH
port 6611/tcp exposed by the image is intentionally not published by
this package.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/onedev/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The publisher must match the developer name registered on the TOS
Developer Platform.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-onedev#privacy-policy

## Licence

Upstream licence: MIT (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.

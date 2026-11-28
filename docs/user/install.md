# Installing

Each release on the [Releases page](https://github.com/Zena4L/shipyard/releases) has:

| File | What it is |
|---|---|
| `shipyard_VERSION-1_amd64.deb`, `shipyard_VERSION-1_arm64.deb` | Debian and Ubuntu packages |
| `shipyard-VERSION-1.x86_64.rpm`, `shipyard-VERSION-1.aarch64.rpm` | Fedora packages |
| `shipyard-VERSION-linux-x86_64.tar.gz`, `shipyard-VERSION-linux-aarch64.tar.gz` | Linux's two binaries (static: any distribution), the systemd units and the AppArmor profile |
| `shipyard-VERSION-macos-arm64.tar.gz` | The Mac's `shipyard` and the Linux guest its VM boots |
| `Shipyard-VERSION-macos-arm64.app.zip` | The desktop app for a Mac |
| `shipyard-VERSION-guest-arm64.tar.gz` | The Mac's guest alone (the same as in the Mac's tarball) |
| `SHA256SUMS`, `shipyard-VERSION-BINARY-PLATFORM.cdx.json` | Every file's checksum; each binary's SBOM (CycloneDX) |
| `shipyard-VERSION-guest-apks.tar.gz`, `shipyard-VERSION-guest-sources.tar` | The guest's Alpine packages and their sources (to rebuild it, and its GPL sources) |

Check what you downloaded first ([below](#checking-a-download)). To build from the
source instead, see [Install from source](README.md#install-from-source).

## Linux

Check [Requirements](README.md#requirements) first (Linux 5.11 or later, cgroup v2).

**Debian and Ubuntu:**

```sh
sudo apt-get install ./shipyard_VERSION-1_amd64.deb      # or _arm64
```

**Fedora:**

```sh
sudo dnf install ./shipyard-VERSION-1.x86_64.rpm          # or .aarch64
```

A package puts `shipyard` and `shipyard-runtime` in `/usr/bin`, and pulls in what
rootless containers need as recommendations (`uidmap` or `shadow-utils`, and `passt`).
Where AppArmor 4 runs (Ubuntu 23.10 and later), it places and loads Shipyard's
profile, which rootless containers need there ([what it grants](README.md#ubuntu-2310-and-later-apparmor));
it never replaces a copy of the profile you installed yourself. Removing the package
unloads its profile.

It **starts nothing and enables nothing.** The systemd units are installed for you to
enable:

- containers with a restart policy back after a reboot: `shipyard-stop` and
  `shipyard-recover` ([systemd units](https://github.com/Zena4L/shipyard/blob/main/contrib/systemd/README.md));
- Docker's API on its socket for Docker's own clients: `shipyard.socket` (the same
  page). `docker compose` through `shipyard compose`, and the desktop app, start the
  API by themselves without it.

`shipyard doctor` says whether each is enabled and what your host lacks.

**Any other distribution:** unpack the tarball and install the binaries with mode
`0755` (Shipyard refuses to run setuid or setgid):

```sh
tar -xzf shipyard-VERSION-linux-x86_64.tar.gz
cd shipyard-VERSION-linux-x86_64
sudo install -m 0755 shipyard shipyard-runtime /usr/local/bin/
```

The units and the AppArmor profile are in its `contrib/` (each directory's README says
how to install them).

## Mac

Shipyard runs on Apple Silicon Macs with macOS 13 or later ([macOS](macos.md)).

Download with `curl` (or `gh release download`): a file a browser downloads is
quarantined, and macOS then refuses to run what isn't notarized (below).

```sh
curl -fLO https://github.com/Zena4L/shipyard/releases/download/vVERSION/shipyard-VERSION-macos-arm64.tar.gz
tar -xzf shipyard-VERSION-macos-arm64.tar.gz
```

Keep the `bin/shipyard` and the `guest/` beside it together: Shipyard boots the guest
it finds next to its own directory. For example, under your home:

```sh
mkdir -p ~/.local/opt
mv shipyard-VERSION-macos-arm64 ~/.local/opt/shipyard
sudo mkdir -p /usr/local/bin
sudo ln -s ~/.local/opt/shipyard/bin/shipyard /usr/local/bin/shipyard
shipyard doctor                                                     # finds the guest
shipyard run --rm alpine echo hello                                 # starts the VM
```

The guest must be yours or root's, and writable by no one else: one another user could
change isn't booted. Keep it out of Desktop, Documents and Downloads: macOS guards
those folders, and `shipyard vm install` (Docker's clients through the VM's socket)
refuses a binary or guest in one. The desktop app finds `shipyard` in
`/usr/local/bin` or `/opt/homebrew/bin`, or the one you choose in its Settings.

**The desktop app** (`Shipyard-VERSION-macos-arm64.app.zip`): unzip it and move
`Shipyard.app` to `/Applications`. It runs the `shipyard` above to start the VM
([desktop app](desktop.md)).

**Not notarized:** the binary and the app are signed ad hoc, not by an Apple developer
identity, so macOS's Gatekeeper refuses them when they're quarantined (downloaded by a
browser): "Apple could not verify…". Once you've checked the download, either allow it
in **System Settings → Privacy & Security → Open Anyway**, or remove the quarantine:

```sh
xattr -dr com.apple.quarantine ~/.local/opt/shipyard /Applications/Shipyard.app
```

**Homebrew** (from 1.0.0, not for release candidates):

```sh
brew install zena4l/shipyard/shipyard
```

## Checking a download

Every file is attested by the release workflow that built it, from its tag (GitHub's
artifact attestations, signed through Sigstore). With GitHub's CLI:

```sh
gh attestation verify FILE --repo Zena4L/shipyard \
    --signer-workflow Zena4L/shipyard/.github/workflows/release.yml \
    --source-ref refs/tags/vVERSION
```

And the checksums (keep each file's name as it was published):

```sh
sha256sum -c SHA256SUMS --ignore-missing          # on a Mac: shasum -a 256 -c …
```

The Linux binaries and the Mac's guest are reproducible: built again from the tag, they
are the same bytes ([Releases](https://github.com/Zena4L/shipyard/blob/main/docs/DEVELOPMENT.md#releases)).

## Licences

Shipyard is Apache-2.0. What's built into it is listed with its licence in
`THIRD-PARTY-LICENSES.html` (in each tarball, the app's resources, and a package's
`/usr/share/doc/shipyard/`). The Mac's guest is Alpine Linux's packages, GPL-2.0 ones
among them: its `SOURCES` names each one, and the release's `guest-sources.tar` holds
their sources.

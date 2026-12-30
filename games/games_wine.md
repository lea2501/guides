# Wine

## Install on Debian / Devuan (amd64)

Choose distribution packages or WineHQ packages. Do not install both sets
at once. Always run Wine and games as your regular user, never as root.

### Distribution packages

For Debian 13 Trixie / Devuan 6 Excalibur, including 32-bit applications:

```sh
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install --install-recommends wine wine64 wine32:i386
wine --version
```

### WineHQ packages (alternative)

Use the repository matching the installed distribution's Debian base:

| Debian | Devuan | WineHQ suite |
| --- | --- | --- |
| 13 Trixie | 6 Excalibur | trixie |
| 12 Bookworm | 5 Daedalus | bookworm |

The following example is for **Trixie / Excalibur, amd64**. For another release,
change the suite and consult the [WineHQ installation instructions](https://gitlab.winehq.org/wine/wine/-/wikis/Debian-Ubuntu).
Before switching an existing installation, close Wine applications and review
APT's proposed package changes. Remove old WineHQ entries (such as bullseye)
from sources.list or sources.list.d; do not keep duplicate repository entries.

```sh
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install ca-certificates wget
sudo install -d -m 0755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key
sudo chmod 0644 /etc/apt/keyrings/winehq-archive.key
sudo wget -O /etc/apt/sources.list.d/winehq-trixie.sources https://dl.winehq.org/wine-builds/debian/dists/trixie/winehq-trixie.sources
sudo apt update
sudo apt install --install-recommends winehq-stable
```

Choose **one** branch: winehq-stable, winehq-devel, or winehq-staging.
Replace the package in the last command to select another branch. Do not use
apt-key add; the repository's .sources file references its dedicated keyring.
WineHQ packaging and multiarch requirements may change in future releases.

## Install a Windows game manually

Use a separate prefix for each game. A prefix contains Wine's Windows
environment (drive_c, registry, etc.), not just the game's files. Without
WINEPREFIX, Wine uses ~/.wine. Replace the example paths and executable names:

```sh
export WINEPREFIX="$HOME/Games/wine/my_game"
mkdir -p "$WINEPREFIX"
wineboot -u
cd "$HOME/Downloads/my_game_installer"
wine ./setup.exe
```

To configure or launch the same prefix in another terminal:

```sh
WINEPREFIX="$HOME/Games/wine/my_game" winecfg
WINEPREFIX="$HOME/Games/wine/my_game" wine "$HOME/Games/wine/my_game/drive_c/Games/My Game/game.exe"
```

Do not force WINEARCH=win32 by default: support depends on the Wine build.
An existing prefix's architecture cannot be changed with WINEARCH.

# Lutris

## Install

On Debian / Devuan, when available in the configured repositories:

```sh
sudo apt update
sudo apt install lutris
```

On Arch:

```sh
sudo pacman -S lutris
```

## Run from sources (optional)

Install the packaged version first to obtain dependencies. The source version
may need additional or newer dependencies; see the [Lutris README](https://github.com/lutris/lutris).

```sh
mkdir -p "$HOME/src"
git clone https://github.com/lutris/lutris.git "$HOME/src/lutris"
"$HOME/src/lutris/bin/lutris"
```

Connect supported store accounts as needed. To add a manually installed game,
choose the Wine runner and set its executable and Wine prefix. Select the
intended Wine version in the runner options; it can differ from system Wine.

# DXVK

DXVK translates Direct3D 8/9/10/11 to Vulkan. Direct3D 12 uses VKD3D-Proton.
Install working Vulkan drivers for the GPU and architectures required by the
selected Wine runner. Driver requirements vary with the DXVK version.

## With Lutris

Enable DXVK in the game's runner options and choose a version compatible with
the GPU and driver. Lutris handles installation into the prefix. Disable the
option there when no longer needed.

## Manual installation

Download an [official DXVK release](https://github.com/doitsujin/dxvk/releases)
and follow its [installation instructions](https://github.com/doitsujin/dxvk#how-to-use):
copy the appropriate DLLs into the prefix and configure native DLL overrides
in winecfg. The upstream setup_dxvk.sh script was removed; do not assume a
third-party setup_dxvk helper exists on the system.

To undo a manual installation, remove only the DXVK DLLs you installed and their
overrides, then run wineboot -u for that prefix to restore Wine files. Do not
mix manual installation with Lutris DXVK management in the same prefix.

# Run a game without network access

Use a dedicated prefix. Close its Wine applications before switching to offline
mode: an existing wineserver or launcher outside the sandbox can defeat the
intended isolation. To stop that prefix's processes, **save your progress first**:

```sh
WINEPREFIX="$HOME/Games/wine/my_game" wineserver -k
```

Use the wineserver belonging to the selected Wine runner if it differs from
the system version. The command closes all Wine applications in that prefix.

## Debian / Devuan: Firejail

Firejail does not require systemd. --net=none creates a network namespace
without external connectivity, including access to the host's localhost.

```sh
sudo apt install firejail
WINEPREFIX="$HOME/Games/wine/my_game" firejail --noprofile --net=none wine "$HOME/Games/wine/my_game/drive_c/Games/My Game/game.exe"
```

--noprofile avoids automatic application profiles: this example isolates the
network but is not a full filesystem sandbox. Launch without sudo. Namespace
creation must be permitted; if Firejail reports an error, do not assume that
the game was isolated.

### From Lutris

In the game's **System options > Command prefix** (enable advanced options if
necessary), enter:

```text
firejail --noprofile --net=none
```

**Runner options > Custom Wine executable** expects the path to an actual Wine
executable, not a full command with arguments. Close existing processes using
that prefix before launching from Lutris.

## Debian with systemd: systemd-run (alternative)

On a system managed by systemd, a system scope can filter IPv4/IPv6 traffic:

```sh
WINEPREFIX="$HOME/Games/wine/my_game" systemd-run --scope -p IPAddressDeny=any wine "$HOME/Games/wine/my_game/drive_c/Games/My Game/game.exe"
```

This uses the system manager and may require authorization to create the scope;
Wine should still run as your regular user. Do not solve permission errors by
running Wine as root. Do not substitute --user and assume equivalent filtering:
support depends on BPF/cgroup delegation.

IPAddressDeny needs kernel/cgroup BPF support. On unsupported systems systemd
can warn and proceed without enforcing the filter; check its output and use
Firejail if filtering is unavailable. This is an IP filter, not a separate
network namespace or a complete sandbox. It cannot isolate an existing Wine
server outside the scope.

References: [systemd resource control](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html),
[Firejail manual](https://manpages.debian.org/trixie/firejail/firejail.1.en.html).

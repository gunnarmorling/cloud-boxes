# Homelab box — Installation

One-time manual install of Fedora Server on a homelab box, from ISO download to key-only
SSH. Needs a monitor and keyboard attached for §3–§5; everything after runs
headless. Host machine for the prep steps: macOS (Linux variants noted where they
differ). The examples call the box `<box>`, the name it gets in the inventory
([provision.md](provision.md)); a box's own firmware keys, settings and hardware
checks are in its page (the N300's in [n300/README.md](../n300/README.md)). Next:
[provisioning](provision.md).

---

## 0. Version note

Fedora 45 is current (released 2026-11-03). If the filenames below 404,
copy the current ones from <https://fedoraproject.org/server/download/>.
Replace `45-1.4` with the current point release throughout.

---

## 1. Download the Server DVD ISO + verify

Fedora Server has **no Live image** — the DVD boots straight into the Anaconda
installer (no desktop). The DVD is self-contained; prefer it over the netinstall
unless you want the leaner base and have wired ethernet during install.

```bash
BASE=https://download.fedoraproject.org/pub/fedora/linux/releases/45/Server/x86_64/iso
curl -LO $BASE/Fedora-Server-dvd-x86_64-45-1.4.iso
# leaner alternative (pulls packages over the network during install):
# curl -LO $BASE/Fedora-Server-netinst-x86_64-45-1.4.iso
curl -LO https://fedoraproject.org/fedora.gpg
curl -LO $BASE/Fedora-Server-45-1.4-x86_64-CHECKSUM

gpg --import fedora.gpg
gpg --verify-files Fedora-Server-45-1.4-x86_64-CHECKSUM   # checksum file is authentic

# verify ONLY the image you downloaded — the CHECKSUM file lists every Server
# image, so a plain `shasum -c` tries (and fails) to open the ones you don't have
grep 'Fedora-Server-dvd-x86_64-45-1.4.iso' Fedora-Server-45-1.4-x86_64-CHECKSUM \
  | shasum -a 256 -c                                      # Linux: sha256sum -c
```

Expect a single `Fedora-Server-dvd-x86_64-45-1.4.iso: OK`. (Feeding the whole
CHECKSUM to `shasum -c` instead also works, but prints harmless "No such file"
errors for the other images and PGP-armor "improperly formatted" warnings —
the `grep` form avoids both.)

The `--verify-files` step is the one to not skip — it proves the checksum itself
wasn't tampered with, not just that the ISO matches some number.

---

## 2. Write to USB stick (macOS)

Raw write to the whole device. **Destroys the stick. Triple-check the node.**

```bash
diskutil list                          # find the stick, e.g. /dev/disk4
diskutil unmountDisk /dev/disk4
sudo dd if=Fedora-Server-dvd-x86_64-45-1.4.iso of=/dev/rdisk4 bs=4m   # rdisk = raw = fast
diskutil eject /dev/disk4
```

`dd` on macOS is silent; press **Ctrl-T** for a progress line.

Linux variant:
```bash
lsblk
sudo dd if=Fedora-Server-dvd-x86_64-45-1.4.iso of=/dev/sdX bs=4M \
        status=progress oflag=direct conv=fsync ; sync
```

---

## 3. Boot the stick (BIOS + first boot; monitor + keyboard attached)

A box without BMC/IPMI needs a screen for this one session. Two goals: make the
firmware boot the stick, and set the persistent settings while you're in there.

### Get into the firmware

Plug in the stick, power on, and **tap Del repeatedly** from the moment the screen
lights up until firmware setup opens. A box whose setup key is not Del names it on
its page. Missing the window boots whatever is on the disk, or nothing on an empty
one: power off and try again.

### Settings to set in setup

- **Boot order:** make the **UEFI** USB entry the first boot option, above the disk
  and any preinstalled OS's entry (on a box that ships with Windows, "Windows Boot
  Manager"). Restore it after install.
- **Fast Boot → Disabled** — otherwise it can skip USB enumeration and boot the
  disk.
- **Secure Boot:** Fedora is signed and normally boots with it on; turn it off
  only if the stick is ignored or errors.
- **CSM / legacy boot → Disabled**, so the stick boots in UEFI mode and the install
  matches it.
- **Restore on AC Power Loss → Power On** — set it now while you're here, so the
  headless box self-recovers after an outage.
- (Optional) **UEFI PXE / network boot** if you ever want unattended re-imaging.

### First boot from the stick

Save & exit; the box boots the stick. At Fedora's GRUB menu choose **"Install
Fedora 45"**; the default, "Test this media & install", repeats what the checksum
verification in §1 already did. It drops you straight into the **Anaconda
installer** (no desktop, no "Try Fedora" step). Let it reach the Anaconda welcome screen, then do the
pre-flight checks below from the installer console *before* committing the
install.

---

## 4. Pre-flight from the installer console (no install yet)

Fedora Server has no live desktop, but Anaconda runs a full Linux underneath. At
the Anaconda welcome screen, switch to a text console with **Ctrl+Alt+F2** (the
SSD is still untouched at this point). Switch back to the installer GUI later
with **Ctrl+Alt+F6** (try F1 if F6 doesn't land). The console starts with a US
keyboard layout; `loadkeys de` switches it to German.

### Back up the embedded Windows license

Only for a box that shipped with Windows. The OEM key is in the firmware MSDM table, not on the SSD — wiping the disk does
not lose it, but grab it anyway. Presence of the file also confirms a genuine
embedded OEM license.

```bash
ls -l /sys/firmware/acpi/tables/MSDM                        # exists? -> there is an embedded key
strings /sys/firmware/acpi/tables/MSDM | tail -1            # the 29-char key (you're root here)
# exact-offset alternative:
dd if=/sys/firmware/acpi/tables/MSDM bs=1 skip=56 count=29 2>/dev/null; echo
```

Note the key down or photograph the screen. (If you ever reinstall Windows it
auto-activates from this table; key entry not required.)

### Hardware sanity

```bash
ls /sys/firmware/efi > /dev/null && echo UEFI || echo LEGACY   # UEFI, else fix CSM in §3
lscpu                  # the CPU, core count and ISA extensions the box's spec lists
ip -br link            # the wired NIC, and the WiFi card (wl…) if the box has one
lsblk -d -o NAME,SIZE,MODEL   # the NVMe target
```

Then **Ctrl+Alt+F6** back to Anaconda.

---

## 5. Install Fedora Server

Back in Anaconda (Ctrl+Alt+F6), work through the spokes:

- **Installation Destination** → select the NVMe, reclaim/delete the preinstalled
  OS's partitions and keep automatic partitioning. Fedora Server lays out LVM with
  an XFS root volume capped well below the disk size; the rest stays unallocated in
  the `fedora` volume group until the bootstrap playbook grows root ([below](#root-volume)).
- **Keyboard** → add the layout of your keyboard, so the installed system's console
  matches its keys.
- **Network & Hostname** → toggle the wired NIC **On** and enable "Connect
  automatically". Doing this here means the box is on the network the instant it
  reboots — essential for a headless install. The host name set here may not survive
  the install; the bootstrap playbook sets it to the box's inventory name.
- **WiFi** (a box without a cable) → connect in the same spoke; the installed system
  keeps the connection. On a board with a separate WiFi antenna, screw it on first:
  without it the card sees networks only intermittently, at single-digit signal,
  and fails to connect. A scan takes several seconds, so `nmcli device wifi list`
  right after `nmcli device wifi rescan` shows nothing.
- Whichever way the box connects, reserve its address in the router. Fedora gives a
  WiFi connection a generated MAC address per network, not the card's, so pick the
  device by name there.
- **Root Account / User Creation** → create your admin user ("Make this user
  administrator"); optionally lock root.
- **Software Selection** → the "Fedora Server" default is already lean; choose
  Minimal or deselect extras if offered, for an even quieter base.
- **Begin Installation** → reboot → pull the stick. Restore the BIOS boot order
  (NVMe first) if you changed it in §3.

Fedora Server boots to `multi-user.target` with **sshd enabled out of the box**
(and Cockpit on `:9090` if you want a web UI), so there's no desktop to strip.
Drop in a dedicated SSH key from your Mac; the bootstrap playbook locks down login.

### Root volume

Fedora Server caps the root volume well below the disk size and leaves the rest
unallocated in the `fedora` volume group. The bootstrap playbook
([provision.md](provision.md) §1) grows root over all of it, since benchmark data
and scratch outgrow the capped size. XFS cannot shrink, so that is one-way: a box
that needs a separate volume gets it carved out before the bootstrap.

### Create a dedicated key (on the Mac)

A key per box keeps it isolated from your other hosts and easy to
revoke.

```bash
# ed25519, dedicated file, passphrase-protected and stored in the macOS keychain
ssh-keygen -t ed25519 -f ~/.ssh/<box> -C "<box>"
ssh-add --apple-use-keychain ~/.ssh/<box>
```

Add a host alias so `ssh <box>` just works and *only* this key is offered:

```bash
cat >> ~/.ssh/config <<'EOF'

Host <box>
    HostName 192.168.1.50          # the box's IP or hostname
    User admin                     # your installer admin user; `build` after provisioning
    IdentityFile ~/.ssh/<box>
    IdentitiesOnly yes
    UseKeychain yes
    AddKeysToAgent yes
EOF
```

### Install the key

```bash
# 1. copy the PUBLIC key to the box — this uses your password, once
ssh-copy-id -i ~/.ssh/<box>.pub admin@192.168.1.50

# 2. confirm key login works
ssh <box> true && echo "key login OK"
```

Password login stays on until the bootstrap playbook ([provision.md](provision.md) §1)
turns it off, which it does only after logging in with the key. Run headless from here
on, straight to [provisioning](provision.md).

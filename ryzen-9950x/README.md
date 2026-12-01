# Ryzen 9 9950X benchmarking box

A desktop box built to order: AMD Ryzen 9 9950X (Zen 5, 16 cores with SMT, so 32
threads, on two 8-core chiplets, AVX-512), ASUS TUF Gaming B850-Plus WiFi, 32 GB
DDR5-6000 in two DIMMs, Samsung 9100 PRO 1 TB NVMe, be quiet! Dark Rock Pro 6. No
discrete graphics card: the display comes from the CPU's integrated graphics.

A homelab benchmarking box: [homelab/](../homelab/README.md) covers its install,
provisioning, maintenance and benchmark sessions, shared with every other box. This
page holds what is particular to this box. Its inventory name, SSH alias, key
(`~/.ssh/ryzen-9950x`) and host name are `ryzen-9950x`. It is on WiFi.

The board's manual is ASUS E24425
([PDF](https://content.abt.com/documents/168601/asus-motherboard-TUF-GAMING-B850-PLUS-WIFI-owners-manual.pdf));
page numbers below refer to it.

## Install notes

- **Display:** the firmware's screens (setup, the GRUB menu) appear only on the
  board's **DisplayPort** output. On HDMI the screen stays black until Linux drives
  it, and the white VGA Q-LED stays lit. The board's USB-C port carries no video.
- **Firmware setup:** **Del**; it opens in EZ mode, **F7** switches to the advanced
  view. The disk was empty, so the box booted the stick without changes to the boot
  order.
- **Q-LEDs:** top-right of the board along its right edge, beside the DIMM slots
  (layout item 18, pages 1-2 and 1-7): CPU red, DRAM yellow, VGA white, boot
  yellow-green. Beside the 8-pin CPU power connectors, top-left, an LED lights if
  that plug is not connected (item 19).
- **WiFi:** Realtek RTL8922AE (WiFi 7, driver `rtw89_8922ae`, interface `wlp8s0`),
  which needs the ASUS WiFi Q-Antenna screwed onto the rear panel.
- Hardware check from the installer console: `lscpu` shows the 9950X, 32 CPUs, 2
  threads per core and `avx512f`; `ip -br link` the 2.5GbE NIC (RTL8125, `eno1`) and
  the WiFi card; `lsblk` the NVMe (931.5 GiB).
- Fedora's automatic partitioning gives root 15 GiB of the 928.9 GiB LVM partition;
  the bootstrap playbook grows it ([install.md](../homelab/install.md#root-volume)).

# ElementalX-N9 with Y-cable OTG charging fixes

A fork of [flar2's ElementalX-N9](https://github.com/flar2/ElementalX-N9)
kernel (branch `ElementalX-5.00`, Android 7.x Nougat) for the **HTC Nexus 9
Wi-Fi (flounder)**. It makes the tablet behave properly when it hosts a USB
accessory and charges at the same time through an OTG Y-cable, for example
as an Android Auto screen powered by a vehicle.

**Full write-up, install steps, prebuilt images and the disclaimer:**
<https://github.com/robertgehring/nexus9-truck-headunit>

Tested only on a Nexus 9 Wi-Fi running stock Android 7.1.1 (N9F27M).
Use at your own risk.

## What changed

| # | File | Change | Why |
|---|------|--------|-----|
| 1 | `drivers/usb/phy/tegra-otg.c` | Y-cable charge current raised from 1.2 A to 1.5 A | Faster charging while hosting an accessory |
| 2 | `drivers/usb/phy/tegra-otg.c` | New option `ycable_no_boost` (on by default): the tablet never powers the USB port from its own battery | Stock drained the battery all night powering the accessory once vehicle power was off |
| 3 | `drivers/usb/phy/tegra-otg.c` | Charging restarts when Y-cable power returns while still in host mode | Stock stayed stuck supplying 5 V until the cable was replugged |
| 4 | `drivers/power/power_supply_extcon.c` | Y-cable power is reported to Android as AC power | Stock logged `Cable Y-cable registration failed: -22` and Android never showed it as charging |
| 5 | `drivers/power/fastcharge.c` | Fast charge on by default | Works from boot with no app needed |
| 6 | `scripts/dtc/dtc-lexer.lex.c_shipped` | Build fix (`yylloc`) | Lets it compile on modern Linux; no effect on the kernel |

Every change is commented in the code, and each commit message explains it.
Click "commits ahead" above, or see the [commit list](../../commits/ycable-otg-charging),
for the exact diffs.

### Side effect

With `ycable_no_boost` on, OTG accessories with no power of their own
(a plain USB stick on a plain OTG cable) won't work. Switch back to stock
behaviour without rebuilding (root):

    echo N > /sys/module/tegra_otg/parameters/ycable_no_boost

## Building

Needs Google's prebuilt `aarch64-linux-android-4.9` GCC toolchain.

    export ARCH=arm64
    export CROSS_COMPILE=/path/to/aarch64-linux-android-4.9/bin/aarch64-linux-android-
    make elementalx_defconfig
    make -j4

Output: `arch/arm64/boot/Image.gz-dtb`.

## Licence

GPL-2.0, like the Linux kernel and ElementalX. All credit for the
ElementalX kernel goes to flar2; the changes above are by Robert Gehring.

Developed with the help of Claude (Anthropic's AI assistant), which wrote much of the code and documentation. Every change was built and tested by me on a real Nexus 9.

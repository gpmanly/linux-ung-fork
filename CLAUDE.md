# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Linux kernel 6.12.48 BSP (Board Support Package) for integrating Microchip LAN966x and LAN969x Ethernet switch processors with Raspberry Pi Compute Module 4 (CM4) running Raspbian OS on ARM64 architecture.

The BSP enables advanced Ethernet switching capabilities, TSN (Time-Sensitive Networking), and industrial networking features on Raspberry Pi hardware through Microchip's LAN966x/LAN969x switch families.

## DSI/LCD Display Support (Working — official RPi 7" panel on DSI1 + LAN966x)

**Goal (met):** DSI LCD panel output simultaneously with the working LAN966x switch
ports. Verified on the target in a single boot: `pixelvalve-1` active with the panel at
`800x480@60` on connector `DPI-1`, `pixelvalve-2` active at `1920x1080@60` on
`HDMI-A-1`, USB keyboard and mouse enumerated via `dwc2`, and `eth1`–`eth4` all present
with zero LAN966x/FDMA errors.

Boot with `device_tree=bcm2711-rpi-cm4-lan966x-dsi.dtb` plus
`dtoverlay=vc4-kms-v3d` and `dtoverlay=vc4-kms-dsi-7inch`. **Do not append `,dsi0`** —
the official 7" panel is wired to DSI1 (its ATTINY/touch/bridge appear at
`0x45`/`0x38`/`0x0c` on i2c bus 10 = `i2c_csi_dsi`), which is the overlay's default
target. `,dsi0` aims it at an empty connector.

### Why it was broken — four independent causes, none of them a DT conflict

The original "known conflict" diagnosis (label collisions around `leds`/`i2c0`/
`emmc2`/`genet`, PCIe `ranges` or IRQ contention) was wrong. The `-dsi` tree
compiles with 0 errors, the LAN966x `leds` node lives at a different path
(`/scb/pcie@7d500000/pci@0,0/switch@0,0/leds`), and commit `b512a2ba7f80` had
already patched the PCIe identity map into both `bcm2711.dtsi` and
`bcm2711-rpi-ds.dtsi`. The real causes were:

1. **Overlay silently skipped.** The booted minimal tree
   (`bcm2711-rpi-cm4-pci.dtsi` → `bcm2711.dtsi` + `bcm2835-rpi.dtsi`) lacks the
   labels `i2c_csi_dsi`, `i2c_csi_dsi0`, `i2c0if` and `i2c0mux`, so those symbols are
   absent from its `__symbols__`. RPi firmware **silently discards** an overlay whose
   targets don't resolve, so DSI stayed `disabled`. Fixed by basing the `-dsi` tree on
   the *full* stock `bcm2711-rpi-cm4.dts`.
2. **No DRM card at all** (this also killed HDMI). `bcm2711-rpi-ds.dtsi` re-points
   HDMI audio DMA at `dma40` (`dma@7e007b00`, `compatible = "brcm,bcm2711-dma"`), but
   this tree's `drivers/dma/bcm2835-dma.c` only matches `"brcm,bcm2835-dma"` — so
   `dma40` never gets a driver, `dma_request_chan(dev, "audio-rx")` in
   `devm_snd_dmaengine_pcm_register()` returns `-EPROBE_DEFER` forever, and because
   vc4 uses the component framework **one deferring component blocks the whole card**.
   Fixed in the `-dsi` dts by restoring the upstream `bcm2711.dtsi` mapping onto the
   legacy `dma@7e007000` (`&hdmi0 { dmas = <&dma 10>; }`, `&hdmi1 { dmas = <&dma 17>; }`).
3. **Nothing bound the panel node.** The stock overlay declares the panel as
   `"raspberrypi,7inch-dsi", "simple-panel"`; this tree's `panel-simple.c` is vanilla
   and carries neither compatible, so `tc358762` deferred forever on its downstream
   bridge. Fixed by describing the panel with the generic `panel-dpi` binding plus an
   explicit `panel-timing` in `vc4-kms-dsi-7inch-overlay.dts`.
4. **Bridge init timed out (`-110`).** `tc358762_init()` ran from `atomic_enable`,
   which the bridge chain calls *after* `vc4_dsi_bridge_enable` has set
   `DSI_DISP0_ENABLE` and started HS video. With only one LP window per frame
   (`DSI_DISP0_LP_STOP_PERFRAME`), 10 of its 11 LP register writes got through and
   `DSI_STARTDSI` — the write right after `PPI_STARTPPI` makes the bridge start
   consuming the stream — always timed out, leaving the receiver stopped. Fixed by
   moving the init to `atomic_pre_enable` (the driver already sets
   `pre_enable_prev_first`, so the host PHY/clocks are up but video has not started).
   Confirmed by the DSI IRQ count: 10 before, 11 after, with no errors.

Causes 2, 3 and 4 are all the same underlying mismatch: the RPi *device trees* and
overlays were copied into this vanilla Microchip BSP by `b512a2ba7f80`, but the RPi
*driver* patches were not. Expect more of these when enabling further RPi peripherals.

### USB — fifth instance of the same mismatch (fixed)

Switching the base blob to the full stock CM4 tree killed USB (no keyboard, no mouse).
`lsusb` was empty and no host controller bound, because **both** controllers ended up
disabled:

- `bcm270x.dtsi:99-106` changes `usb@7e980000` to `compatible = "brcm,bcm2708-usb"` and
  adds a second reg range (`0x7e006000`, remapped to `0x7e00b200` by ds.dtsi) plus a
  `"soft"` FIQ interrupt (`GIC_SPI 40`). That is the downstream FIQ-enabled `dwc_otg`
  binding; this tree only has `drivers/usb/dwc2/`, which matches `"brcm,bcm2835-usb"`
  only (`params.c:307`), and there is no `drivers/usb/host/dwc_otg`. Nothing binds.
- `bcm2711-rpi-ds.dtsi:213-220` then sets `status = "disabled"` outright, expecting the
  firmware's `otg_mode` handling or `dtoverlay=dwc2` to re-enable it.
- ds.dtsi also adds `xhci@7e9c0000` (`"generic-xhci"`) as `disabled`; the firmware only
  enables it for `otg_mode=1`.

The minimal `bcm2711-rpi-cm4-lan966x.dtb` includes neither file, so it kept the upstream
`"brcm,bcm2835-usb"` node with one reg range, one interrupt and no `status` — and dwc2
bound fine. The `-dsi` dts now restores exactly that (`&usb` override with
`/delete-property/ interrupt-names`, plus `dr_mode = "host"` and `status = "okay"`).
Verified: `dwc2 fe980000.usb` bound, SMSC 2.0 hub + USB keyboard and mouse enumerated,
with DSI and LAN966x unaffected in the same boot.

Note on the stock `config.txt`: `otg_mode=1` sits in the `[cm4]` section but is overridden
by a later `otg_mode=0` in `[all]`, and `dtoverlay=dwc2,dr_mode=host` sits in the `[cm5]`
section, so it never applies on a CM4. Neither matters now that the dtb describes the
controller correctly, but don't rely on those lines. Enabling the (faster) on-SoC xHCI
instead would mean removing the trailing `otg_mode=0` so `[cm4] otg_mode=1` takes effect —
untested here.

### Files involved

- `arch/arm/boot/dts/broadcom/bcm2711-rpi-cm4-lan966x-dsi.dts` — thin derivative:
  `#include "bcm2711-rpi-cm4.dts"`, the HDMI-audio DMA fix, the `&usb` fix, and the
  LAN966x PCIe subtree copied **verbatim** from `bcm2711-rpi-cm4-lan966x.dts`. Keep the
  two in sync.
- `arch/arm64/boot/dts/broadcom/bcm2711-rpi-cm4-lan966x-dsi.dts` — one-line wrapper.
- `arch/arm64/boot/dts/broadcom/Makefile` — the `-dsi` dtb is now registered, so it is
  a reproducible build artifact (`make ARCH=arm64 broadcom/bcm2711-rpi-cm4-lan966x-dsi.dtb`).
- `arch/arm/boot/dts/overlays/vc4-kms-dsi-7inch-overlay.dts` — `panel-dpi` + timings.
- `drivers/gpu/drm/bridge/tc358762.c` — init moved to `atomic_pre_enable`. Requires
  rebuilding/reinstalling `tc358762.ko`, not just the dtb.

**Known remaining issue (touch only, not display):** `edt_ft5x06 10-0038: Unable to
request touchscreen IRQ` → probe fails with `-22`. The panel image is unaffected.

## Build System

### Kernel Configuration Files

Two primary kernel configurations exist for different Microchip switch families:
- `lan966x-rpicm4.config` - Configuration for LAN966x switches on RPi CM4
- `lan969x-rpicm4.config` - Configuration for LAN969x switches on RPi CM4

### Building the Kernel

Standard Linux kernel build process with ARM64 cross-compilation:

```bash
# Configure kernel (choose appropriate config file)
make ARCH=arm64 lan966x-rpicm4_defconfig
# or
make ARCH=arm64 lan969x-rpicm4_defconfig

# Build kernel image
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)

# Build modules
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- modules -j$(nproc)

# Build device tree blobs
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- dtbs

# Install modules (to target root filesystem or staging directory)
make ARCH=arm64 INSTALL_MOD_PATH=/path/to/rootfs modules_install
```

### Common Make Targets

```bash
make help                    # Show available targets
make ARCH=arm64 defconfig    # Create default config
make ARCH=arm64 menuconfig   # Interactive configuration
make ARCH=arm64 clean        # Clean build artifacts
make ARCH=arm64 mrproper     # Remove all generated files including config
```

### Verbose Build

Use `V=1` for verbose output to debug build issues:
```bash
make ARCH=arm64 V=1
```

## Architecture and Key Components

### Device Tree Files

Located in `arch/arm64/boot/dts/`:
- `broadcom/bcm2711-rpi-cm4.dts` - Base Raspberry Pi CM4 device tree
- `microchip/lan969x_*.dts` - LAN969x evaluation boards and reference designs
- `microchip/sparx5_*.dts` - Sparx5 (related switch family) boards

### Microchip Switch Drivers

Primary driver location: `drivers/net/ethernet/microchip/`

**LAN966x Driver** (`drivers/net/ethernet/microchip/lan966x/`):
- `lan966x_main.c` - Core switch initialization and management
- `lan966x_main_appl.c` - Application layer functionality
- `lan966x_switchdev.c` - Linux switchdev API integration
- `lan966x_fdma.c` / `lan966x_fdma_pci.c` - Frame DMA for packet I/O
- `lan966x_phylink.c` - PHY/MAC layer integration
- `lan966x_tc*.c` - Traffic control (QoS) support
- `lan966x_vcap*.c` - VCAP (Versatile Content Aware Processor) for packet classification
- `lan966x_ptp.c` - PTP (Precision Time Protocol) for time synchronization
- TSN features: `lan966x_taprio.c`, `lan966x_cbs.c`, `lan966x_ets.c`, `lan966x_tbf.c`
- Advanced features: `lan966x_mrp.c` (MRP), `lan966x_cfm.c` (CFM), `lan966x_frer.c` (Frame Replication and Elimination)

**LAN969x Driver** (`drivers/net/ethernet/microchip/sparx5/lan969x/`):
- `lan969x.c` - Main driver
- `lan969x_fdma.c` / `lan969x_fdma_pci.c` - Frame DMA
- `lan969x_vcap*.c` - VCAP implementation
- `lan969x_redbox.c` - HSR/PRP RedBox functionality
- `lan969x_regs.c` - Register definitions

### Related Subsystems

- **PHY drivers**: `drivers/net/phy/microchip*.c`
- **Clock drivers**: `drivers/clk/microchip/`
- **Pinctrl**: `drivers/pinctrl/pinctrl-microchip-sgpio.c`
- **Reset controllers**: `drivers/reset/reset-microchip-*.c`
- **SoC drivers**: `drivers/soc/microchip/`

## Development Workflow

### Configuration Changes

When modifying kernel configuration:
1. Edit the appropriate `.config` file or use `make menuconfig`
2. Save changes to the named config: `cp .config lan966x-rpicm4.config`
3. Commit the config file changes

### Driver Development

The LAN966x/LAN969x drivers integrate with multiple Linux subsystems:
- **switchdev**: For switch port and VLAN management
- **tc (traffic control)**: For QoS and traffic shaping
- **netlink**: For advanced configuration interfaces
- **PTP subsystem**: For time synchronization
- **XDP**: For fast packet processing (`lan966x_xdp.c`)

### Testing Modules

Recent changes added CBS (Credit-Based Shaper) and ETF (Earliest TxTime First) as loadable modules. To test module changes:

```bash
# Build specific modules
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- M=drivers/net/ethernet/microchip/lan966x

# Install on target system and load
insmod lan966x_switch.ko
```

### Register Definitions

Hardware register definitions are in:
- `drivers/net/ethernet/microchip/lan966x/lan966x_regs.h`
- `drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_regs.c`

These are typically auto-generated from hardware specifications.

## Git Workflow

The `pusher` script in the repository root is used for incremental force-pushing of large commit batches to remote (in batches of 250 commits). This is specific to working with remotes that have push size limitations.

Current branch naming convention: `bsp-6.12-YYYY` (e.g., `bsp-6.12-2025`)

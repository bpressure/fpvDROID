# TODO: fpvDROID on Linux with a MediaTek MT7922

Goal: receive analog FPV, and HDZero if possible, with an MT7922 (PCIe, `14c3:0616`) in place of the RTL8812BU USB
adapter, without breaking the RTL8812BU.

As of 2026-12-28, branch `mt7922`. **The library has been moved to one that knows the card
(step 2); fpvDROID itself does not take it yet, and nothing has been run on an MT7922 here.** What
follows comes from reading code and documentation, unless it says "measured" or "checked". The states of the pull requests change:
look again before relying on them.

## Next steps

### 1. Is the computer suitable? (on the Linux PC)

- [ ] Card and kernel:
  ```sh
  uname -r
  lspci -nn | grep -i 14c3     # needed: 14c3:0616
  ```
- [ ] IOMMU on, and what shares the card's group:
  ```sh
  dev=$(lspci -Dnn | awk '/14c3:0616/{print $1; exit}')
  ls /sys/bus/pci/devices/$dev/iommu_group/devices
  ```
  Best is the card alone. Other devices there (PCI bridges aside) would have to leave their drivers too. "No such file"
  with the card found: the IOMMU is off (BIOS: VT-d or AMD-Vi).
- [ ] Note the CPU, for the [load estimate](#cpu-load).

### 2. Move to waybeam-sdr (no MediaTek hardware needed)

- [x] `third_party/wifi-sdr` is at [waybeam-sdr](https://github.com/snokvist/waybeam-sdr) `main` (the renamed wifi-sdr),
  `1e2fdf4`, up from `a79f701`. The drafts #117 and #120 are not in it.
- [x] The patches ported. Upstream has taken the chip's power-down, the link sleep at the end of a session and the
  Archer T5U Plus. `wifi-sdr-0002` applies unchanged (checked, not built: Windows only). New in 0001:
  `RxSettings::centre` works on the MediaTek cards too.
- [x] The onboard programs in `patches/firmware/` still match their sources; `sim_receiver.cpp` needed no change.
- [x] Built and tested on macOS (arm64): 301 of 301 native tests; desktop 40 tests, none failed, 5 of them skipped there.
- [x] The library's and the radio's Linux code compiles (cross-compiled for x86_64, not linked or run).
- [ ] Build and test on Linux: `scripts/build-desktop-app.sh`.
- [ ] Android, web and Windows builds (CI does them).
- [ ] Try an RTL8812BU on real hardware: no regression.

### 3. Try the card without fpvDROID (on the Linux PC)

Either [way to drive the card](#two-ways-to-drive-the-card) will do.

- [ ] 40 MS/s from both chains for 60 s without a loss.
- [ ] Does the card pass the identity gate? `dmesg` says "not the verified 40 MHz ..." if not. Don't bypass it: the
  card then needs tables of its own (`mediatek/tools/adie_scan.sh`, `gen_tables.py`).
- [ ] Receive a real VTX, also above 5850 MHz (R7 5880, R8 5917).

### 4. Take the MT7922 in fpvDROID

- [ ] `native/radio/radio.cpp:115` opens `wsdr::kPid8812bu` only: pass the adapter's PID.
- [ ] Find the card in the desktop app. `desktop/platform/bus.cpp` and `adapter_ids.h` know USB devices only. The card
  is `/dev/mt7921_sdr` (kernel module) or a PCI device bound to `vfio-pci`.
- [ ] Skip what is about USB: the switch to USB 3 (`desktop/shell/native_engine.cpp:49`), the USB check, the
  adapter's set-up and "Give back", the warnings about USB 2.
- [ ] Fallback from 40 to 20 MS/s: of little use here. The card streams 40 MS/s anyway, and 20 is made from it on the host.
- [ ] Gain: `native/radio/analog_gain.h` (0, 15 and 30 dB) and HDZero's gain were tuned on the RTL8812BU. The MT7922
  goes from 0 to about 41 dB in uneven steps. Measure again.
- [ ] Corrections made for the RTL8812BU: does the blind spot / DC filter repair have to be off here?
- [ ] Ghosts: with the MT7921AU a strong VTX showed a second time, 40 MHz off. Check the scan for it
  ([#204](https://github.com/Auburn/fpvDROID/pull/204) has a check, `fold_check.h`).
- [ ] Both antennas (Combine, Best): is there a delay between the chains?
- [ ] Say in the app that the computer's Wi-Fi and Bluetooth on this card are off meanwhile.
- [ ] Tests for the new detection, and `docs/desktop.md`.

### 5. Once upstream has merged

- [ ] Move the submodule to a `main` with #117 and #120, and drop the kernel module from the instructions.
- [ ] Consider the MT7921AU (USB) as well: the same code, and no loss of the computer's Wi-Fi.

## Findings

### Why it can work

- fpvDROID needs raw I/Q at 40 MS/s (20 is enough for analog). Only chips with a way to get at it will do.
- waybeam-sdr has the MT7922 behind the same `wsdr::Receiver` fpvDROID uses, with banks laid out like the RTL8812BU's
  (`src/receiver_mt7922.cpp`). The decoders should stay as they are.
- Both chains at 40 MS/s each, continuous: 60 s without a loss in that project's tests.
- Licences fit: the library is GPL-2.0 like fpvDROID, the kernel driver BSD-3-Clause-Clear.

### Two ways to drive the card

| | vfio-pci (preferred) | Patched kernel module (fallback) |
|---|---|---|
| Where | [#120](https://github.com/snokvist/waybeam-sdr/pull/120), a draft | `mediatek/` in waybeam-sdr `main` |
| Needs | IOMMU, rights to `/dev/vfio` | kernel headers and sources, NDS32 binutils |
| Depends on the kernel version | hardly | yes: [patch for 7.3](#kernel-module-on-linux-73) |
| Secure Boot | should be no problem | the unsigned module is probably refused |
| Switching over | by hand so far, Bluetooth too | `sdr-up.sh`, `sdr-down.sh` |

Both take the card's Wi-Fi and Bluetooth away while in use, and both sit behind `wsdr::Receiver`, so most of the
porting is the same.

About vfio-pci:

- The normal Wi-Fi driver should have run on the card first: it leaves the radio's base state there.
- A second process, `mt-card-guard`, puts the card in order if the program dies. If that is killed too, the computer
  may need to be cut from its power.
- Receiving is reported to work on one MT7922. The published 10 minute run was on an MT7921.
- What is left to do there: [#119](https://github.com/snokvist/waybeam-sdr/issues/119).

### Pull requests to watch

| Pull request | What | State on 2026-12-28 |
|---|---|---|
| [waybeam-sdr #117](https://github.com/snokvist/waybeam-sdr/pull/117) | MT7921AU over USB, no kernel module | open, waits for devourer #659 |
| [waybeam-sdr #118](https://github.com/snokvist/waybeam-sdr/pull/118) | transmit on any frequency (not needed here) | contained in #120 |
| [waybeam-sdr #120](https://github.com/snokvist/waybeam-sdr/pull/120) | MT7922 and MT7921 through vfio-pci | draft, contains #117 and #118 |
| [devourer #659](https://github.com/OpenIPC/devourer/pull/659) | MT7921AU start-up | open |
| [devourer #660](https://github.com/OpenIPC/devourer/pull/660) | PCIe backend | merged on 2026-12-27, says #119 |
| [fpvDROID #204](https://github.com/Auburn/fpvDROID/pull/204) | MT7921AU in fpvDROID through BirriaSDR | closed in favour of #117; its `native/radio/adapter.h` may serve as a model |

#120 also needs a devourer change that has not been proposed upstream yet.

### Kernel module on Linux 7.3

Checked against kernel.org's v7.3 sources: `mediatek/driver/mt76-sdr.patch` (made for 7.2) fails at one place, in
`mt7921/mcu.c`, where 7.3 added a `dev_kfree_skb()` beside it. With the change below all of it applies. **It has not
been compiled or loaded.**

```sh
git clone https://github.com/snokvist/waybeam-sdr
git clone --depth 1 -b v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git linux-7.3
cd waybeam-sdr/mediatek

perl -0pe 's/ \tif \(skb_linearize\(skb\)\)\n \t\treturn;\n \n/ \tif (skb_linearize(skb)) {\n \t\tdev_kfree_skb(skb);\n \t\treturn;\n/' \
  driver/mt76-sdr.patch > driver/mt76-sdr-7.3.patch

MT76_PATCH=$PWD/driver/mt76-sdr-7.3.patch \
  tools/build.sh ../../linux-7.3/drivers/net/wireless/mediatek/mt76

sudo tools/sdr-up.sh      # Wi-Fi and Bluetooth go away
tools/sdr_check.py        # needs numpy
sudo tools/sdr-down.sh    # and come back
```

For a 7.3.x or a distribution's kernel use that kernel's own sources. `tools/nds32-binutils.sh` gets the NDS32
binutils. Have a wired network, or download everything first.

### Risks and limits

- **Calibration:** the tables come from a single MT7922. Another die ID or crystal trim is refused.
- **Upper channels:** 5816 to 5924 MHz use the registers of 5825 MHz. No real signal has been shown on an MT7922
  above 5850 MHz. (An MT7921AU decoded analog video at 5862 MHz.)
- **Sensitivity:** at 5 GHz the better chain was close to an RTL8812BU (28 against 30.6 dB beacon SNR), at one
  desk. A laptop's built-in antennas may be poor for FPV.
- **The Mac** can build and simulate, but not test the card.

### CPU load

Measured on 2026-12-28: `kp_replay` on an Apple M4, synthetic PAL from `kp_gen`, 40 MS/s, one antenna, with `--comb --smooth
--hold-torn --auto-levels --noise-filter --follow --demod-float` (32-bit floats, as on a PC). In % of one core:

| Signal | Demodulator | Decoder | Together |
|---|---|---|---|
| 30 dB | 3 | 7 | 10 |
| 12 dB | 3 | 7 | 11 |
| 5 dB | 11 | 7 | 18 |

Estimated, not measured: half a core to a whole one for the entire app on a current PC, with two antennas, receiving
and drawing. waybeam-sdr reports 231 % of a core on a Celeron J4125 for receiving both chains at 40 MS/s, a SoapySDR
client included, so a computer that small will be tight. Recording and HDZero come on top.

### Other hardware

- **RTL8812BU:** the easy way, supported today, with a Linux package (not yet tried with an adapter on Linux, says the README).
- **MT7921AU (USB):** no kernel module, and the computer's Wi-Fi stays. Needs about 320 MB/s, so a good USB 3 port of its own.
- **RTL-SDR:** no. It ends at about 1.77 GHz and 2.4 MS/s.
- **HackRF One, bladeRF 2.0, USRP B200:** possible on paper, but each needs a receiver of its own written.
- **RTL8812AU:** no, it has no way to get at raw I/Q.

## Done

- [x] Looked at whether the port is possible: yes, through waybeam-sdr.
- [x] Checked the kernel patch against 7.3 and adapted it (applies; not compiled).
- [x] Measured the analog decoder's load.
- [x] Read #117 and #120 (descriptions, comments and part of the code; not a full review).
- [x] `origin` is the fork `bpressure/fpvDROID`, `upstream` is `Auburn/fpvDROID`, branch `mt7922` made.

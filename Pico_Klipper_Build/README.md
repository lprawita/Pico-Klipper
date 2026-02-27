# Klipper firmware for Raspberry Pi Pico (USB)

Builds **Klipper** for **Raspberry Pi Pico** with **USB serial** — for use as a secondary MCU (e.g. filament runout sensor on Ender 3 V3 Plus).

## Get the firmware (klipper.uf2)

### Option A: GitHub Actions (recommended)

1. **Push this repo to GitHub** (if it’s not already there).
2. Open the repo on GitHub → **Actions**.
3. Run **“Build Klipper for Raspberry Pi Pico (USB)”** (use **Run workflow** if it’s under `workflow_dispatch`).
4. When the run finishes, open the run and **download the artifact** `klipper-pico-uf2` (contains `klipper.uf2`).

### Option B: Build on a Linux host (e.g. Raspberry Pi or WSL)

If you have a machine with Klipper already (or WSL with build tools):

```bash
# Clone Klipper (if you don’t have it)
git clone https://github.com/Klipper3d/klipper.git
cd klipper

# Use our config (copy firmware.config to this repo’s Pico_Klipper_Build folder first, or copy from there)
cp /path/to/Pico_Klipper_Build/firmware.config .config
make olddefconfig
make clean && make
# Result: out/klipper.uf2
```

## Flash the Pico

1. **Unplug** the Pico from USB.
2. **Hold BOOTSEL** on the Pico.
3. While holding BOOTSEL, **plug** the Pico into your PC via USB, then **release** BOOTSEL.
4. The Pico appears as a drive named **RPI-RP2**.
5. **Copy** `klipper.uf2` onto the **RPI-RP2** drive.
6. The Pico will reboot; the drive will disappear. It will now show up as a **USB serial device** (Klipper MCU).

## Next steps

- Wire your filament sensor to the Pico (see **Ender3_V3_Plus_Pico_Filament_Sensor.md** in the repo root).
- Connect the Pico to the printer (e.g. via USB hub with the Nebula Cam).
- Add the `[mcu pico]` and `[filament_switch_sensor]` sections to `printer.cfg` as in that guide.

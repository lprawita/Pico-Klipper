# Ender 3 V3 Plus: Raspberry Pi Pico USB Filament Sensor + Nebula Cam

Use a **Raspberry Pi Pico** as a filament runout sensor connected via **USB** next to your **Nebula Cam** on the Ender 3 V3 Plus.

---

## 1. How it works

- The **Ender 3 V3 Plus** runs **Klipper** (Creality firmware).
- You add the Pico as a **secondary MCU** in Klipper: the Pico runs Klipper firmware and exposes one GPIO for the filament sensor.
- The sensor is wired to the Pico; the Pico is connected by **USB** to the same host as the printer (Nebula Pad / mainboard USB).
- Use a **USB hub** so both the **Nebula Cam** and the **Pico** can plug into the printer’s single USB port.

---

## 2. What you need

- **Raspberry Pi Pico** (original, not Pico W, unless you want WiFi for something else).
- **USB hub** (powered is recommended): one port for Nebula Cam, one for Pico.
- **Filament sensor**: mechanical switch (endstop-style) or optical sensor.
  - **Mechanical**: 2 wires (signal + GND), switch opens when filament is present.
  - **Optical**: 3 wires (VCC 3.3V, GND, signal). Use **3.3 V only** on the Pico.
- **Jumper wires** to connect the sensor to the Pico.

---

## 3. Wiring (Pico side)

Use **3.3 V only** on the Pico (do not use 5 V on GPIO).

| Sensor type   | Pico pin | Sensor wire |
|---------------|----------|-------------|
| **3.3 V**     | **3V3**  | VCC / +     |
| **GND**       | **GND**  | GND / −     |
| **Signal**    | **GP2**  | Signal / OUT|

- **Mechanical switch**: one side to **GP2**, other side to **GND**. In config we use internal pull-up (`^`) so the pin is high when filament is present and goes low when runout (switch closed to GND).
- **Optical (3.3 V)**: VCC → 3V3, GND → GND, signal → GP2. Adjust `!` in config if your sensor logic is inverted.

We use **GP2** in the example config below; you can change it to another free GPIO (e.g. GP0, GP1, GP3–GP28) if needed.

---

## 4. Flash Klipper on the Pico

### 4.1 Build Klipper for RP2040

On the **same host that runs Klipper** for your printer (e.g. Raspberry Pi, Nebula Pad, or your PC if you build there):

```bash
cd ~/klipper
make menuconfig
```

Set:

- **Micro-controller Architecture**: `RP2040`
- **Processor model**: `Raspberry Pi Pico` (or your exact board)
- **Communication interface**: `USB`

Save and exit, then build:

```bash
make clean
make
```

You should get `out/klipper.uf2`.

### 4.2 Put Pico in bootloader mode and flash

1. Unplug the Pico from USB.
2. Hold the **BOOTSEL** button on the Pico.
3. While holding BOOTSEL, plug the Pico into USB. Release BOOTSEL.
4. The Pico should appear as a USB drive (e.g. `RPI-RP2`).
5. Copy `klipper.uf2` to that drive. The Pico will reboot and disappear from the file explorer; it will now show up as a **serial device** (Klipper MCU).

---

## 5. USB connection (Pico + Nebula Cam)

1. Plug the **USB hub** into the printer’s **USB port** (on the Nebula Pad or mainboard, depending on your V3 Plus setup).
2. Plug **Nebula Cam** into one port of the hub.
3. Plug **Pico** into another port of the hub (use a short USB cable).
4. Power on; wait for the pad to fully boot.

---

## 6. Find the Pico’s serial port (on the Klipper host)

SSH (or serial/console) into the device that runs Klipper and list USB serial devices:

```bash
ls /dev/serial/by-id/*
```

Find the entry that looks like **Klipper** or **RP2040** or **Pico**, for example:

```text
/dev/serial/by-id/usb-Klipper_rp2040_12345-if00
```

Copy that full path; you will use it in `printer.cfg`.

---

## 7. Klipper config (printer.cfg)

Add a **secondary MCU** for the Pico and a **filament runout sensor** on it.

**Replace** `YOUR_PICO_SERIAL_ID` with the path you got from `ls /dev/serial/by-id/*` (e.g. `usb-Klipper_rp2040_12345-if00`).

```ini
# ---- Secondary MCU: Raspberry Pi Pico (filament sensor) ----
[mcu pico]
serial: /dev/serial/by-id/YOUR_PICO_SERIAL_ID
# If the host is bandwidth-limited, you can try:
# baud: 250000

# ---- Filament runout sensor on Pico ----
[filament_switch_sensor filament_sensor]
switch_pin: pico:gpio2
# Pull-up: switch closed (runout) = pin low. If your sensor is inverted, use: !pico:gpio2
pause_on_runout: False
runout_gcode:
  M600
# Optional: only if your setup supports it and you want insert detection
# insert_gcode:
#   M400
```

Notes:

- **`pico:gpio2`** = GPIO 2 on the Pico (physical pin 4). For another pin, use `pico:gpio0`, `pico:gpio1`, etc. (GP0–GP28).
- **`pause_on_runout: False`** with **`runout_gcode: M600`** is the recommended pattern on Creality Klipper so the hotend stays hot and M600 handles the pause and filament change. If you use `pause_on_runout: True` instead, you may get hotend cooldown issues.
- If your switch is **normally closed** (contact when filament present), you may need **`^pico:gpio2`** (pull-up) or **`!pico:gpio2`** (invert) so runout is detected correctly.

Then **restart Klipper** (e.g. from the pad UI or `sudo systemctl restart klipper`).

---

## 8. Optional: M600 support (Creality)

If **M600** (filament change) is not yet configured on your printer:

- On Creality Helper Script setups, install **M600 support** from the install menu (and redo after factory resets if needed).
- That sets up M600 so that when the sensor triggers runout, the printer pauses, unloads, and waits for you to load new filament and resume.

---

## 9. Quick checklist

- [ ] Pico flashed with Klipper (RP2040, USB).
- [ ] Filament sensor wired to Pico (3.3 V / GND / GP2).
- [ ] USB hub connected to printer; Nebula Cam and Pico both on the hub.
- [ ] Pico serial path from `ls /dev/serial/by-id/*` put in `[mcu pico]`.
- [ ] `[filament_switch_sensor]` with `switch_pin: pico:gpio2` (or your pin) and `runout_gcode: M600`.
- [ ] Klipper restarted; no errors in `~/printer_data/logs/klippy.log`.

---

## 10. Troubleshooting

- **Pico not in `by-id`**: Unplug and replug the Pico; wait a few seconds and run `ls /dev/serial/by-id/*` again. Try another hub port or cable.
- **“Unable to open serial port”**: Confirm the serial path is correct and that no other program (e.g. serial monitor) is using the Pico.
- **Sensor always “runout” or never “runout”**: Swap or invert the pin in config: use `!pico:gpio2` or `^pico:gpio2` and test by inserting/removing filament.
- **Nebula Cam or Pico not recognized**: Use a **powered** USB hub; some pads don’t supply enough current for two devices.

Once this is done, the Pico acts as a USB filament sensor next to your Nebula Cam, and runout triggers M600 (or your chosen runout gcode) in Klipper.

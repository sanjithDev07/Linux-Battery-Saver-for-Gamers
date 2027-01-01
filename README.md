# Linux-Battery-Saver-for-Gamers
Reduce battery drain and idle heat in Ubuntu on dual-boot gaming laptops used for coding.


# Fix Overheating and Battery Drain on Ubuntu Gaming Laptops

Cool down an idle gaming laptop and make its battery last longer.

**Tested on:** Lenovo LOQ 15IAX9 (Intel HX Processor, NVIDIA RTX series GPU)

| Unplugged | Before | After |
| :--- | :--- | :--- |
| Power draw | 31.13 W | **13.75 W** |
| Idle CPU temperature | Uncomfortable while handling | **42–52 °C** |
| NVIDIA GPU | Awake | **Suspended** |

## Why it happens

Heat and battery drain both come from power use. At idle, the usual causes are:

- **The NVIDIA GPU stays awake.** It draws power even when it has little or nothing to do.
- **The CPU boosts too eagerly.** Small background tasks can push it to high clock speeds, which costs extra voltage and heat.
- **The air vents are blocked.** On your lap or a bed, the bottom intake can't pull in enough air.

## The fix

### 1. Switch to Intel graphics

This stops Ubuntu from loading the NVIDIA driver, so the Intel GPU handles the display.

```bash
sudo prime-select intel
```

### 2. Let the NVIDIA card sleep

Removing the driver doesn't always power down the card. This rule lets Linux suspend it whenever it is idle (`0x10de` is NVIDIA's vendor ID).

```bash
echo 'ACTION=="add", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{power/control}="auto"' | sudo tee /etc/udev/rules.d/80-nvidia-pm.rules
```

### 3. Manage CPU speed with auto-cpufreq

It saves power on battery and allows more performance when plugged in.
(auto-cpufreq is github repo,user must clone it before making any further work).

```bash
sudo snap install auto-cpufreq
sudo systemctl mask --now power-profiles-daemon.service
```

The second command turns off Ubuntu's own power profile service, which conflicts with auto-cpufreq. For the same reason, don't run TLP alongside it.

### 4. Reboot

```bash
sudo reboot
```

### 5. Adjust the hardware settings 
  (Tiny optimization!)

- Press **Fn + Q** until the power LED turns **blue** (Quiet mode on Lenovo LOQ  *other brands uses different commands so check your manual).
- On battery, set the refresh rate to **60 Hz** in **Settings → Displays**.
- Use the laptop on a hard, flat surface.

## Check that it worked

Unplug the charger, wait a few minutes, then run these:

| Check | Command | Expected result |
| :--- | :--- | :--- |
| Graphics mode | `prime-select query` | `intel` |
| NVIDIA driver | `lsmod \| grep nvidia` | No driver modules |
| GPU state | `cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status` | `suspended` |
| CPU manager | `snap services auto-cpufreq` | `active` |
| CPU behaviour | `auto-cpufreq --stats` | Live readings (`Ctrl + C` to exit) |

Check the battery drain:

```bash
upower -i $(upower -e | grep BAT) | grep -E "state|percentage|energy-rate"
```

Look for `state: discharging` and an `energy-rate` of about **10–15 W**.

**Notes**

- If the GPU path isn't found, run `lspci | grep -i nvidia` to get your card's address.
- On Lenovo laptops, `nvidia_wmi_ec_backlight` may still be listed by `lsmod`. It is a backlight helper, not the graphics driver.

## Using the NVIDIA GPU again

For CUDA, local AI, rendering or Linux gaming:

```bash
sudo prime-select on-demand && sudo reboot
```

To go back to battery-saving mode:

```bash
sudo prime-select intel && sudo reboot
```

## Undo everything

```bash
sudo prime-select on-demand
sudo rm /etc/udev/rules.d/80-nvidia-pm.rules
sudo snap remove auto-cpufreq
sudo systemctl unmask power-profiles-daemon.service
sudo reboot
```

## FAQ

**Is 45% RAM usage normal with Chrome and IntelliJ IDEA open?**
Yes. IntelliJ reserves memory for its Java runtime and indexing, and Chrome runs tabs in separate processes. RAM use by itself is not what makes the laptop hot.

**Will this affect Windows on a dual boot?**
No. `prime-select` only changes Ubuntu's settings. Your BIOS and Windows drivers stay as they are.

**Why does `nvidia-smi` fail in Intel mode?**
It needs the NVIDIA driver, which is intentionally not loaded. The error is expected.

**Why does `upower` show around 70 W?**
If the charger is connected, that number is the charging rate. Unplug it to measure battery drain.

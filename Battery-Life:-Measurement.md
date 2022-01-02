Before tuning and improving a battery life, it's important to measure the battery life to know if a change is good or bad for the battery life.

This page is to introduce some tools to measure a battery life.

## PowerTop

* The project URL: https://github.com/fenrus75/powertop
* The difficultly of the installation: **middle**

For the installation and usage, you can see [this page](./Battery-Life:-Idle-Power-Usage). You need to run the `powertop` command by root or `sudo`. 

```
$ sudo powertop
```

Then enter the interactive mode. Tab or Shift+Tab is to change the tab menu.

```
PowerTOP 2.14     Overview   Idle stats   Frequency stats   Device stats   Tunables   WakeUp

The battery reports a discharge rate of 8.60 W
The energy consumed was 0.00 J
The estimated remaining time is 4 hours, 29 minutes

Summary: 1402.7 wakeups/second,  0.0 GPU ops/seconds, 0.0 VFS ops/sec and 10.5% CPU use

                Usage       Events/s    Category       Description
              3.9 ms/s     496.0        Timer          tick_sched_timer
              4.0%                      Device         Display backlight
             10.3 ms/s     100.0        Process        [PID 15407] /usr/lib64/firefox/firefox -co
             25.1 ms/s      93.1        Process        [PID 13686] /usr/lib64/firefox/firefox
...
```

I think the important numbers are "discharge rate" in teh OverView tab.

* OverView tab: "a discharge rate of 8.60 W"

## UPower

UPower is a tool that you can measure the discharge rate. It's easy to report it to someone as it is not interractive command like `powertop`.

* The project URL: http://upower.freedesktop.org/
* The difficultly of the installation: **easy**

If you don't have the `upower` command, just install like this on Fedora 35.

```
$ sudo dnf install upower

$ rpm -q upower
upower-0.99.13-1.fc35.x86_64
```

If you want to read the information, you can run like this.

```
$ rpm -qi upower
```

Here is a command to list up devices using a battery?

```
$ upower -e
/org/freedesktop/UPower/devices/line_power_ACAD
/org/freedesktop/UPower/devices/battery_BAT1
/org/freedesktop/UPower/devices/DisplayDevice
```

Check a battery's info.

```
$ upower -i /org/freedesktop/UPower/devices/battery_BAT1
  native-path:          BAT1
  vendor:               NVT
  model:                Framewo
  serial:               00B5
  power supply:         yes
  updated:              Sun 02 Jan 2022 06:54:33 PM CET (55 seconds ago)
  has history:          yes
  has statistics:       yes
  battery
    present:             yes
    rechargeable:        yes
    state:               discharging
    warning-level:       none
    energy:              35.7126 Wh
    energy-empty:        0 Wh
    energy-full:         54.9934 Wh
    energy-full-design:  55.0088 Wh
    energy-rate:         6.776 W
    voltage:             15.81 V
    time to empty:       5.3 hours
    percentage:          64%
    capacity:            99.972%
    technology:          lithium-ion
    icon-name:          'battery-full-symbolic'
  History (charge):
    1641146073	64.000	discharging
  History (rate):
    1641146073	6.776	discharging
```

And here is a command to print the energy rate easily. The "energy-rate" may be same with discharge rate on `powertop`.

```
$ upower -i "$(upower -e | grep BAT)" | grep energy-rate
    energy-rate:         6.699 W
```

Before tuning and improving a battery life, it's important to measure the battery life to know if a change is good or bad for the battery life.

This page is to introduce some tools to measure a battery life.

## PowerTop

The project URL: https://github.com/fenrus75/powertop

For the installation and usage, you can see [this page](./Battery-Life:-Idle-Power-Usage). You need to the `powertop` command by root or `sudo`. 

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

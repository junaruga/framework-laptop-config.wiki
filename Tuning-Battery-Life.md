This note is checked on Fedora Linux 35.

I referred the Framework community's [this thread](https://community.frame.work/t/linux-battery-life-tuning/6665).

## Tuning idle power usage by [PowerTOP](http://01.org/powertop/) and [TLP](http://linrunner.de/en/tlp/tlp.html)

Install PowerTop.

```
$ sudo dnf install powertop

$ rpm -q powertop
powertop-2.14-2.fc35.x86_64
```

You see the powertop has a systemd service.

```
$ rpm -ql powertop | grep systemd
/usr/lib/systemd/system/powertop.service

$ systemctl list-unit-files | grep powertop
powertop.service                                                                    disabled        disabled
```

Install TLP. You can see [TLP's installation document on Fedora](https://linrunner.de/tlp/installation/fedora.html).

```
$ sudo dnf install tlp tlp-rdw

$ rpm -q tlp tlp-rdw
tlp-1.4.0-2.fc35.noarch
tlp-rdw-1.4.0-2.fc35.noarch
```

You see the powertop also has a systemd service.

```
$ rpm -ql tlp | grep systemd
/usr/lib/systemd/system-preset/50-tlp.preset
/usr/lib/systemd/system-sleep
/usr/lib/systemd/system-sleep/tlp
/usr/lib/systemd/system/tlp.service

$ systemctl list-unit-files | grep tlp
tlp.service                                                                         enabled         enabled
```

## References

* https://community.frame.work/t/linux-battery-life-tuning/6665

The enabled PSR causes a mouse lag.

```
$ sudo cat /sys/kernel/debug/dri/0/i915_edp_psr_status
Sink support: yes [0x03]
PSR mode: PSR2 enabled
Source PSR ctl: enabled [0xc2044a16]
Source PSR status: IDLE [0x04000000]
Busy frontbuffer bits: 0x00000000
Frame:  PSR2 SU blocks:
0 0
1 0
2 0
3 0
4 0
5 0
6 0
7 0
PSR2 selective fetch: disabled
```

Add the line `options i915 enable_psr=0`.

```
$ cd /etc/modprobe.d

$ sudo vi i915.conf
```

```
$ lsmod | grep ^i915
i915                 3031040  32
```

Update the current kernel's boot initramfs image. On Fedora, use `dracut` command. See [this document](https://www.eugenemdavis.com/updating-initramfs-image-debian-or-fedora.html) for detail.

```
$ uname -r
5.15.10-200.fc35.x86_64

$ sudo dracut -f /boot/initramfs-5.15.10-200.fc35.x86_64.img
```

Restart OS.

```
$ sudo shutdown -r now
```

You can see the PSR setting is disabled now.

```
$ sudo cat /sys/kernel/debug/dri/0/i915_edp_psr_status
Sink support: yes [0x03]
PSR mode: disabled
PSR sink not reliable: no
```

## References

* https://community.frame.work/t/linux-battery-life-tuning/6665
* https://community.frame.work/t/periodic-1sec-mouse-pointer-freeze-events/13155

On Framework Laptop, Fedora 35.

First chedck supported sleep statuses. I could see S0, S3, S4, S5 are supported.

```
$ dmesg | grep S0
[    0.402157] ACPI: PM: (supports S0 S3 S4 S5)
```

However according to [this thread](https://community.frame.work/t/unable-to-wake-from-sleep/5016/52) on Framework community, S3 might not be supported by BIOS and Tiger Lake.

Next here is my current setting about sleep.

```
$ cat /sys/power/mem_sleep
[s2idle] deep
```

As the current kernel version 5.15.10, check the kernel document.

```
$ uname -r
5.15.10-200.fc35.x86_64
```

[This Kernel version 5.15 System Sleep Status - sysfs interfaces page](https://www.kernel.org/doc/html/v5.15/admin-guide/pm/sleep-states.html#basic-sysfs-interfaces-for-system-suspend-and-hibernation) explains what `/sys/power/mem_sleep` is.

> mem_sleep
>
> This file contains a list of strings representing supported system suspend variants and allows user space to select the variant to be associated with the “mem” string in the state file described above.
>
> The strings that may be present in this file are “s2idle”, “shallow” and “deep”. The “s2idle” string always represents suspend-to-idle and, by convention, “shallow” and “deep” represent standby and suspend-to-RAM, respectively.

OK. The followings are actual meaning of values in `/sys/power/mem_sleep`. 

* s2idle: suspend-to-idle
* shallow: standby
* deep: suspend-to-RAM

By the way, here are the contents of other 2 files written in the document.

```
$ cat /sys/power/state
freeze mem

$ cat /sys/power/disk
[disabled]
```

Checking the "ACPI" in the above `dmesg` again, 
There is `acpi` command.

```
$ rpm -qf /bin/acpi
acpi-1.7-17.fc35.x86_64
```

Here is the upstream project URL.

```
$ rpm -qi acpi | grep ^URL
URL         : http://sourceforge.net/projects/acpiclient/
```

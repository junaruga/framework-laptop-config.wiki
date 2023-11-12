Customizing the keyboard layout by changing key bindings is very fun. You can pursue your best comfortable and effective keyboard layout through the activity.

In my experience, you can experience it by using [QMK](https://docs.qmk.fm/) and QMK-supported keyboards such as [ZSA's keyboards](https://www.zsa.io/voyager/), or the DIY keyboard. While Framework Laptop 16 supporting QMK is planned to ship, there is no public announcement to support QMK for Framework Laptop 13.

On this page, I want to tell you customizing the keyboard layout at the software level on Framework Laptop 13 is still very fun, and makes you happy.

The content is with [Sway window manager](https://github.com/swaywm/sway) as a basic customizing and [Mouseless](https://github.com/jbensmann/mouseless) as an advanced customizing, because I am using these applications. However, you can apply the idea to other applications.

## Sway

As you may know, [Sway](https://github.com/swaywm/sway) is a Wayland-based tiling window manager. Here I will explain how to customize the keyboard layout by the input configuration, and sway's mode (keyboard layer) in your sway config file.

* sway config (common): [~/.config/sway/config](https://github.com/junaruga/framework-laptop-config/blob/6376b1c3e58b5478b68c371d21c2b882302e3332/home/.config/sway/config)
* sway config (Framework Laptop 13 specific): [~/.config/sway/confid.d/00-framwork](https://github.com/junaruga/framework-laptop-config/blob/6376b1c3e58b5478b68c371d21c2b882302e3332/home/.config/sway/config.d/00-framework)

### Customizing keyboard layout

Here is [the part of keyboard customizing](https://github.com/junaruga/framework-laptop-config/blob/1d81f38b80bd1f019478494098ee01b6be8f56bf/home/.config/sway/config#L77-L83) in Sway config file. I customize the keyboard layout only by `xkb_options "custom:basic"` because of the easiness and visibility. The xkb custom config file is [here](https://github.com/junaruga/framework-laptop-config/blob/1d81f38b80bd1f019478494098ee01b6be8f56bf/home/.config/xkb/symbols/custom#L1-L18).

You may find how to write by checking `man 5 sway-input`, [sway wiki keyboard layout](https://github.com/swaywm/sway/wiki#keyboard-layout), or the `/usr/share/X11/xkb/symbols/*` files. My best setting to make me happy and comfortable is the following setting because the windows (super) key I often use on Sway is more accessible.

```
# Left Alt as Left Super key.
key <LALT> { type[Group1] = "ONE_LEVEL", [ Super_L ] };
```

You may just set up the `altwin:swap_lalt_lwin` to swap the left windows (super) key with the left Alt key.

```
xkb_options "altwin:swap_lalt_lwin,custom:basic"
```

### Customizing key bindings with modes (layers)

Sway has a keyboard layout called "mode". My config file has "default", "resize", "symbol", and "media" modes. I am not setting the mode for function keys such as F1, F2, etc, because I am not using the keys in my use case.

* default: The default keyboard layer.
* resize: The layer to resize window size.
* symbol: The layer to type symbol and number keys.
* media: The layer to type media keys.

## Mouseless

[Mouseless](https://github.com/jbensmann/mouseless) emulates the mouse or touchpad experience by the keyboard. It also has a feature to customize the keyboard layout with keyboard layers and key bindings.

In my experience, the mouse emulation is smooth like QMK's mouse emulation.

### How to install

You can build and run by user privileges.

You may install Go programming language. In Fedora, you can check [this document](https://developer.fedoraproject.org/tech/languages/go/go-installation.html) to install and set up Go language.

You need to run Mouseless as a daemon (service) process. I am installing and running Mouseless by user privileges because it's safer as Mouseless overrides the key bindings.

You can check the [README](https://github.com/junaruga/mouseless/blob/wip/systemd-user-doc/README.md) on my forked repository, until [my pull-request](https://github.com/jbensmann/mouseless/pull/41) will be merged to the original repository.

### How to customize

You can check the help.

```
$ mouseless --help
```

As the default config file path is [`~/.config/mouseless/config.yaml`](https://github.com/jbensmann/mouseless/blob/49c5db9d13f5c4c44a108504dd6213ea8815291e/main.go#L21), if you create the file on the file path, you can run `mouseless` without `--config` option.

When you are not confident about your config file, you can customize the config file by your editor.

```
$ vi ~/.config/mouseless/config.yaml
```

Then you can open another terminal, and run the following command to verify the config file.

```
$ mouseless --debug
```

After verifying the config file, you can run Mouseless as a Systemd user service. Check the Mouseless README above.

You can see the `example.yaml` and my `config.yaml` [here](https://github.com/junaruga/framework-laptop-config/tree/main/home/.config/mouseless).

When thinking about how to minimize moving fingers for the best comfortability and effectiveness, I am trying to use only the following 33 or 34 keys on the keyboard with my `config.yaml`. There are 34 keys keyboards such as [Ferris Sweep](https://github.com/qmk/qmk_firmware/tree/master/keyboards/ferris/sweep).

```
q w e r t     y u i o p
a s d f g     h j k l ;
z x c v b     n m , . /
    lalt space ralt
```


#### Let's start by running the example.

First, you can learn how to customize by running the `example.yaml` without using Systemd. Don't worry. It's a small file which don't affect your current keyboard layout.

```
$ mouseless --config ~/.config/mouseless/example.yaml --debug
```

Below is the `example.yaml` file.

example.yaml
```
# The keyboard devices it reads from, if no devices are specified, it reads
# from all.
devices:

layers:
- name: base
  bindings:
    # The best way for hodling keys is
    # `a_key: tap-hold-next-release a_key ; something ; 0`.
    # https://github.com/jbensmann/mouseless/issues/40
    space: tap-hold-next-release space ; toggle-layer control ; 0
    z: tap-hold-next-release z ; leftctrl ; 0
    slash: tap-hold-next-release slash ; rightctrl ; 0

- name: control
  passThrough: true
  bindings:
    h: backspace
    j: enter
```

The file is small, but it includes the key points to set up the file, and my favorite settings.

The first layer "base" means the based keyboard layer.

The space key is one of the most accessible keys. The setting is to use the space key as a modifier. By only holding the space key, you can access the "control" layer. So, You can type backspace by holding the space key and tapping the "h" key. You can type enter by holding the space key and tapping the "j" key.

You can also type ctrl when holding z or slash keys.

As a tip of the setting, the setting syntax `a_key: tap-hold-next-release a_key ; something ; 0` is the most effective and safe to avoid typing unintentional keys in the case of holding a key.

The `tap-hold-next-release space ; toggle-layer control ; 0` will type backspace when typing `space down, h down, h up, space up`, but will type `space + h` when typing `space down, h down, space up, h up`. And when holding space with `space down, space up` for a long time, still just type space.
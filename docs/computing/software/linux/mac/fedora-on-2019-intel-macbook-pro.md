# Fedora on T2 Intel MacBook Pro
I'm running Fedora 45 on my 2019 Intel T2 MacBook Pro (16-inch, `MacBookPro16,1`/`16,4`) with
[KAIT2EN patchset](https://kait2en.org). So far so good, deqrocks & 4f1sh3r and co. seem solid and I like
how they upstream things that are upstreammable

[t2linux](https://wiki.t2linux.org) is a bit behind on some patches but mostly fine too, especially for Arch users

## Config changes
### Disable AMD dedicated GPU
I always do this first because I don't use the dGPU. Save 5-10W of power and heat, never tested dGPU suspend

[T2 Hybrid GPU Control](https://kait2en.org/documentation.html#hybrid-graphics-on-macbookpro151-161-and-164) can
fully disable dGPU or set hybrid GPU mode. After disabling AMD dGPU, it doesn't show up in `btop`

### Keyboard modifier remap
KAIT2EN swaps `hid_apple` for `t2hid` with mostly the same config parameters

<https://kait2en.org/documentation.html#configuring-modifier-key-positions> details how to remap modifiers,
I swap `Opt` for `Cmd`, `Fn` with left `Ctrl`, and Touch Bar default to F-keys instead of media keys

``` bash
# grubby --update-kernel=ALL --args="t2hid.swap_opt_cmd=1 t2hid.swap_fn_leftctrl=1"
```

### Touch Bar
KAIT2EN implementation is clunky, don't like the 2/3-finger swipes although I'd love to have `Home`/`End` keys there.
To remove:
``` bash
# /usr/local/src/KaiT2en-Fedora/apps/t2-touchbar/uninstall.sh
$ rm -rf ~/.config/kait2en-touchbar/; rm -rf ~/.local/state/kait2en-touchbar/
```

### Trackpad force click
Useless to me, disable in T2 Force Click app

### Touch ID
Use the same username on both macOS & Linux and `kait2en-t2-touchid` handles it automatically reasonably well.
Advanced configuration is documented inside `/etc/kait2en/t2-touchid.conf` and
[here](https://kait2en.org/documentation.html#touch-id)

### Hardware-accelerated video decoding
<https://kait2en.org/documentation.html#hardware-video-decoding> details it, or use the [excellent ArchWiki
entry](https://wiki.archlinux.org/title/Hardware_video_acceleration)

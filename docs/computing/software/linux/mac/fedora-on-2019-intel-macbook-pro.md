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
I swap `Ctrl` for `Cmd` and `Fn` with left `Ctrl`

``` bash
# grubby --update-kernel=ALL --args="t2hid.swap_ctrl_cmd=1 t2hid.swap_fn_leftctrl=1"
```

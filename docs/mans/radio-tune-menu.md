# radio-tune-menu

## NAME
`radio-tune-menu` - Configure USBRadio interface device from menu

## SYNOPSIS
Usage:

```
/usr/sbin/radio-tune-menu [-n node#]
```

Optional arguments:

`-n node#`: tune interface associated with node#

## DESCRIPTION
radio-tune-menu - Configure a USBRadio interface device using an interactive menu

`radio-tune-menu` is the tune menu for interfaces that use the `chan_usbradio` channel driver (`usbradio.conf`). For interfaces that use `chan_simpleusb`, use [`simpleusb-tune-menu`](simpleusb-tune-menu.md) instead.

With no options, executing `sudo radio-tune-menu` will open a menu driven utility for configuring the default USBRadio interface. With `-n node#`, the interface of that node is made the active device first. Asterisk must be running with `chan_usbradio` loaded.

You will be able to set receive (RX) levels, including auto-detecting the noise, CTCSS and voice levels, set the squelch level and the transmit (TX) voice, aux voice and CTCSS levels, and view the COS, CTCSS and PTT signaling in real-time. <mark>Echo mode</mark>, <mark>Flash</mark> and the transmit test tone can be used to verify correct interface functioning. The <mark>Options Menu</mark> sets RX and TX boost, RX demodulation, RX on delay, TX off delay, TX prelimiting and limiting, and the TX mixers.

Changes take effect immediately, but are only saved to `usbradio.conf` by <mark>Write (Save) Current Parameter Values</mark>. Be sure to use it before exiting the menu if you want to keep your changes.

The tune menu can also be started from the <mark>Interface Tune CLI</mark> item of [`node-setup`](node-setup.md). See [USB Interfaces](../adv-topics/usbinterfaces.md) for more on the tune menus.

!!! note "CTCSS Configuration"
    Many USB interfaces do not provide COS and CTCSS hardware signals. For these interfaces you need to change the <mark>CTCSS From</mark> setting to 'no'. If this setting is not correct, you will find you are unable to ***kerchunk*** your node.

## BUGS
Report bugs to https://github.com/AllStarLink/app_rpt/issues

## COPYRIGHT
Copyright (C) 2010, Jim Dixon, WB6NIL, and AllStarLink under the terms of the GNU General Public License Version 2.

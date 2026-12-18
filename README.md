# Muse Gadget Keep Link

An optional connected-standby patch for the [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk).

Keep Link prevents the automatic Wi-Fi disconnect after two minutes of low-power operation on battery, allowing a Muse gadget to remain available for conversations while its screen is off.

## Why?

On the Waveshare ESP32-S3-Touch-AMOLED-1.75C, the stock firmware disconnects Wi-Fi and stops the Muse session after a period of low-power inactivity. Reconnecting can sometimes result in HTTP 502 errors and long delays before Muse becomes available again.

Instead of changing the VM wake or reconnection logic, this patch disables only the automatic Wi-Fi nap when explicitly enabled.

## Features

- Keeps Wi-Fi and the existing Muse Link session eligible to stay connected during screen-off standby.
- Preserves display sleep, CPU frequency scaling, light-sleep eligibility and Wi-Fi modem power saving.
- Leaves pairing, authentication, tokens and existing VM wake/retry logic unchanged.
- Supports custom avatars and the optional WASM applications profile.
- Disabled by default; standard firmware behavior remains unchanged unless enabled.

## Tested configuration

| Component | Version |
| --- | --- |
| Board | Waveshare ESP32-S3-Touch-AMOLED-1.75C |
| Board profile | `s3` |
| SDK revision | `d717e283691d8c24735dcb6181a2e78560854589` |
| ESP-IDF | v6.0.3 |

Initial on-device testing was successful. Host tests cover the enabled and disabled policies, Wi-Fi keeper behavior, battery simulation and avatar build-profile compatibility.

## Installation

Download `charm-keep-link-d717e283.patch` from this repository, then clone the official SDK:

```bash
git clone https://github.com/facebookincubator/muse-gadget-sdk.git
cd muse-gadget-sdk
git switch -c charm-keep-link d717e283
```

Apply the patch from its download location:

```bash
git apply --check /path/to/charm-keep-link-d717e283.patch
git apply /path/to/charm-keep-link-d717e283.patch
```

With ESP-IDF v6.0.3 installed and its environment activated, build the firmware:

```bash
cd esp32
MUSE_KEEP_LINK=1 tools/muse/board.sh build s3
```

Verify the option is enabled:

```bash
grep '^CONFIG_MUSE_KEEP_LINK_ON_BATTERY=y' \
  build-muse-waveshare-s3-175c-keep-link/sdkconfig
```

Flash the board, replacing the serial port with your own:

```bash
MUSE_KEEP_LINK=1 tools/muse/board.sh flash s3 /dev/cu.usbmodem1201
```

Do not erase the flash or reset pairing simply to install this patch.

## Optional WASM applications and custom avatars

Build with both features enabled:

```bash
MUSE_APPS=1 MUSE_KEEP_LINK=1 tools/muse/board.sh build s3
```

Generate and validate a personal avatar:

```bash
MUSE_APPS=1 MUSE_KEEP_LINK=1 python3 tools/muse/avatar.py --no-flash
```

The avatar tool prints the flash command for its validated firmware. Use the same build flags when building or flashing. Personal avatar files are not included in this repository.

## Restore standard behavior

The feature is off by default. To return to stock Wi-Fi nap behavior:

```bash
unset MUSE_KEEP_LINK
tools/muse/board.sh build s3
tools/muse/board.sh flash s3 /dev/cu.usbmodem1201
```

## Limitations

Keeping Wi-Fi associated is expected to increase battery consumption compared with the stock disconnect policy. Long-duration stability and the exact power impact have not yet been quantified. The patch reduces the need to reconnect but cannot guarantee availability during network or server outages.

Compatibility with newer SDK revisions must be verified before applying the patch. Flashing custom firmware is at your own risk.

## Credits

Based on the open-source [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk) by Meta and its contributors.

This is an independent community patch, not an official Muse or Meta release. Upstream source code remains subject to its original Apache-2.0 license and copyright notices.

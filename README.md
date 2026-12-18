# Bluetooth Proxy for LILYGO TTGO T-Display

Turn a cheap ESP32 board into a Bluetooth Low Energy (BLE) range extender for [Home Assistant](https://www.home-assistant.io), with a live meter and graph on its screen. Everything runs locally, no cloud needed.

![Screens](docs/screens.jpg)

## Bluetooth proxy

Home Assistant can only hear BLE sensors that are close to its own Bluetooth adapter. A Bluetooth proxy sits closer to those sensors, listens for their messages and forwards them over WiFi.

```
BLE sensor ~~Bluetooth~~> T-Display ──WiFi──> Home Assistant
```

1. A sensor (for example a thermometer) broadcasts a small advertisement every few seconds.
2. The proxy picks it up.
3. It forwards the raw data to Home Assistant over the ESPHome API.
4. Home Assistant decodes it with the matching integration (SwitchBot, BTHome, Xiaomi, and others).

The proxy does not know or care which sensors you own. It forwards everything it hears, and you choose your own sensors in Home Assistant, so there are no sensor addresses in the firmware and no reflashing for a new sensor.

Good to know:

- It does not amplify the radio signal. It moves a receiver closer to your sensors.
- Place it roughly halfway between Home Assistant and the far sensor, or close to the sensor. It needs a good 2.4 GHz WiFi signal.
- It is BLE only. Speakers and headphones (Bluetooth audio) do not work with it.
- Some sensors encrypt their data (for example Xiaomi with stock firmware). Home Assistant then asks for a bindkey.

## Screens

Press the button on GPIO35 (the bottom button when the USB port is on the right) to switch screens.

- **Meter:** advertisements per second, number of devices seen and the strongest signal over the last 10 seconds.
- **Graph:** advertisements per second over the last 60 seconds.

The dot in the corner shows whether Home Assistant is connected. Devices from your neighbours are counted too, so a high number does not prove that your own sensor is received. Check that in Home Assistant.

## Hardware

- LILYGO TTGO T-Display (classic ESP32, 240x135 screen). The T-Display-S3 is **not** supported.
- A USB data cable (not a charge-only cable) and a USB power supply.

## Install

1. Install [ESPHome](https://esphome.io) (for example `pip install esphome`).
2. Download this repository.
3. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your own 2.4 GHz WiFi name and password. This file is ignored by git, so your password never ends up in the repository.
4. Connect the board and run:

   ```
   esphome run bt-proxy.yaml
   ```

If the upload fails or the connection drops, unplug the board, hold **both buttons**, plug it back in and run the command again. Some boards also work more reliably at a lower speed: `esptool --baud 115200`.

The first build takes several minutes.

## Add to Home Assistant

1. Wait until the screen shows the meter.
2. In Home Assistant go to **Settings > Devices & services**. The proxy shows up under **Discovered** as **Bluetooth Proxy**.
3. Click **Configure** and confirm. If it does not appear, choose **Add integration > ESPHome** and enter the IP address of the board.
4. The dot on the screen turns green and says "HA online". Your BLE sensors then appear under **Discovered** or in the Bluetooth integration.

## WiFi hotspot (fallback)

If the board cannot join your WiFi, it starts a hotspot called `BT-Proxy-Setup` (password `bt-proxy-setup`) with a setup page at `192.168.4.1`. This list of networks does not always show every network, for example 5 GHz or hidden networks. If yours is missing, fix `secrets.yaml` and flash again instead.

## Settings

At the top of `bt-proxy.yaml`:

- `gauge_max`: the number of advertisements per second at which the gauge is full (default 50).
- `name` and `friendly_name`: the device name in Home Assistant.

## Security

The setup hotspot password and the ESPHome OTA updates are not protected by a unique secret. For a hardened setup, add a `password:` under `ota:` and choose your own hotspot password.

## License

MIT

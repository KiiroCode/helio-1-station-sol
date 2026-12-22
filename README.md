# HELIO-1 ground station

The ground station of **HELIO-1**, a desk-sized CubeSat, in a single HTML page: live telemetry and commands over **Bluetooth Low Energy**, with no app to install and no server.

**[Try it in your browser](https://kiirocode.github.io/helio-1-station-sol/)** and press **Simulation**: a fake HELIO-1 answers, no hardware needed. The interface is in French.

<img src="docs/station.png" alt="Ground station in simulation mode: attitude, solar panels, health and commands" width="360">

## What it does

- **Attitude**: artificial horizon, roll and pitch.
- **Solar panels**: angle and light level of each of the two panels, and how they are being pointed.
- **Health**: battery, case open or closed, boot count, uptime.
- **Commands**: deploy, fold, new light sweep, light tracking or virtual sun, leave safe mode.
- **Log**: the last events recorded on board.

## Security

The link is part of the exercise. HELIO-1 only accepts an encrypted and authenticated connection, paired with a 6-digit code shown on its own screen. Commands carry an anti-replay counter, displayed on the page.

## With the real HELIO-1

Web Bluetooth does not exist in Safari: on an iPhone, open the page in the Bluefy browser, press **Connecter**, then type the code shown on its screen. The other end is an ESP32-C3 running the [HELIO-1 firmware](https://github.com/KiiroCode/helio-1-firmware), with a motion sensor, two servo-driven panels and an OLED screen.

# EMG Prosthetic Hand

A 3D-printed robotic hand controlled by forearm muscle signals. Four surface EMG channels are sampled by an ESP32, a machine-learning model recognises the grip, and servos move the fingers.

> **Status: v3.0 in progress.** 4-channel sampling works. Data recording and grip classification are next.

<p align="center">
  <img src="docs/v2-demo.gif" alt="EMG hand v2 closing and opening with the user's hand" width="600">
  <br>
  <em>v2: single-channel EMG control. The 4-channel version (v3) is in progress.</em>
</p>

## How it works

```mermaid
flowchart LR
    A[4x EMG sensors] --> B[ESP32<br/>2 kHz per channel]
    B -->|USB serial| C[Laptop<br/>features + LDA]
    C -->|grip command| D[ESP32 + PCA9685]
    D --> E[Hand servos]
```

1. **Sense:** four Muscle BioAmp Patchy v0.2 sensors on the forearm.
2. **Sample:** the ESP32 reads GPIO 32-35 with its continuous ADC mode, at 2 kHz per channel.
3. **Extract features:** MAV, WL, ZC and SSC over 200 ms windows, every 50 ms.
4. **Classify:** Linear Discriminant Analysis (LDA) in scikit-learn, with 3-of-5 voting to smooth the output.
5. **Move:** a PCA9685 board drives the servos.

Steps 3-5 are planned for v3.0.

## Versions

| Version | Control | Status |
|---|---|---|
| v1 | 1 EMG channel, single threshold | Done |
| v2 | v1 + wrist kept upright with an IMU and PID | Done |
| **v3.0** | 4 EMG channels, LDA running on a laptop | In progress |
| v3.1 | LDA running on the ESP32, no laptop | Planned |

## Hardware

- ESP32 development board
- 4x Muscle BioAmp Patchy v0.2, with 3 electrodes each
- Resistor divider on each sensor output, to protect the 3.3 V ADC pins
- PCA9685 servo driver and hobby servos
- Battery and buck converter
- 3D-printed hand (Bambu Lab P1S)

**Safety:** run the laptop on battery, unplugged from its charger, whenever electrodes are on the skin. This is a student project, not a medical device.

## Repository structure

```text
firmware/   ESP32 code
python/     recording, features, training and live control
data/       recorded EMG sessions
docs/       wiring diagram, photos and results
```

## Getting started

```bash
git clone https://github.com/bulletgowee/emg-prosthetic-hand.git
cd emg-prosthetic-hand
python -m venv .venv
.venv\Scripts\activate
pip install numpy pandas matplotlib pyserial scikit-learn pyqtgraph PySide6
```

Flash the sketch in `firmware/` using Arduino-ESP32 core 3.x.

### Serial format

921600 baud, one 9-byte frame per sample, about 2000 frames per second.

| Byte | Content |
|---|---|
| 0 | Sync byte `0xAA` |
| 1-8 | Channels 1-4, each a little-endian `uint16` |

## Results

To be added once measured: accuracy on a held-out session, confusion matrix, and delay from muscle to movement.

## Credits

- Hand design based on [InMoov](https://inmoov.fr) by Gael Langevin. The mechanical files are not mine and keep their original licence.
- EMG sensors by [Upside Down Labs](https://upsidedownlabs.tech).

## Licence

The code in this repository is under the MIT Licence. This does not cover the InMoov parts.

## Author

Achal, B.Tech Electronics and Communication Engineering, Pandit Deendayal Energy University

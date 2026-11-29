# About

IoT light sensor app. Light state is sent to a rest endpoint which saves it to Google Cloud
Monitoring.

I use this to monitor the light at my mom's house so I know if she's ok.

The app consists of 2 parts located in `src/`:
- esp8266_monitor. This is the sender built on ESP8266.
- http_iot_streamer. HTTP REST web service storing the data in Google Cloud Monitoring.


# esp8266_monitor

## Prerequisites

- Install [PlatformIO Core](https://docs.platformio.org/en/stable/core/installation/index.html).
- In `src/esp8266_monitor/`, copy `config.h.example` to `config.h` and fill in the `CHANGEME` values. If you already have a `config.h`, set `PHOTO_PIN` to `3` for the rewired board.

## Build, upload, and monitor

Run these commands from the repository root. Put the ESP-01 in programming mode on the UART adapter before uploading. After uploading, switch to run mode, open the monitor, and reset the module to see its startup logs.

```sh
pio run
pio run -t upload
pio device monitor
```

The default environment targets the 1 MB ESP-01. For a 512 KB module, use `pio run -e esp01` and `pio run -e esp01 -t upload`.


# Hardware

Eagle PCB and schematic files (plus exported PDFs) are in `hardware/`:
- `hardware/granny-nanny.sch` / `hardware/granny-nanny-schematic.pdf` — Schematic
- `hardware/granny-nanny.brd` / `hardware/granny-nanny-board.pdf` — PCB layout

## ESP-01 sensor wiring

The Eagle files show the original wiring, with the `VR2` wiper connected to `GPIO2`. That layout used `PHOTO_PIN 2`. Darkness or a disconnected photocell could pull `GPIO2` low and prevent boot.

### Current board wiring

```text
     3.3 V
       |
 [R1 photocell]
       |
      CCW
       |
 [VR2 10 k] <--- wiper --- RX (GPIO3) on ESP-01
       |
       CW
       |
      GND

 3.3 V ---[10 k pull-up]--- GPIO2 on ESP-01
```

The original connection from the `VR2` wiper to `GPIO2` is disconnected. A jumper connects the wiper to `RX` (`GPIO3`), and a 10 kΩ resistor pulls `GPIO2` up to regulated 3.3 V. The `R1` photocell is soldered directly to the board. The outer legs of `VR2` connect to `R1` and ground as shown above.

The firmware on this board uses `PHOTO_PIN 3`. The ESP-01 is programmed off the sensor PCB because the sensor circuit shares the UART RX pin.


# http_iot_streamer

## Prerequisites

- Service account named `svc-http-iot-streamer`.
- Copy `.env.yaml.example` to `.env.yaml` and edit the corresponding values. File is located in
`src/http_iot_streamer/`.

## Deploy

    ./scripts/deploy.sh

## Run locally

Create a virtual environment and install the service dependencies:

    cd src/http_iot_streamer
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

Set the required configuration values, then start the service:

    export API_KEY=local-api-key
    export ENVIRONMENT=local
    export PROJECT=your-gcp-project-id
    python main.py

The service listens on `http://localhost:8080`. To send it a test request:

    curl --data '{"light": true}' --header 'content-type: application/json' \
      'http://localhost:8080/light/status?apikey=local-api-key'

Valid requests write a metric to Google Cloud Monitoring, so local runs need Google
Cloud credentials that can write metrics to the selected project.

## Test

This will send a test payload to the deployed service:

    ./scripts/test.sh

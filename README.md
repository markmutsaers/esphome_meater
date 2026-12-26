# esphome_meater
ESPHome script for readout Meater BBQ thermometer, to be used in Home Assistant

Code copied from original post on Home Assistant forum:

https://community.home-assistant.io/t/support-for-meater-true-wireless-cooking-thermometer/513156

## Setup

Add the entries from `secrets.yaml.example` to the `secrets.yaml` of your ESPHome installation, with your own values.

## Saving the probe's battery

- The ESP polls the temperature every 15 seconds and the battery level every 5 minutes, instead of letting the probe send a value every 2 seconds.
- Turn off the switch "Meater connection" after cooking to drop the Bluetooth connection. It turns on again when the ESP restarts.
- Put the probe back in its charger when you are done.

## Sensors

- "Meater Tip Temperature" is the average of the five sensors in the tip; "Meater Tip Temperature 1" to "5" are the separate values.
- "Meater Last Update" is on the ESP's web interface only: the time of the last temperature received from the probe.

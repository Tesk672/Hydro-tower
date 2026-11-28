# Hydro-tower

Cyber Physical Systems final project - a small, single-level hydroponic tower for our Cyber-Physical Systems course.

## Hardware list

| Component | Purpose in the project |
|---|---|
| Arduino MKR WiFi | Main controller; reads sensor data and provides Wi-Fi connectivity. |
| Ultrasonic sensor | Measures distance, for example to estimate the water level in the reservoir. |
| Temperature sensor | Measures the surrounding air temperature. |
| 9 V water pump | Circulates water through the hydroponic system. |
| Water temperature sensor | Measures the temperature of the water in the system. |
| PIR motion sensor | Detects nearby movement. |
| Moisture sensor | Measures moisture near the plants or in the growing medium. |

## How it works

The Arduino periodically reads the connected sensors. At a configurable interval, it switches on the water pump to irrigate the tower. The system compares measured values with configurable thresholds and sends an alert when a value is outside its allowed range.

The Arduino's Wi-Fi connection enables users to view sensor readings and alerts online and update system settings, such as measurement and watering intervals and parameter thresholds.

### Basic control cycle

1. Read sensor measurements at the configured sampling interval.
2. Compare readings with the configured thresholds.
3. Send an online alert if a reading is outside its allowed range.
4. Run the water pump according to the configured watering schedule.
5. Make readings, alerts, and configuration available online over Wi-Fi.

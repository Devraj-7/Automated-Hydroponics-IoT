# Automated Hydroponics Dosing System (IoT)

MCU-based IoT automation system for hydroponic nutrient dosing — sensor monitoring, automated pump control, and cloud-based remote monitoring.

## Hardware used

- ESP8266 (Wi-Fi enabled MCU)
- pH sensor + EC (electrical conductivity) sensor
- Peristaltic dosing pumps (relay-controlled)
- Water level sensor

## What it does

- ADC samples pH and EC sensor outputs at regular intervals
- Control logic compares readings against target ranges
- If pH or nutrient levels are out of range → corresponding pump activates for a calculated dose duration
- Wi-Fi module sends readings to cloud dashboard (MQTT / HTTP) for remote monitoring

## Key firmware work

- ADC sampling and sensor calibration (linear mapping of raw ADC counts to pH/EC values)
- Pump control logic: timed relay switching with lockout to prevent overdosing
- IoT connectivity: MQTT publish to broker, retained messages for dashboard display
- Non-volatile storage: last calibration values stored in EEPROM/flash across resets

## What I learned

Calibrating ADC-based chemical sensors requires understanding the relationship between physical units and raw counts — and handling sensor drift over time. The IoT layer added complexity around reconnection logic when Wi-Fi drops.

## Tools

`Embedded C` `ESP8266` `ADC` `MQTT` `EEPROM` `GPIO` `Relay control` `IoT`

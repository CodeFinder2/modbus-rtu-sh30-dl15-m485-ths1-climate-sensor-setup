# Overview
These scripts demonstrates the use of 5 SHT30 temperature and humidity sensors connected via Modbus RTU (RS485). Interfaced with an USB adapter connected to an Ubuntu desktop computer.

Tested with "JZK USB auf RS485 Konverter Adapter, kompatibel mit Windows 10, 8, 7, XP, Vista, Linux und Mac OS" (6,59€)
https://www.amazon.de/dp/B09SB85W3J
![USB stick](./images/rs485-usb-stick.jpg)

and the following sensor: "SHT30 Temperatur- und Feuchtigkeitssensor mit Kabel, wasserdicht, RS485-Ausgang, Standard-MODBUS-RTU-Protokoll, 1 m Länge, -40 bis +125" (Style C, 10.99€ per piece)
https://de.aliexpress.com/item/1005004705579055.html

![SHT30 sensor](./images/sensor.png)

# Exemplary Output

```bash
$ python3 -m venv env
$ source env/bin/activate
$ python3 read_sensors.py
Starte Bus-Abfrage aller Sensoren...

Sensor 1:  19.7°C |  46.0% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.4°C |  55.2% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.6%
Sensor 1:  19.4°C |  46.8% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.5°C |  55.1% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.5%
Sensor 1:  19.5°C |  46.8% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.4°C |  55.1% | Sensor 4:  16.5°C |  52.4% | Sensor 5:  16.5°C |  54.5%
Sensor 1:  19.5°C |  46.9% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.4°C |  55.1% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.5%
Sensor 1:  19.4°C |  46.9% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.4°C |  55.2% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.5%
Sensor 1:  19.4°C |  46.9% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.4°C |  55.1% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.5%
Sensor 1:  19.5°C |  47.0% | Sensor 2:  17.0°C |  52.7% | Sensor 3:  16.5°C |  55.1% | Sensor 4:  16.5°C |  52.5% | Sensor 5:  16.5°C |  54.5%
...
```

# Final setup
This is the final working setup:
- About 50m of bus wire; wires to sensors kept rather short (voltage at last sensor was about 5.098V)
- Sensors daisy chained (no star topology)
- 120 Ohm termination resistor at sensor ID 5 (last sensor in the chain); probably better to also one at the beginning but working this ways already

![Fullly working setup](./images/full_final_setup.jpg)
![Detailed view](./images/detailed_setup_view_termination.jpg)

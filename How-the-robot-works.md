## Concept

![robotsketch](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/9654fde6-aed2-49cb-9f36-1defd33bd3f2)

![robotsketch2](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/f0b3fdb0-43bc-4c5b-b3f1-e29686156459)

<br>

---

## Wiring

![image](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/a0451f79-cc4c-4367-a92e-438589d4ae4e)

The Wokwi project is available here: https://wokwi.com/projects/394173930880344065

<br>

---

## Wifi

Uses `WiFi`, `WiFiClientSecure` libraries to connect to Wokwi's router. 

We send regular keep alives through established MQTT channel to prevent Wokwi's firewall from closing connection (also useful for troubleshooting overall)

<br>

---

## MQTTS

TLS certificate is generated using the one stored by HiveMQ. See: https://github.com/Artyom-kurguzkin/CC-ASRS/wiki/Configure-MQTT-nodes



<br>

---

## Actuators 

Currently only do a simple rotation as proof of concept when MQTT signal is received. The signal already contains coordinates for medication boxes, so independent work can be undertaken to complete the robot. 


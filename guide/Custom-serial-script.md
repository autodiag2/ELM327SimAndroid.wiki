This feature allow you to implement custom logic eg while testing vehicle specific commands. By default the custom serial script is in overlay mode so you don't have to reimplement all the elm327 behaviour (ats, vehicle commands) only the part you want to be custom.

<img width="270" height="480" alt="screenshot" src="https://github.com/user-attachments/assets/b16f3af3-269b-481d-9904-19f188d83760" />

In that script we define custom logic for engine RPM retrieve through standard OBD II PID:
 - There is a start block because of the loop the script need to known where execution actually began.
 - Receive a vehicle command : this is a top level instruction based on elm327 internal state (eg ATCAF state, multi pid request) that continue execution when 010C vehicle command is received.
 - Send a vehicle command : handle elm327 logic automatically (eg ATH, ATS, ATCAF states) and reply 410C1234

This is intentionally a minimalistic example you can go deeper with the [full reference](CUSTOM-SERIAL-SCRIPT-VCURRENT), non exhaustive things that you can do with: tweak send and receive addresses, define custom signals to receive over ELM327 for example [LEAF_12V_CURR](https://pelican.clutch.engineering/cars/nissan/leaf/parameters#g-battery).

# Generation using AI
The [reference](CUSTOM-SERIAL-SCRIPT-VCURRENT) is designed to be AI readable so you can generate custom logic for arbitrary vehicle.
Example of prompt:
```
write a custom serial script for elm327 emulator using reference : https://github.com/autodiag2/ELM327SimAndroid/wiki/CUSTOM-SERIAL-SCRIPT-V1. Make a script that receive and send using vehicle commands vehicle speed = 10km/h and Engine RPM = 1000 RPM
```
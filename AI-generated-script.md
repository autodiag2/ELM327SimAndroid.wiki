The [reference](CUSTOM-SERIAL-SCRIPT-VCURRENT) is designed to be AI readable so you can generate custom logic for arbitrary vehicle.
Example of prompt:
```
write a custom serial script for elm327 emulator using reference : https://github.com/autodiag2/ELM327SimAndroid/wiki/CUSTOM-SERIAL-SCRIPT-V1. Make a script that receive and send using vehicle commands vehicle speed = 10km/h and Engine RPM = 1000 RPM. Loop over so the scantool constantly read 10 km/h and engine 1000rpm.
```
# Installation guide as following

- [Mobius_v2.0.0_EN_Linux](https://github.com/IoTKETI/Mobius/wiki/Mobius_v2.0.0_EN_Linux)
- [Mobius_v2.0.0_EN_Windows](https://github.com/IoTKETI/Mobius/wiki/Mobius_v2.0.0_EN_Windows)
- [Mobius_v2.0.0_KR_Linux](https://github.com/IoTKETI/Mobius/wiki/Mobius_v2.0.0_KR_Linux)
- [Mobius_v2.0.0_KR_Window](https://github.com/IoTKETI/Mobius/wiki/Mobius_v2.0.0_KR_Windows)


# SSL/TLS Enabling Guide
- [Mobius SSL TLS Enabling](https://github.com/IoTKETI/Mobius/wiki/Mobius-SSL-TLS-Enabling) <br>

# Mobius
oneM2M IoT Server Platform

## Current Version
2.1.0

## Introduction
Mobius is the open source IoT server platform based on the oneM2M (http://www.oneM2M.org) standard. As oneM2M specifies, Mobius provides common services functions (e.g. registration, data management, subscription/notification, security) as middleware to IoT applications of different service domains. Not just oneM2M devices, but also non-oneM2M devices (i.e. by oneM2M interworking specifications and KETI TAS) can connect to Mobius.

## System Stucture
In oneM2M architecture, Mobius implements the IN-CSE which is the cloud server in the infrastructure domain. IoT applications communicate with field domain IoT gateways/devices via Mobius.

<div align="center">
<img src="https://user-images.githubusercontent.com/29790334/28322739-d7fddbc4-6c11-11e7-9180-827be6d997f0.png" width="800"/>
</div>
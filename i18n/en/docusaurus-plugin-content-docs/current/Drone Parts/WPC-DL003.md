---
title: RF Datalink Module
sidebar_label: RF Datalink Module
slug: /drone-parts/rf-datalink/wpc-dl003
---

# RF Datalink Module | WPC-DL003

The WPC-DL003 is a wireless datalink module that carries both video and data. Using 5G antennas, it transmits camera video and flight controller data simultaneously between the air unit (drone) and the ground unit (PC or ground control station).

---

## Module Overview

The figure below shows the WPC-DL003 module, SMA adapter cables, and 5G antennas.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/module-overview.webp').default} alt="WPC-DL003 module overview" width="100%" />
</div>

---

## Connector Pinout

:::danger Always connect the 5G antennas before powering on
The 5G antennas must be connected before the module is powered on. Otherwise, the module will be damaged.
:::

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/pinout-power-ethernet.webp').default} alt="Power input and Ethernet pinout" width="100%" />
</div>

### Power Input

| Pin | Name |
| :--- | :--- |
| 1 | 12V in |
| 2 | 12V in |
| 3 | GND |
| 4 | GND |
| 5 | GND |

### Ethernet

| Pin | Name |
| :--- | :--- |
| 1 | Rx+ |
| 2 | Rx- |
| 3 | Tx+ |
| 4 | Tx- |

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/pinout-uart-usb-camera.webp').default} alt="UART and USB Camera pinout" width="100%" />
</div>

### UART

<div className="equal-columns">

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Name** | Tx | Rx | GND | Rx(AUX) | Tx(AUX) | GND |

</div>

### USB Camera

<div className="equal-columns">

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Name** | 5V out | 5V out | D+ | D- | GND | GND |

</div>

---

## Link Architecture

WPC-DL003 modules are used in pairs:

* **Air unit (Server)**: Video from an IP Cam / USB Cam enters via Ethernet; data from the flight controller enters via UART.
* **Ground unit (Client)**: Receives the wireless video and outputs it via Ethernet to a PC or ground control station (GCS); data is output via UART.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/link-architecture.webp').default} alt="Link architecture" width="100%" />
</div>

---

## RTSP Video Streaming

The ground-unit WPC-DL003 sends video to the PC or GCS over Ethernet as an RTSP stream. You can play it with [QGroundControl (QGC)](https://qgroundcontrol.com/) or any other player that supports RTSP streams.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/rtsp-ground-station.webp').default} alt="RTSP video streaming" width="100%" />
</div>

---

## RTSP Video Streaming – QGC Example

1. Open QGC, click the QGC icon in the upper-left corner, select **Settings**, then click **Video** in the left menu.
2. Set **Source** to **RTSP Video Stream**.
3. In **RTSP URL**, enter the module's RTSP stream URL (format: `rtsp://192.168.144.88:55001/...`, where `192.168.144.88` is the module's IP).

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/qgc-rtsp-settings.webp').default} alt="QGC RTSP settings" width="100%" />
</div>

---

## Ethernet to JST GH 4P Adapter Cable

The module's Ethernet port uses a JST GH 4P connector. To connect it to a computer, use an adapter cable that wires the bare end of a network cable to the JST GH 4P as follows:

<div className="table-scroll">

| Network Cable Pin | Name | → | JST GH 4P Pin | Name |
| :--- | :--- | :---: | :--- | :--- |
| 1 | Tx+ | → | 3 | Tx+ |
| 2 | Tx- | → | 4 | Tx- |
| 3 | Rx+ | → | 1 | Rx+ |
| 6 | Rx- | → | 2 | Rx- |

</div>

Network cable pins 4, 5, 7, and 8 are not used.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/ethernet-to-jst-gh-4p-cable.webp').default} alt="Ethernet to JST GH 4P adapter cable" width="100%" />
</div>

---

## Network Settings

The PC needs a static IP in the same subnet as the module to receive video. The steps below use Windows as an example:

1. Open **Settings** → **Network & Internet** → **Ethernet** → **Change adapter options**.
2. Right-click the **Ethernet** adapter connected to the module and select **Properties**.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/network-adapter-properties.webp').default} alt="Open Ethernet properties" width="100%" />
</div>

3. Select **Internet Protocol Version 4 (TCP/IPv4)** and click **Properties**.
4. Select **Use the following IP address**, enter `192.168.144.XXX` as the IP address and `255.255.255.0` as the subnet mask, then click **OK**.

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/en/network-ipv4-settings.webp').default} alt="Set IPv4 address" width="100%" />
</div>

:::tip IP address rule
`XXX` can be any value from 1 to 254, as long as it does not conflict with another device's IP. For example, it cannot be `88` (the module's IP is `192.168.144.88`).
:::

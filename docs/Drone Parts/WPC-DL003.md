---
title: 無線數圖傳模組
sidebar_label: 無線數圖傳模組
slug: /drone-parts/rf-datalink/wpc-dl003
---

# 無線數圖傳模組 | WPC-DL003

WPC-DL003 是一款結合影像與數據傳輸的無線數圖傳模組，透過 5G 天線，在天空端（無人機）與地面端（PC 或地面控制站）之間同時傳送攝影機影像與飛控數據。

---

## 模組介紹

下圖標示 WPC-DL003 模組本體、SMA 轉接線與 5G 天線。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/module-overview.webp').default} alt="WPC-DL003 模組介紹" width="100%" />
</div>

---

## Connector Pinout

:::danger 上電前務必連接 5G 天線
模組上電前，一定要先接上 5G 天線，否則會損壞傳輸模組。
:::

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/pinout-power-ethernet.webp').default} alt="電源輸入與 Ethernet 腳位" width="100%" />
</div>

### 電源輸入

| Pin | 名稱 |
| :--- | :--- |
| 1 | 12V in |
| 2 | 12V in |
| 3 | GND |
| 4 | GND |
| 5 | GND |

### Ethernet

| Pin | 名稱 |
| :--- | :--- |
| 1 | Rx+ |
| 2 | Rx- |
| 3 | Tx+ |
| 4 | Tx- |

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/pinout-uart-usb-camera.webp').default} alt="UART 與 USB Camera 腳位" width="100%" />
</div>

### UART

<div className="equal-columns">

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **名稱** | Tx | Rx | GND | Rx(AUX) | Tx(AUX) | GND |

</div>

### USB Camera

<div className="equal-columns">

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **名稱** | 5V out | 5V out | D+ | D- | GND | GND |

</div>

---

## 傳輸鏈路架構圖

兩片 WPC-DL003 為一組使用：

* **天空端（Server）**：IP Cam / USB Cam 的影像透過 Ethernet 輸入，飛控的數據透過 UART 輸入。
* **地面端（Client）**：接收無線傳來的影像，透過 Ethernet 輸出至 PC 或地面控制站（GCS）；數據則透過 UART 輸出。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/link-architecture.webp').default} alt="傳輸鏈路架構圖" width="100%" />
</div>

---

## RTSP影像傳輸

地面端 WPC-DL003 透過 Ethernet 將影像以 RTSP 串流傳送至 PC 或 GCS。影像播放可使用 [QGroundControl（QGC）](https://qgroundcontrol.com/)，或其他支援 RTSP 串流的播放程式。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/rtsp-ground-station.webp').default} alt="RTSP 影像傳輸" width="100%" />
</div>

---

## RTSP影像傳輸 – 以QGC為例

1. 開啟 QGC，點選左上角的 QGC 圖示，選擇 **Settings**，再點選左側的 **Video**。
2. **Source** 選擇 **RTSP Video Stream**。
3. **RTSP URL** 輸入模組的 RTSP 串流網址（格式如 `rtsp://192.168.144.88:55001/...`，其中 `192.168.144.88` 為傳輸模組 IP）。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/qgc-rtsp-settings.webp').default} alt="QGC RTSP 設定" width="100%" />
</div>

---

## Ethernet 轉 JST GH 4P 轉接線

模組的 Ethernet 介面為 JST GH 4P，連接電腦時需使用轉接線，將網路線散線端依下表接至 JST GH 4P：

<div className="table-scroll">

| 網路線散線端 Pin | 名稱 | → | JST GH 4P Pin | 名稱 |
| :--- | :--- | :---: | :--- | :--- |
| 1 | Tx+ | → | 3 | Tx+ |
| 2 | Tx- | → | 4 | Tx- |
| 3 | Rx+ | → | 1 | Rx+ |
| 6 | Rx- | → | 2 | Rx- |

</div>

網路線 Pin 4、5、7、8 不使用。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/ethernet-to-jst-gh-4p-cable.webp').default} alt="Ethernet 轉 JST GH 4P 轉接線" width="100%" />
</div>

---

## 網路設定

PC 需設定與傳輸模組相同網段的固定 IP，才能接收影像。以下以 Windows 為例：

1. 開啟 **設定** → **網路和網際網路** → **乙太網路** → **變更介面卡選項**。
2. 在連接模組的 **乙太網路** 上按右鍵，選擇 **內容**。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/network-adapter-properties.webp').default} alt="開啟乙太網路內容" width="100%" />
</div>

3. 選擇 **網際網路通訊協定第 4 版（TCP/IPv4）**，點選 **內容**。
4. 選擇 **使用下列的 IP 位址**，IP 位址輸入 `192.168.144.XXX`，子網路遮罩輸入 `255.255.255.0`，按 **確定**。

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/drone-parts/wpc-dl003/network-ipv4-settings.webp').default} alt="設定 IPv4 位址" width="100%" />
</div>

:::tip IP 位址設定規則
`XXX` 可為 1–254 之間的任意值，但不可與其他設備的 IP 重複。例如不能設為 `88`（傳輸模組 IP 為 `192.168.144.88`）。
:::

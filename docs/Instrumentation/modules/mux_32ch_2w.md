---
sidebar_label: 'cPCI 32ch-2W MUX'
description: 32通道兩線式多工切換器
keywords: [儀器與控制, 訊號量測, 自動化測試, 控制模組, WPC控制]
---
# cPCI 32ch-2W MUX

## 1. 簡介

---

cPCI 32ch-2W MUX 是一張 1-to-32 通道的兩線式（2-wire）多工切換器。

## 2. 特色

---

*   通道數：32 通道 (2-wire)
*   電流負載：每個 PIN 腳最高可承受 1A 電流。
*   應用：低接點阻抗特性使其非常適合自動化量測應用。
*   擴充性：可以將兩張 cPCI 32ch-2W MUX 卡片組合使用，搭配成 1-to-32ch 4-wire 量測系統。

### 使用說明

---

使用時，只需將儀器的 +/- 端接到 COM +/-，並將 Ch_X +/- 分別接到待測物接腳，即可使用一套儀器最多測量 32 組 DUT。

## 3. 外觀與腳位

---

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/instrumentation/cPCI_32ch-2W_MUX.webp').default} alt="cPCI 32ch-2W MUX Appearance" width="60%" />
</div>

<div style={{textAlign: 'center'}}>
  <img src={require('@site/static/img/instrumentation/cPCI_32ch-2W_MUX_Pinout.webp').default} alt="cPCI 32ch-2W MUX Pinout" width="60%" />
</div>

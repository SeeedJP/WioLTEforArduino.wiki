# ハードウェア

## 外観

![13](img/13.png)

* 3.3V-Bは、ソフトウェアで電源ON/OFF。

## Groveコネクターのピン割当

|Groveコネクターピン|STM32F4ピン|
|:--|:--|
|D38|PC6|
|D39|PC7|
|D20|PB4|
|D19|PB3|
|A6|PA6|
|A7|PA7|
|A4|PA4|
|A5|PA5|
|UART1-RX|PB7|
|UART1-TX|PB6|
|I2C1-SCL|PB8|
|I2C1-SDA|PB9|

## USB電源供給

電流が2A以上供給できるUSB電源と、高品質なUSBケーブルを使用してください。

> USBケーブルの抵抗が大きい場合、LTEモジュール電源をONしたときに再起動してしまう事象が発生しています。

## 仕様

|部品|機能|値|
|:--|:--|:--|
|STM32F4マイコン|プロセッサー|STM32F405RG, ARM Cortex-M4, 168MHz|
||フラッシュメモリ|1Mバイト|
||内蔵SRAM|192Kバイト|
|LTE|LTE Cat.1|FDD-LTE B1/B3/B8/B18/B19/B26|

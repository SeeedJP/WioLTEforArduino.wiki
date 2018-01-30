# ハードウェア

## 外観

![13](img/13.png)

* 3.3V-Bは、[ソフトウェア](Reference-ja#powersupplygrove)で電源ON/OFF。

## Groveコネクターのピン割当

|Groveコネクターピン|STM32F4ピン|(代替機能)|(追加機能)|
|:--|:--|:--|:--|
|D38|PC6|TIM3_CH1, TIM8_CH1, USART6_TX||
|D39|PC7|TIM3_CH2, TIM8_CH2, USART6_RX||
|D20|PB4|TIM3_CH1||
|D19|PB3|TIM2_CH2||
|A6|PA6|TIM3_CH1, SPI1_MISO, TIM13_CH1|ADC12_IN6|
|A7|PA7|TIM3_CH2, SPI1_MOSI, TIM14_CH1|ADC12_IN7|
|A4|PA4||ADC12_IN4, DAC_OUT1|
|A5|PA5|SPI1_SCK|ADC12_IN5, DAC_OUT2|
|UART1-RX|PB7|TIM4_CH2, I2C1_SDA, **USART1_RX**||
|UART1-TX|PB6|TIM4_CH1, I2C1_SCL, **USART1_TX**||
|I2C1-SCL|PB8|TIM4_CH3, TIM10_CH1, **I2C1_SCL**, CAN1_RX||
|I2C1-SDA|PB9|TIM4_CH4, TIM11_CH1, **I2C1_SDA**, CAN1_TX||

## SIM

nano SIMとマイクロSDの2in1ソケットを実装しています。

nano SIMを差すときは、下図のように端子面を基板側にして挿入してください。

![14](img/14.png)

### 動作確認済みSIM

|メーカー|製品名|動作確認結果|
|:--|:--|:--|
|SORACOM|SORACOM Air SIMカード サイズ:ナノ（データ通信のみ）|〇|
|SORACOM|SORACOM Air SIMカード サイズ:ナノ（SMS/データ通信）|〇|
|IIJmio|音声機能付きSIM みおふぉん|〇|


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
|インターフェイス|SIM|nano SIM (2 in 1 socket)|
||SD|micro SD (2 in 1 socket)|

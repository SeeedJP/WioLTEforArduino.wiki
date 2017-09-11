# 開発環境のセットアップ

## Arduino IDEの確認

Wio LTEのプログラムは、Arduino IDEでプログラミング、コンパイル、書き込みすることができます。

> パソコンにArduino IDEが入っていない場合は、[インストール](InstallArduinoIDE.ja.md)してください。

Arduino IDEを起動して、ツール > ボード の、Wio Tracker LTE が表示されていることを確認します。

> Wio Tracker LTEが見つからない場合は、[Wio Tracker LTEボードの追加](AddWioLTEBoard.ja.md)が必要です。

![12](img/12.png)

## Wio LTEのモードとデバイスドライバーの動作確認

Wio LTEのマイコンは、**DFUモード**と**通常モード**の2つのモードがあります。

**DFUモード**はArduino IDEで作成したプログラムをマイコンへ書き込むときに使用するモードで、**通常モード**はマイコンへ書き込んだプログラムを実行するモードです。

それぞれのモードが正しく動作しているか、必要なソフトウェアが入っているか、を確認しましょう。

### DFUモード

**BOOTボタン**を押しながら**USBコネクター**にUSBケーブルを接続すると、マイコンがDFU(Device Firmware Upgrade)モードで起動します。

すでにUSBケーブルが接続されている場合は、**BOOTボタン**を押しながら**RSTボタン**をクリックして、DFUモードで再起動させることができます。

![5](img/5.png) ![6](img/6.png)

マイコンがDFUモードで起動すると、デバイスマネージャーの"ユニバーサルシリアルバスデバイス"配下に"STM32 BOOTLOADER"が表示されます。

![3](img/3.png)

> "ほかのデバイス"配下に"STM32 BOOTLOADER"が表示されている場合は、[Wio Tracker LTEボードの追加](AddWioLTEBoard.ja.md)が必要です。
> 
> ![8](img/8.png)

> "ユニバーサルシリアルバスコントローラー"配下に"STM Device in DFU Mode"が表示されている場合は、[WinUSBデバイスドライバーに切り替え](ReplaceDriver.ja.md)が必要です。
> 
> ![10](img/10.png)

### 通常モード

マイコンが通常モードで起動しているときにUSBケーブルを接続すると、デバイスマネージャーの"ポート"配下に"STMicroelectronics Virtual COM Port"が表示されます。

![4](img/4.png)

> "ほかのデバイス"配下に"STM32 Virtual ComPort in FS Mode"と表示されている場合は、[Virtual COM Portデバイスドライバーのインストール](InstallVCOMDriver.ja.md)が必要です。
> 
> ![7](img/7.png)

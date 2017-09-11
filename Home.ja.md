# Wio LTE for Arduino

Wio LTEのArduino IDE用ライブラリです。

## Wio LTE

![1](img/1.png)

Wio LTEは、Seeedが開発しているマイコンモジュールです。

GroveコネクターとSTM32F4マイコン、LTEモジュールが載っており、Arduino IDEで素早くプロトタイピングすることができます。

## 機能

|カテゴリー|機能|スケッチ例|注記|
|:--|:--|:--|:--|
|電源制御|LTEモジュール電源|||
||Groveコネクター電源|||
|表示|フルカラーLED表示|basic/LedSetRGB||
|LTE|受信強度|basic/GetRSSI||
||NTP時刻同期|basic/GetTime||
||SMS送信|sms/SendSMS|日本語未対応|
||SMS受信|sms/ReceiveSMS|日本語未対応|
||UDP/TCPクライアント送信|||
||UDP/TCPクライアント受信|||
||HTTPクライアントGET||ContentType固定[^1]|
||HTTPクライアントPOST||ContentType固定[^1]|

[^1]: application/x-www-form-urlencoded

## 開発環境のセットアップ

開発環境のセットアップは[こちら](Setup.ja.md)。

## リファレンスマニュアル

リファレンスマニュアルは[こちら](Reference.ja.md)。


## スケッチ例

|内容|スケッチ例|
|:--|:--|
||basic/GetRSSI|
||basic/GetTime|
||basic/LedSetRGB|
||grove/grove-button|
||grove/grove-buzzer|
||grove/grove-gps|
||grove/grove-temperature-and-humidity-sensor|
||grove/grove-ultrasonic-ranger|
||sms/SendSMS|
||sms/ReceiveSMS|
||soracom/soracom-funnel|
||soracom/soracom-harvest|

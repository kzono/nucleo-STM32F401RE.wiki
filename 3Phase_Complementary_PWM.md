# 3相相補PWM
3相ブラシレスモータを駆動するには、コンプリメンタリなPWMを((U,U~), (V,V~), (W,W~))の３セット出力する必要がある。
nucleo なボードの場合、高機能タイマである TIM1を使う。

リファレンスマニュアル(RM0368)より
```
12.1
TIM1 の概要
高機能制御タイマ（TIM1）は、プログラム可能なプリスケーラによって駆動される 16 ビット自動再
ロードカウンタで構成されています。
入力信号のパルス長の測定（入力キャプチャ）や出力波形の生成（出力比較、PWM、デッドタイム
を挿入した相補 PWM）など、さまざまな目的に使用できます。

```
「デッドタイム（トランジスタの貫通電流を防ぐため）を挿入した相補PWM」を生成できる。さすが！素晴らしい！

Microchip Technology [PWM Edge, Center Aligned Modes](https://skills.microchip.com/digital-power-converter-basics-using-dspic33-digital-signal-controllers/693874)より

![デッドタイムありの相補PWM](https://microchip.wdfiles.com/local--files/pwr3101:pwm-edge-center-aligned-modes/center-aligned-pwm-configuration.png)

- [STM32 nucleoでモータ制御①　三相相補PWM設定&動作確認](https://qiita.com/ichitaSwitch/items/4dd05467d90919b777d8)
- [【STM32(nucleo)】TIMモジュールでモータ駆動用の三相相補PWM出力＋PWMに同期したAD変換＋BRK信号によるPWM信号遮断機能を構成する方法【PlatformIO】](https://ichitaswitch.com/tim-pwm-brk-adc/)
- [Cortex-M4F(Nucleo-F446REボード)で、三相相補PWMを二系統使う](https://magnolia-tech.jp/post-2510/)
- [STM32F303k8+HALで相補PWM生成を試した](https://qiita.com/r_u__r_u/items/c71ce07071a8c8673428)

# ことの起こり
これまでは STM32 な開発環境として Software Workbench を使っていた。ところが、STMicroなサイトで開発環境として非推奨になっていた。
その代わりに 2019年4月に STM32CubeIDE というものが新しくリリースされていた。有料だった TrueStudio（STMicroに買収された）とSTMCubeMXを統合したものらしい。気がつくのに半年かかったが（汗、使ってみることにする。

他に考えられる開発環境は、
 + Mbed
 + Platform.io + VSCode
がある。
## 参考URL
 + [TM32CubeIDEなる新IDEが出た(使用記)](http://blueeyes.sakura.ne.jp/2019/04/28/2308/)
 + [Nucleo-F401RE(mbed)で遊ぶ01: Lチカ](http://thuruthurutoru.hatenablog.com/entry/2015/04/12/143849)
 + [ARM MBED NUCLEO-F401RE](https://os.mbed.com/platforms/ST-Nucleo-F401RE/)

# タイマ割り込み
STM32 は豊富なタイマを持っており、機能が異なる。また、MCUによって個数も異なる。

| タイマの種類 | タイマ番号  |特徴   |
|---|---|---|
|アドバンスタイマ| TIM1 |モータ向けオプションあり|
| 基本タイマ |  TMR6, TMR7 | 入出力を持たない |
| 汎用タイマ | 16bit:TIM3,TIM4 32bit:TIM2,TIM5 | PWM出力できる |
| 汎用タイマ | TIM9,TIM10,TIM11 | PWM出力できる |
## 参考URL
 + [STM32いじってみた(6) タイマー割り込み編](http://blueeyes.sakura.ne.jp/2017/09/16/495/)
 + [STM32における汎用タイマー割り込み](https://www.tnksoft.com/blog/?p=7046)
 + [(自分用メモ)STM32のベーシックタイマー(TIM6/TIM7を使う)](http://gsmcustomeffects.hatenablog.com/entry/2017/03/14/040335)
 + [STM32F303K8 タイマー割り込み 本番](https://ccwo.hatenablog.jp/entry/2017/08/21/171810)
# PWM
CPU を使わず（割り込みハンドラを使わない）、タイマのみで出力を切り替える。

 + [STM32のタイマだけを使ってLチカする](https://qiita.com/kanehara/items/89d6a6c8828e7608c177)

# DMA + PWM

 + [STM32のタイマとDMAを組み合わせてLチカする](https://qiita.com/kanehara/items/119b554703bf4273d35b)
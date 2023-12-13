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

# クロックの設定
![STM32F401RE_block_diagram](https://github.com/kzono/nucleo-STM32F401RE/assets/5336084/09313add-fb49-43ad-a97d-d5129f663f0f)

高機能タイマ TIM1 を使う。TIM1 は　APB2につながっている。HSI RC は内蔵RC発振回路で 16MHz。プリスケーラ等の設定で、TIM1のクロックは 16MHz になっている。CubeMX の Clock Configuration の図で設定値はわかる。自動生成したコードから、構造体の設定値もわかる（はず）。しかし、どのレジスタのどのビットが対応するのかは、ハードウェアマニュアルとレジスタを定義したヘッダファイルを見ないと明確にはならない。
## TIM1 のレジスタ
4種類ある。
 - カウンタレジスタ(TIMx_CNT)
 - プリスケーラレジスタ(TIMx_PSC)
 - 自動再ロードレジスタ(TIMx_ARR)
 - 繰り返しカウンタレジスタ(TIMx_RCR)
自動再ロードレジスタの値がカウント値の上限となる。自動再ロードレジスタとカウンタレジスタの値を比較し、カウンタレジスタの値が自動再ロードレジスタの値を超えると、オーバーフローのイベントが発生する。アップカウントモードだとカウンタレジスタの値を 0 にリセットするし、アップダウンモードだとカウントダウンに切り替わる。

-[Nucleo-F401REのクロック関係ハードウエア](https://jhalfmoon.com/dbc/2023/03/28/micropython%E7%9A%84%E5%8D%88%E7%9D%A198-stm32%E7%89%88%E3%80%81nucleo%E3%81%AE%E3%82%AF%E3%83%AD%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A%E3%82%92%E8%A6%8B%E7%9B%B4%E3%81%99/)
![nucleoF401RE_clock_config_16MHz](https://github.com/kzono/nucleo-STM32F401RE/assets/5336084/6e1d6399-a6a5-4fa9-8a8f-0838c0b00e20)
 ## センタアラインモード
相補PWMを出力するための設定を考える。
- 周期を決めるカウント数
- 割り込みのタイミングを決めるカウント数。デッドタイムを考慮して2種類必要。
参考URLにしたがって、周期を 10kHz のセンタアラインモードを考える。16MHz のクロックをカウントして10kHz になれば良いので、
16MHz/10kHz = 16000カウント。0 から 8000 までカウントアップ、8000 から 0 までカウントダウン。
レジスタにこのカウンタと、オートリロードのせっていをすれば、カウントアップとカウントダウンするはず。

### 出力比較（output compare）モード
カウント値が特定の値になったとき、タイマピンの出力を Hi or Low に切り替えるときにこのモードを使う。
「リファレンスマニュアル 0368 12.3.9 出力比較モード」参照のこと。
センタアラインモードで、比較レジスタとカウンタ値が一致したときの出力を「反転」に設定すれば、PWM出力になる。
（リファレンスマニュアル 12.3.10 PWM モード）

## 相補出力とデッドタイム挿入
RM0368 12.3.11 を参照すること。

## 6ステップPWM
(U, V, W)の3相は 120°位相がずれているはず。

- [BLDCモーターへの最も効果的なコミュテーションの方法は何でしょうか。](https://jp.cuidevices.com/blog/what-is-the-most-effective-way-to-commutate-a-bldc-motor)
- [DCブラシレスモータを制御する際の PWMによる影響を理解する](https://www.portescap.com/ja-JP/%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9/%E5%B0%8F%E5%9E%8B%E3%83%A2%E3%83%BC%E3%82%BF%E4%BB%95%E6%A7%98%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-/%E3%83%9B%E3%83%AF%E3%82%A4%E3%83%88%E3%83%9A%E3%83%BC%E3%83%91%E3%83%BC/dc%E3%83%96%E3%83%A9%E3%82%B7%E3%83%AC%E3%82%B9%E3%83%A2%E3%83%BC%E3%82%BF%E3%82%92%E5%88%B6%E5%BE%A1%E3%81%99%E3%82%8B%E9%9A%9B%E3%81%AE-pwm%E3%81%AB%E3%82%88%E3%82%8B%E5%BD%B1%E9%9F%BF%E3%82%92%E7%90%86%E8%A7%A3%E3%81%99%E3%82%8B)


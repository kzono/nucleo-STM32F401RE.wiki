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
# レジスタ定義ファイル
stm32CubeMX　でコード生成した場合、nucleo-F401RE のレジスタ定義ファイルは

```
/Drivers/CMSIS/Device/ST/STM32F4xx/Include/stm32f401xe.h
```
になる。ファイルがあるフォルダの位置が深い。。。

これらのレジスタを理解するには、リファレンスマニュアルの各ペリフェラルごとのレジスタの種類、及びそのビットごとの役割を理解する必要がある。

# タイマ割り込み
STM32 は豊富なタイマを持っており、機能が異なる。また、MCUによって個数も異なる。

| タイマの種類 | タイマ番号  |特徴   |
|---|---|---|
|アドバンスタイマ| TIM1 |モータ向けオプションあり|
| 基本タイマ |  TMR6, TMR7 | 入出力を持たない |
| 汎用タイマ | 16bit:TIM3,TIM4 32bit:TIM2,TIM5 | PWM出力できる |
| 汎用タイマ | TIM9,TIM10,TIM11 | PWM出力できる |

nucleo STM32F401RE を使って、TIM3を例に説明する。

CubeMXの Clock Configuration タブで、TIM3 のクロックは APB1Timer clocks(MHz) になる。
この画面の設定はソースコードに次のように反映される。(main.c)
```
  /** Initializes the CPU, AHB and APB busses clocks 
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSI;
  RCC_OscInitStruct.PLL.PLLM = 16;
  RCC_OscInitStruct.PLL.PLLN = 336;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV4;
  RCC_OscInitStruct.PLL.PLLQ = 7;

```
上記の設定だと、TIM3の入力クロックAPB1Timer clocksは　84MHzとなる。
このクロックに対し、 TIM3用のプリスケーラと周期を計算する。LEDの点滅周期を1s=点灯時間は 500ms とする。
```84MHz / プリスケーラ / 周期　 = 2 Hz```
となるように、プリスケーラと周期の値を設定する。
``` 84MHz/1000/42000 = 2 Hz ```
この設定は、ソースコードに次のように反映される。(main.c)
```
/* USER CODE END TIM3_Init 1 */
  htim3.Instance = TIM3;
  htim3.Init.Prescaler = 999;
  htim3.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim3.Init.Period = 42000;
  htim3.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim3.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_DISABLE;
```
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
# ことの起こり
電力効率を上げるためにはブラシレスDCモータ、PMSM(Permanent Magnet Synchronous Motor)が良いらしい。
そして、このモータを駆動するには**ベクトル制御　FOC**が必要らしい。

制御方法には、3通りぐらいあるらしい。
 - 矩形波制御
 - 制限は制御
 - FOC制御
 - [ブラシレスDCモータ～Ｈブリッジ回路](https://memo.soarcloud.com/%E3%83%96%E3%83%A9%E3%82%B7%E3%83%AC%E3%82%B9dc%E3%83%A2%E3%83%BC%E3%82%BF%EF%BD%9Eh%E3%83%96%E3%83%AA%E3%83%83%E3%82%B8%E5%9B%9E%E8%B7%AF/)

STMicro
- [モーター制御　リファレンスガイド](https://www.st.com/content/ccc/resource/sales_and_marketing/promotional_material/brochure/bf/aa/d0/60/38/83/43/74/Brochure_Motor_Control.pdf/files/Brochure_Motor_Control.pdf/jcr:content/translations/ja.Brochure_Motor_Control.pdf)
- [3相ベクトル制御（FOC）リソース](https://www.st.com/ja/applications/industrial-motor-control/3-phase-field-oriented-control-foc.html#resource)

# 3相相補PWM
- [STM32 nucleoでモータ制御①　三相相補PWM設定&動作確認](https://qiita.com/ichitaSwitch/items/4dd05467d90919b777d8)
- [【STM32(nucleo)】TIMモジュールでモータ駆動用の三相相補PWM出力＋PWMに同期したAD変換＋BRK信号によるPWM信号遮断機能を構成する方法【PlatformIO】](https://ichitaswitch.com/tim-pwm-brk-adc/)
- [Cortex-M4F(Nucleo-F446REボード)で、三相相補PWMを二系統使う](https://magnolia-tech.jp/post-2510/)
- [STM32F303k8+HALで相補PWM生成を試した](https://qiita.com/r_u__r_u/items/c71ce07071a8c8673428)


# ベクトル制御
- [STM32F4のDACとDMAで正弦波](https://qiita.com/amutou/items/f0b8b6bff411b4cb8d98)
- [3相全波ブラシレスモータの駆動](https://micro.rohm.com/jp/techweb_motor/knowledge/basics/basics-05/671)
- [
31 DACへ直接データ出力 sin/cos波発生 （NVIC,割り込み優先度,GPIO,LED）（割り込みあり）](https://sites.google.com/site/stm32datasheet/home/060-STM32-program-smpls/31-dac-direct-sine-cos)

# ドライバ回路
- [3相ベクトル制御（FOC）H/W評価ツール](https://www.st.com/ja/applications/industrial-motor-control/3-phase-field-oriented-control-foc.html#hw-evaluation-tools)

- [SparkFun TMC6300搭載3相ブラシレスモータードライバ](https://www.switch-science.com/products/8953?pr_prod_strat=copurchase&pr_rec_id=4efc6b7bb&pr_rec_pid=7782314082502&pr_ref_pid=7782314049734&pr_seq=uniform)
制御信号はこんぷりめんたりな矩形波をU、V、Wで6つ。

電源電圧と出力電流から、

- [X-NUCLEO-IHM07M1](https://www.st.com/content/st_com/ja/products/ecosystems/stm32-open-development-environment/stm32-nucleo-expansion-boards/stm32-ode-move-actuate-hw/x-nucleo-ihm07m1.html)
  - Nominal operating voltage range from 8 V to 48 VDC
  - 2.8 A output peak current (1.4 ARMS)
- [X-NUCLEO-IHM11M1](https://www.st.com/content/st_com/ja/products/ecosystems/stm32-open-development-environment/stm32-nucleo-expansion-boards/stm32-ode-move-actuate-hw/x-nucleo-ihm11m1.html)
   - Low voltage range from 1.8 V to 10 V
   - Current up to 1.3 Arms
- [X-NUCLEO-IHM17M1](https://www.st.com/ja/ecosystems/x-nucleo-ihm17m1.html)
- Low voltage range from 1.8 V to 10 V
- Current up to 1.3 Arms
- Full overcurrent protection and short-circuit protection
- Thermal shutdown
- Compatible with STM32 Nucleo boards
- Equipped with ST morpho connectors
- Hall/Encoder motor sensor connector and circuit
- Potentiometer available for speed regulation
- RoHS compliant


BLDCはRC飛行機やRCカーでよく使われている。
## RCカー
- [タミヤのブラシレスモータ](https://www.tamiya.com/japan/products/54611/index.html)
品質は安心だが、高い。

## RC飛行機
過去に [HobbyKing]()で３つほどBLDCモータを購入している。通常はモータとともに ESCを購入するものらしいが、自分は購入していない。値段だけ見れば [aliExpress](https://ja.aliexpress.com/)が安いが、品質が怪しいので購入はためらわれる。[sparkfun](https://www.sparkfun.com/)や[adafruit](https://www.adafruit.com/)のほうが信用できる。 

- [EMAX BL2215/20](http://atorie-m-m.shop-pro.jp/?pid=21879606) 12V 程度で良いらしい。
- [TURNIGY 2211-1700](https://hobbyking.com/jp_jp/turnigy-2211-brushless-motor-1700kv.html)
  Turnigy なもーたは2セルな電圧が最適らしい。3.7V/セル。

amazon で格安のものを発見！

　-[ARCELI 2200KV ブラシレスモーター 2212-6 30A ESC プロペラ RC飛行機パーツ](https://www.amazon.co.jp/dp/B081CW2928)

ドローンやRC飛行機が世界中で売れまくっているんだろう、量産効果でこの価格になっていると思われる。
# 大電流用端子
モータのように大電流を流すときの端子は」 EC3,EC5 と呼ばれるものらしい。
- [ECシリーズ EC3 オスメスコネクタセット](https://eleshop.jp/shop/g/gLCO31B/)

これらの端子をどうやってケーブルに取り付けるのか？圧着ではなさそう。

- [EC5コネクタｰの装着方法について](https://rctips.jp/archives/52212767.html)
- [EC5コネクターでケーブル作成](https://ameblo.jp/citrinerine/entry-12649544373.html)
- [いじわるなEC5コネクタ](https://kub2019.blog.fc2.com/blog-entry-907.html)
- [【日曜大工】～ＲＣバッテリー～～ジャンプスタータバッテリー～ｅｃ５コネクターのはんだ付け](https://www.youtube.com/watch?v=c_QBpvDvOVI)

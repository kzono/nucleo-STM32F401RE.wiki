# 用意するもの
## ハードウェア
* [STM32 Nucleo Board STM32F401](http://akizukidenshi.com/catalog/g/gM-07723/)
* [L6470使用 ステッピングモータードライブキット](http://akizukidenshi.com/catalog/g/gK-07024/)
* [バイポーラ ステッピングモーター ST-42BYH1004](http://akizukidenshi.com/catalog/g/gP-07600/)
* [ステッピングモーター用ブラケット B4201](http://akizukidenshi.com/catalog/g/gP-12487/)
* [ブレッドボード・ジャンパー延長ワイヤ(メス-メス) 15cm青 (10本入)](http://akizukidenshi.com/catalog/g/gP-03476/)
* [スイッチングACアダプター12V2A STD-12020U](http://akizukidenshi.com/catalog/g/gM-06239/)
* [2.1mm標準DCジャック⇔スクリュー端子台](http://akizukidenshi.com/catalog/g/gC-08849/)

他に回したい小型ステッピングモータが手元にある。
* [ステッピングモーター SPG27-1101](http://akizukidenshi.com/catalog/g/gP-11839/)\350-
* [コパルステッピングモーター SPG20-1332](http://akizukidenshi.com/catalog/g/gP-05710/)\270-

L6470(\1800-) はコパルモータにはちょっともったいない。
* [DRV8835使用ステッピング&DCモータドライバモジュール](http://akizukidenshi.com/catalog/g/gK-09848/)\300-

小さくてハイパワーな奴は
 + オリエンタルモータ[PKP225D15A2](https://www.orientalmotor.co.jp/products/detail.action?hinmei=PKP225D15A2&seriesCd=GCG0)

がよさそう。\5000-
### L6470 ステッピングモータドライバ
モータ電源電圧は 8V 〜 48V だが、それより低い定格のモータも回せるらしい。モータ電源電圧は８V以上を与え、
L6470のレジスタ設定で、出力電圧を制御できる。
- [適合するモーターの電圧は？ 2012-06-18更新](https://strawberry-linux.com/support/12023/1471031)
```
このモジュールのモーター電源は８Ｖ～４５Ｖが必要です。L6470がサポートする電圧です。８Ｖ以下はL6470のローボルテージロックアウトが働くので動作しません。モータ電源には必ず８Ｖ以上必要です。

モーターはこの範囲のものが使えますが４Ｖ，３Ｖ以下のものでもパワーのコントロールができますので使用可能です。
```
- [STMicro L6470](http://www.ne.jp/asahi/o-family/extdisk/L6470/L6470_Rev7_DSJP.pdf)
```
Vout = Vs x Kval
Vs: モータ電源電圧
Vout:出力電圧
Kval: モータ出力係数。レジスタで設定する。
```
ということなので、例えば電源電圧 9V, 出力電圧 5V ならば Kval = (5/9)*100(%) = 55.6(%) となる。

|型番 | 定格電圧（V）|Kval(モータ電源電圧 9V)|Kval(モータ電源電圧 12V)|
|----|------------|---------------|----------------|
| [バイポーラ ステッピングモーター ST-42BYH1004](http://akizukidenshi.com/catalog/g/gP-07600/)   |  5V | 55.6|500/12=41.6 |

また、[17PM-K044-AKZ](http://akizukidenshi.com/catalog/g/gP-06578/)だと、定格入力電圧は書いておらず、定格電流が 0.9A と鳴っている。また、1相あたりの抵抗が　5.6Ω　なのでオームの法則から 0.9 x 5.6 = 5.04V となる。従って、ST-42BYH1004　と同じ Kval を使える。




## ソフトウェア
### モータ
[Motor Control Software Development Tools  ](https://my.st.com/content/my_st_com/en/products/development-tools/software-development-tools/motor-control-software-development-tools.html?querycriteria=productId=SC2115)
### CubeMX
STMicrosystems が用意している CubeMX を使うと、STM32のペリフェラルを使用するための設定ファイルを自動生成してくれる。
* [STM32CubeMX](https://my.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stm32cubemx.license=1551463314924.product=STM32CubeMX.version=5.1.0.html)
CubeMXは結構いろいろなIDE用のプロジェクトを作成してくれる。
### IDE
IDE はいろいろなものが使える。[STM32ソフトウェア開発スイート](https://www.st.com/ja/development-tools/stm32-ides.html?querycriteria=productId=LN1200)にまとめられている。

2019年はじめに [CubeMX IDE]() が公開された。STMicroSystems 公式であり、Cube MX + TrueStudio な感じで、これからはこれ一択かもしれない。

以下はもう推奨されない。
* [System Workbench](http://www.openstm32.org/Downloading%2Bthe%2BSystem%2BWorkbench%2Bfor%2BSTM32%2Binstaller)
* [TrueSTUDIO](https://atollic.com/truestudio/)

以前に [CooCox CoIDE](https://github.com/coocox)を使っていたのだが、今(2019年3月）では、おすすめではないらしい。


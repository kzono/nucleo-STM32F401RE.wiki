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

秋月で、さらに安価なものを見つけた。
* [ユニポーラー ステッピングモーター 28BYJ-48 5V](https://akizukidenshi.com/catalog/g/g113256/) \250-

L6470(\1800-) はコパルモータにはちょっともったいない。==>　そもそも SPG27-1101 はユニポーラだった！
* [DRV8835使用ステッピング&DCモータドライバモジュール](http://akizukidenshi.com/catalog/g/gK-09848/)\300- ==> これもバイポーラ用。

ユニポーラ用を探してみた。
* 日本無線　[ステッピングモータードライバーIC NJW4350D](https://akizukidenshi.com/catalog/g/g114716/) DIP package
* 東芝　[ステッピングモータードライバーIC TB6615PG](https://akizukidenshi.com/catalog/g/g115886/)
* 東芝　[ステッピングモータードライバーIC TB67S158NG](https://akizukidenshi.com/catalog/g/g114832/)
* サンケン　[2相ステッピングモータードライバー ユニポーラー駆動用 SLA7078MPRT](https://akizukidenshi.com/catalog/g/g108015/) ZIP package

小さくてハイパワーな奴は
 + オリエンタルモータ[PKP225D15A2](https://www.orientalmotor.co.jp/products/detail.action?hinmei=PKP225D15A2&seriesCd=GCG0)

がよさそう。\5000-


【モータの仕組みなど参考となるサイト】
 - [ステッピングモータードライブICの使い方](https://www.pulsemotor.com/feature/steppingmotordrive.html)
 - [ステッピングモーターの種類とその特徴](https://emb.macnica.co.jp/articles/16819/)

ユニポーラの場合、逆起電力対策として、（クランプダイオードとツェナーダイオード）のセットを4つ外付けする必要があるらしい。
 - [ダイオードを使用したクランプ回路とは？原理や動作について](https://detail-infomation.com/diode-clamping-circuit/)
 - [静電気放電保護用ダイオード（ESD保護ダイオード）の電気的特性について教えてください。](https://toshiba.semicon-storage.com/jp/semiconductor/knowledge/faq/diode_tvs-diodes/what-are-the-typical-electrical-characteristics-of-esd-protection-diodes-dynamic-resistance-and-clamp-voltage.html)
 - [【電気電子回路】クランプ回路の原理と用途：ダイオードで過電圧や静電気からICを保護](https://denkikouji.fukulabo-e9.com/2019/12/191228_clampcircuit/)
 - []()
 - []()



### [L6470 ステッピングモータドライバ](L6470_Stepping_Motor_Driver)
STMicroSystems のL6740　というステッピングモータドライバ IC がかなり良さそう。
比較的安価で高性能（マイクロステップ駆動をサポート！）なモジュールを秋月と StrawberryLinux で買える。

SPIでコマンドを送ることによってモータを制御する。 
### [STM32 の SPI](STM32_SPI)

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


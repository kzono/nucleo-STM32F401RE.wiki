# マブチとタミヤ
モータの基本はやっぱりブラシ付きDCモータ。日本人なら[マブチモータ](https://www.mabuchi-motor.co.jp/)
[マブチの工作用モータ](https://www.mabuchi-motor.co.jp/motorize/branch/motor/)
- FA-130RA
- [RE-280RA](https://www.mabuchi-motor.co.jp/motorize/branch/motor/pdf/re_280ra.pdf)
- [RS-380PH](https://product.mabuchi-motor.co.jp/detail.html?id=98)
- RS-540SH

あと、[タミヤのギヤードモーター](https://www.tamiya.com/japan/robocon/topics/gearedmotor171107.html)

# DCモータドライバ

- [TB6612使用 Dual DCモータドライブキット](https://akizukidenshi.com/catalog/g/gK-11219/)
- [DRV8835使用DCモータードライブキット](https://akizukidenshi.com/catalog/g/g110346/)モータ電源2～11V、ロジック電源2V～7V

DRV8835のモジュールならば、模型用マブチモータを回せる！（模型用小型マブチモータは乾電池で回せるように 1.5V 又は3.0V）
また、ロジック電源としてUSBの5V を使える！　こちらのほうが使いやすそう。

DRV8835のモジュールとマイコンは

- [ブレッドボード・ジャンパーワイヤ 15cm白](https://akizukidenshi.com/catalog/g/g102936/)
- [ブレッドボード・ジャンパー延長ワイヤ(メス-メス) 15cm青](https://akizukidenshi.com/catalog/g/g103476/)

で接続すればよい。

# モータ用電源
 - [スイッチングACアダプター 3V2A AD-A030P200](https://akizukidenshi.com/catalog/g/g115507/)
 - [2.1mm標準DCジャック⇔スクリュー端子台](https://akizukidenshi.com/catalog/g/g108849/)

2.1mm標準DCジャック⇔スクリュー端子台とDRV8835使用DCモータードライブキットをケーブル（例えば [コネクター付コード 2P(D) 赤黒](https://akizukidenshi.com/catalog/g/g105682/)のコネクタ部分を切り落として）で接続すればよい。

# 参考URL

- [STM32　 モーター制御 X-Cube-MCSDKを使おう　準備編](https://qiita.com/usashirou/items/9aa311654e2aa859a9a2)
- [STのモータ制御開発キットで『自力で』モータを回す　Vol.1 強制転流](https://qiita.com/motorcontrolman/items/5a9c17008314f0224ef9)
- [STのモータ制御開発キットで『自力で』モータを回す　Vol.2 電流検出](https://qiita.com/motorcontrolman/items/c24666e3d0fb258a080f)
- [【STM32】無償のRAMモニターJ-Scopeを使おう](https://qiita.com/motorcontrolman/items/c1910c5a51fb29a700fd)

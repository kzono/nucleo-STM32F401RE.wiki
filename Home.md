Welcome to the nucleo-STM32F401RE wiki!
# ことのおこり
ARM な開発用基板として、この基板を採用その理由は値段と mbed に対応している点。

実際に試してみて驚いたが、エムベッドはとても使いやすい。組み込みソフトウェア開発の最初の敷居をものすごく下げることができる。

## STM32 マイコンの型番ネーミングルール
 - [STM32製品品名ルール](https://www.stmcu.jp/naming/)
 - [ICパッケージの種類](https://www.chip1stop.com/sp/knowledge/045_types-of-ic-packages)

# ステッピングモータを回す
昔、ステッピングモータを回したことがある。秋月で買った多摩精機のもの[多摩川 2相ステッピングモーター TS3103N124](https://www.originalmind.co.jp/useds/44647)とコパルの小型のもの[SPG27-1101](http://akizukidenshi.com/catalog/g/gP-11839/)だ。[FUTABAのドライバIC TA7291P (2個入)](http://akizukidenshi.com/catalog/g/gI-02001/)を使って蛇の目基板にはんだ付けしてドライブ回路を作った。思い出した。マイクロマウスをつくるために H8/3069 で作った。
~~マイコンはたぶん AVR を使ったはず。~~
どちらもユニポーラ駆動だったような気がする。1相励磁、2相励磁などの動作確認を行った。

当時、マイクロステップ駆動という方法があることを知ったが、実際に回路を作ってソフトウェアで制御することはしてなかった。
今では、[マイクロステップ対応のドライブ基板(L6470使用 ステッピングモータードライブキット)](http://akizukidenshi.com/catalog/g/gK-07024/)が安価に秋月で購入できるようになった。

ちなみに。小型でパワーがあるステッピングモータを探したところ、
 + オリエンタルモータ[PKP225D15A2](https://www.orientalmotor.co.jp/products/detail.action?hinmei=PKP225D15A2&seriesCd=GCG0)
を発見。モータが5000円なのは想定通り。ドライブユニットは12,000円。まあ、プロが製品に使うものだからこんな価格になる。
 + [2相ステッピングモーター用 バイポーラ駆動ドライバ CVD215BR-K](https://www.orientalmotor.co.jp/products/detail.action?hinmei=CVD215BR-K)

ステッピングモータを使って作りたいものがあるので、久しぶりにモータを回すことにする。
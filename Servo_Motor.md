
- [マイクロサーボ９ｇ　ＳＧ－９０](https://akizukidenshi.com/catalog/g/gM-08761/)

- [STM32CubeIDEを使ってみよう How To STM32CubeIDE 日本語版 (13) PWMでサーボモーター（SERVO)を動かしてみよう](https://qiita.com/usashirou/items/2d0fedf59a3cef083b87)

HALを使わず、レジスタ操作をしている。教育的にはこちらが良いかも。
- [STM32F303K8(Nucleo)でサーボモーターを動かす(レジスタ操作)](https://ameblo.jp/denshi-1996/entry-12810828964.html)

# 電源と電流
マイコンと違い、サーボモータもモータなのでそれなりに電流を必要とするはず。マイコンはUSB５V電源で問題ないが、モータ電源はきっと別電源を用意したほうが良いはず。
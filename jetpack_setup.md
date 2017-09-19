# Jetpackセットアップ

## 母艦PC仕様
今回、TX1のセットアップに使用したパソコンの仕様は以下の通りです。

|  | 仕様 |
|:--------:|:--------:|
|    OS    |   ubuntu14.04 LTS 64bit |
|Karnel|3.13.0-24-generic |
| プロセッサ| Intel® Core™ i7-4770 CPU @ 3.40GHz × 8 |

## Jetpackをダウンロード
[ここ](https://developer.nvidia.com/embedded/jetpack)で最新版、もしくは[Jetson ダウンロードセンター](https://developer.nvidia.com/embedded/downloads)から仕様にあったJetpackをダウンロードします。

|今回使用したJetpack | ダウンロードセンター |
|--------|--------|
|    ![](picture/jetpack3.png) |![](picture/downloadcenter.png) |

今回使用したJetpackはJetpack 3.1
これでTX1にubuntu 16.04をインストールします。


## 母艦PC側の準備
ダウンロードした```JetPack-*.run```に実行権限を与えます。
実行すると様々なファイルがその場に展開されるので，まず```~/Jetpack/```などのディレクトリを作り，その中で実行して下さい．

実行例:
```bash
$ mkdir ~/Jetpack && mv ~/Downloads/JetPack-*.run ~/Jetpack
$ sudo chmod +x JetPack-*.run
```

実行権限を与えた後に実行します．
```bash
$ ./JetPack-*.run
```

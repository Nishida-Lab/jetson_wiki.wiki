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
|    ![](picture/jetpack_ver3.png) |![](picture/downloadcenter.png) |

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

以下、GUI操作になります。スライドショー形式で紹介します。

まずは実行直後
![](picture/jetpack_01.png)

「OK」をクリック
![](picture/jetpack_02.png)

「next」
![](picture/jetpack_03.png)

今回はTX1なので「TX1」を選択してnext
![](picture/jetpack_04.png)

管理者権限が必要なのでパスワードを入力
![](picture/jetpack_05.png)

インストールするパッケージを選択するために「next」から、
![](picture/jetpack_06.png)

今回は「Accept All」を選択。全部インストールします。
![](picture/jetpack_18.png)

TX1がネットワークに接続する方法を選択。今回はルータにつないでネットに接続します。
![](picture/jetpack_07.png)

TX1と同じルータにつながっているデバイスを選択。大抵「eth0」のはず
![](picture/jetpack_08.png)

next
![](picture/jetpack_09.png)

新しくターミナルが立ち上がります。
![](picture/jetpack_10.png)

母艦PC側の操作は一旦ここまで。TX1の準備をしてから次に行きます。
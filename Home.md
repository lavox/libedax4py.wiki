# libedax4py
## 概要
libedax4pyは、edaxの主なコマンドをpythonから実行するためのpythonモジュールです。使用するためにはlibedax(Cライブラリ)が必要になります。
## 前提環境
### OS
v0.1.0現在、libedax(Cライブラリ)のバイナリは以下のみ用意しています。

* Mac OSX
* Windows 32bit

libedax4py自体はlinuxやWindows 64bitでも使えるはずですので、libedaxをコンパイルすることができれば動くかもしれません。

### python
python3.5で動作検証しています。用意したexampleはpython3以上でないと動作しません。libedax4pyのパッケージ自身がpython2で動くかどうかは未検証です。

## 準備
libedax4pyを動作させるためには、以下の作業が必要です。

### pythonのインストール
[python公式サイト](https://www.python.org)からpython3系の最新版をダウンロードしてインストールしてください。libedax4pyのインストールにはpipが必要ですが、python3系の最新版では標準で入っているはずです。

### libedaxのダウンロード
[libedaxのリリースモジュール](https://github.com/lavox/edax-reversi/releases)より最新版をダウンロードしてください。v0.1.0現在、Mac OSX版、Windows 32bit版のみ用意してあります。

他のOSでトライしてみたい方は、[libedax(edax-reversiのlibedaxブランチ)](https://github.com/lavox/edax-reversi/tree/libedax)からソースをダウンロードしてコンパイルしてみてください(うまくいくかどうかはわかりませんが)。

参考までに、OSX版、Windows 32bit版のコンパイルは以下のように行なっています。

OSX版
```sh
make libbuild COMP=gcc OS=osx
```

Windows 32bit版
```sh
mingw32-make libbuild COMP=gcc OS=windows ARCH=x86
```
※MINGWを使っています

### edaxのbookとeval.datの準備
`eval.dat`は[edax公式サイト](https://github.com/abulmo/edax-reversi/releases)から入手可能です。bookはこのパッケージをわざわざ使おうとされている方は既にお持ちだと思いますので説明は省略します。

### libedax4pyのインストール
[本プロジェクトのリリースタブ](https://github.com/lavox/libedax4py/releases)からlibedax4pyの最新版をダウンロードしてください。ダウンロード後、以下のコマンドを実行してください。

```sh
pip install libedax4py-0.1.0.tar.gz
```

# 概要
libedax4pyは、edaxの主なコマンドをpythonから実行するためのpythonモジュールです。使用するためにはlibedax(Cライブラリ)が必要になります。
# 準備
## 前提環境
### OS
v0.1.0現在、libedax(Cライブラリ)のバイナリは以下のみ用意しています。

* Mac OSX
* Windows 32bit

libedax4py自体はlinuxやWindows 64bitでも使えるはずですので、libedaxをコンパイルすることができれば動くかもしれません。

### python
python3.5で動作検証しています。用意したexampleはpython3以上でないと動作しません。libedax4pyのパッケージ自身がpython2で動くかどうかは未検証です。

## インストール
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
[本プロジェクトのリリースモジュール](https://github.com/lavox/libedax4py/releases)からlibedax4pyの最新版をダウンロードしてください。ダウンロード後、以下のコマンドを実行してください。

```sh
pip install libedax4py-0.1.0.tar.gz
```

### モジュールの配置
ダウンロードしたファイルを配置します。配置場所はどこでも良いのですが、ここでは以下のように置いたとして説明します。

```
HOME_DIRECTORY
+-- libedax/
    +-- bin/
    |   +-- libedax.dylib  (Mac OSX)
    |   +-- libedax-x86.dll  (Windows 32bit)
    +-- data/
        +-- book.dat
        +-- eval.dat
```

### 環境変数の設定
動的ライブラリ(dylibやdll)が参照できるようにするため、配置したパスを環境変数に設定する必要があります。

Windowsの場合は`PATH`に追加します。

```sh
set PATH=%PATH%;HOME_DIRECTORY¥libedax¥bin
```

Mac OSXの場合は`DYLD_LIBRARY_PATH`に設定します。

```sh
export DYLD_LIBRARY_PATH=HOME_DIRECTORY/libedax/bin
```

Linuxの場合は未検証ですが、`LD_LIBRARY_PATH`を設定する必要があるものと思われます。

# 使い方
では、pythonのプログラムからedaxを呼び出してみましょう。

## 最低限必要なこと
libedax4pyを使ってedaxのコマンドを実行するには最低限以下の実装をする必要があります。

1. libedax4pyモジュールのインポート
2. edaxインスタンスの取得
3. edaxの初期化
4. edaxのコマンド実行(好きなだけ！)
5. edaxの終了処理

実装方法は以下の通りです。

```python
# 1. libedax4pyモジュールのインポート
from libedax4py import *

# 2. edaxインスタンスの取得
edax = libedax.INSTANCE;

# 3. edaxの初期化
arg = ["", "-book-file", "./data/book.dat", "-eval-file", "./data/eval.dat", "-level", "17" ];
edax.libedax_initialize(len(arg), edaxutil.to_cstr_array(arg));

# 4. edaxのコマンド実行(例：playコマンド)
edax.edax_play(b"f5d6c3d3c4f4f6");

# 5. edaxの終了処理
edax.libedax_terminate();
```

### 1.libedax4pyモジュールのインポート
これはこのまま書いてください。

### 2.edaxインスタンスの取得
毎回`libedax.INSTANCE`と書いてコマンドを実行することもできますが、面倒なのでこれもこのまま書いた方が良いでしょう。変数名は`edax`としていますが、変えても構いません。

### 3.edaxの初期化
プログラムの開始時に一度だけ実行してください(2回以上呼ばれることに対する対策はできていません)。初期化時に渡す配列には、通常版(実行モジュール版)のedaxを起動するときに指定する引数と同じ形式で指定することができます。ただし最初の要素は無視されますので、2個目の要素から記述するようにしてください。

`libedax_initialize`の引数に書いている`len`と`edaxutil.to_cstr_array`は呪文のようなものだと思ってそのまま書いてください。

上記の例では`book.dat`ファイルと、`eval.dat`ファイルへのパスを指定していますが、実行ディレクトリ(カレントディレクトリ)が`HOME_DIRECTORY/libedax`であることを仮定しています。

なお、`-book-file`,`-eval-file`を指定しなかった場合の初期値はそれぞれ`./data/book.dat`,`./data/eval.dat`なので、上記の例の場合は本当は省略することが可能です。

### 4.edaxコマンドの実行
v0.1.0現在、全てのコマンドを実装しているわけではありませんが、多くのedaxコマンドを実行することができます。実装済みのコマンド(関数)は以下を参照してください。`DLL_API`と書かれている関数が使用可能です。

https://lavox.github.io/libedax4py/html/libedax_8c.html

引数の型については以下のようになっています。

* int型
    * v0.1.0現在、引数のint型はpythonでもint型で指定してください
    * v0.1.0現在、戻り値のint型はpythonではbool型となります
* unsigned long long型
    * pythonのint型に対応します
* bool型
    * pythonのbool型に対応します
* char*型
    * 後述しますが、pythonのバイト列型に対応します
* それ以外の構造体
    * libedax4pyにて、対応するpythonのクラスを提供しています

char*についてですが、pythonの通常の文字列ではなくバイト列で指定する必要があります。
```python
edax.edax_play(b"f5d6c3d3c4f4f6");
```
のように、`b`を前につけるとバイト列になります。通常の文字列との変換は`encode()`,`decode()`で行うことができます。
```python
# 通常文字列
moves = "f5d6c3d3c4f4f6";
# バイト列に変換して実行
edax.edax_play(moves.encode());
```

なお、`edax.libedax_initialize`の引数に渡した配列は通常の文字列型でしたが、これは`edaxutil.to_cstr_array`でバイト列に変換してから渡しているのでこれで構いません。

また、outパラメータとして構造体を指定するケースがありますが、予めインスタンスを生成してから実行してください。
```python
# hintコマンドの実行例
hintlist = HintList();
edax.edax_hint(10, hintlist);
# 評価値の表示
for i in range(hintlist.n_hints):
    print(edaxutil.moveToString(hintlist.hint[i + 1].move));
    print(hintlist.hint[i + 1].score);
```
上記の例では実行結果を受け取るためのHintListを生成し、edax_hintの引数に指定して結果を取得しています。なお、hintlistのhintプロパティは配列になっていますが、添字は1始まりになっているので注意してください。また、hintのmoveプロパティは0=a1, 1=a2,..., 63=h8の数値になっています。`edaxutil.moveToString`でa1〜h8の文字列に変換することができます。

### 5.edaxの終了処理
これはプログラムの最後でそのまま実行してください。終了処理実行後、再度initializeを実行して使用開始することは今のところできません。

## exampleについて
使い方の例は以下のexampleにも置いてありますので参照してください。

https://github.com/lavox/libedax4py/tree/master/example

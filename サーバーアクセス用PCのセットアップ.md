このページには，サーバーアクセス用に Windows10 マシンをセットアップする方法を書き留めます。

# はじめに

Windows10 から今回データ解析で用いる Linux サーバーにアクセスして，リモートでデータ解析を行うには，ssh でログインし，そこで gcc を用いたコンパイルや，ROOT (データ解析プラットフォーム) を使います。そのとき，ROOT のグラフィックスを表示するために X Window と呼ばれるソフトが必要です。

ssh には Windows 上のソフト putty を用いる手もありますが，ここでは最近はやりの Windows Shell for Linux を使い，X Window サーバー（画面表示ソフト）をインストールして表示させてみましょう。

# Windows Shell for Linux (WSL) のインストール

Windows10 には Fall Creator Update (2017年) を適用している必要があります。
その後は Windows Subsystem for Linux (WSL) を，もし有効でなけば有効にする必要があります。[参考ページ(上のほう)](https://qiita.com/fukuramikake/items/283b817c16725af79a28)

## Windows の設定

## Windows ストアからのダウンロードとインストール

[このページを参考にしました。](https://kledgeb.blogspot.com/2018/05/wsl-151-ubuntu-1804ubuntu-1804.html)

インストールするとユーザー名の設定に移行します。
管理者のパスワードは設定できない？とりあえず sudo コマンドが実行できるようになるそうです。[参考ページ](https://kledgeb.blogspot.com/2016/05/wsl-11-ubuntu.html)

## Linux (Ubuntu など) の設定

パッケージのインストールは，apt コマンドを通して行うようです。[参考ページ](http://www.atmarkit.co.jp/ait/articles/1806/15/news048.html)

とりあえず実行したいコマンド名がわかっていたら，タイプしてみるとヒントをくれます。たとえば，

> $ emacs 

>  The program 'emacs' can be found in the following packages:
> * emacs24
> * emacs24-nox
> * e3
> * emacs24-lucid
> * jove

> Try: sudo apt install <selected package>

などと表示され，どうすべきか教えてくれます。私（山崎)は，[こちらのおすすめ](https://www.yokoweb.net/2018/03/02/windows10-wsl-gcc-install/) に従って，開発ツール (gcc, make など) をインストールしてみました。

# X Window ソフトウェアのインストール

## VcXsrv のインストール

[https://sourceforge.net/projects/vcxsrv/](https://sourceforge.net/projects/vcxsrv/) からダウンロードしました。
クリックしてインストールしただけで行けたっぽいです。

## X window 動作の確認

> $ apt install x11-utils x11-apps

として，最低限のアプリケーションを入れました。
VcXsrv を Windows のスタートメニューから起動し，画面右下の X アイコンにカーソルを合わせると，設定すべきディスプレイ名
(HOSTNAME:0.0 など) が出てきます。これを WSL のシェル上で設定します。

> $ export DISPLAY=HOSTNAME:0.0

などです。これで xclock など立ち上げてみましょう。

注：これでうまくいかない場合，WSL がわで export DISPLAY=localhost:0.0 と設定するとうまくいくようです。

## Linux ホストにログインして root が立ち上がることを確認

まずホストにログインします。DISPLAY 変数がセットされていることを確かめてください。

> $ ssh -Y username@host.IP.Address

ログイン出来たら，そのリモートホストの GUI に使う X server (表示装置) は，お使いの Window マシンに設定されているはずです。そこで例えば

> $ xclock &

> $ root

などやってみましょう。ROOT の根っこの絵が表示されたら成功です。


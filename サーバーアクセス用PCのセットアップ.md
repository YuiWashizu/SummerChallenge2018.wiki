このページには，サーバーアクセス用に Windows10 マシンをセットアップする方法を書き留めます。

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

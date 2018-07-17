#可動ステージを動かすために、必要なソフトウエア
・pip（python2の場合：python2-pip.noarch、python3の場合：python34-pip.noarch）
・pyserial
・minicom
・screen

ステージの設定

(1) シリアルポートの確認
$ dmesg | grep /dev/tty*

＊permission errorが出る場合

(2) minicomまたはscreenで動作の確認
＜minicomの場合＞
$ minicom -s
で、「シリアルポートの設定」を選択
・シリアルデバイス：/dev/[(1)で調べたシリアルポート番号]
・ハードウエアフロー制御：いいえ
に設定し直し、名前をつけて新規保存→「minicomの終了」

$minicom [保存した名前]
でminicomが起動

>Q:
を入力して
>0,      0,K,K,Q
と返ってきたら、動作確認OK

(3) pyserialを使ったシリアル通信

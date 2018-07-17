#可動ステージを動かすために、必要なソフトウエア<br>
・pip（python2の場合：python2-pip.noarch、python3の場合：python34-pip.noarch）<br>
・pyserial<br>
・minicom<br>
・screen<br>

◆ソフトウエア検索<br>
>$ yum search [ソフトウエア名] 

◆インストール<br>
>$ yum install [ソフトウエア名]

ステージの設定<br>

(1) シリアルポートの確認
>$ dmesg | grep /dev/tty*

＊permission errorが出る場合

(2) minicomまたはscreenで動作の確認
＜minicomの場合＞
>$ minicom -s

で、「シリアルポートの設定」を選択<br>
・シリアルデバイス：/dev/[(1)で調べたシリアルポート番号]<br>
・ハードウエアフロー制御：いいえ<br>
に設定し直し、名前をつけて新規保存→「minicomの終了」<br>

>$minicom [保存した名前]

でminicomが起動<br>

`Q:`を入力して`0,      0,K,K,Q`と返ってきたら、動作確認OK

(3) pyserialを使ったシリアル通信

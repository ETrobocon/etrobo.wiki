# インストール時のトラブルシューティング
etrobo環境のインストール時に遭遇したトラブル事例を記載していきます。  
（他にも事例があればぜひお知らせください。インストール時の参考になれば幸いです。）

## Windows
### etroboパッケージのインストールが失敗する。

Mirosoftアカウントによるログインを行っており、%USERPROFILE%\Desktopが存在しない、%USERPROFILE%\OneDriveのように、OneDrive上に保存する設定となっている可能性があります。この場合、用意されているインストーラの修正が必要となります。

＞インストーラ（コピー元コマンド）を修正し、ローカルドライブ上の、存在するフォルダを指定します。  
  例：%USERPROFILE%\Desktop　→ %USERPROFILE%

以下[ETロボパッケージのインストール](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_win)より抜粋。
>※デスクトップの場所がWindows標準設定とは別の場所に設定されている場合、上記コマンドはエラーになります。   この時は、'%USERPROFILE%\Desktop' の部分をお使いのPCでのデスクトップの場所に書き換えてください。例えばデスクトップに何かファイルを作成し、右クリックから「プロパティ」でデスクトップの実際の場所を確認できます。



## macOS
### etroboパッケージのインストールが継続出来なくなってしまった。
インストーラの処理が何らかの要因で中断してしまった場合などに、結果としてインストーラが処理を継続できなくなってしまうことがあります。BeerHallの環境変数をクリアすることでBeerHallの設定から再開出来るかもしれません。

＞.bash_Profileを開き、BeerHallの環境変数を空白(`BEERHALL=""` )に書き換えます。

    # ---- this section was added by jtBeerHall ----
    export BEERHALL="/Users/(UserName)/BeerHall"
    # ----------------------------- jtBeerHall end -

## Linux
### Visual Studio Code にetrobo環境の設定が反映されません。
既にVSCode使用中で、etrobo環境を新たにインストールした場合うまく環境変数が反映されずに
コマンドが実行出来ないことがあります。設定を見直すことで改善するかもしれません。

＞VSCodeを開いた状態で、Code > Preferences > Setting へ移動します。

<img src="images/install_error/VScode_settings1.png" width="700">

注：画面はWindows版VSCodeです。

出現した検索窓に以下フレーズをそのままコピペすると、チェックボックスが現れると思います。  


<img src="images/install_error/VScode_settings2.png" width="700">　
注：画面はWindows版VSCodeです。

`terminal.integrated.inheritEnv`

表示されたチェックボックスのチェックを外し、VSCodeを終了してください。  
<img src="images/install_error/VScode_settings3.png">
注：画面はWindows版VSCodeです。


その後ターミナルから./startetroboを実行してください。

＞他の用途にVSCodeを使用していない（ETロボコン開発用）場合は、`~/.config/Code/User/settings.json` を削除することでも解消する可能性があります。※様々な設定が消えることになります。慎重に検討してください。

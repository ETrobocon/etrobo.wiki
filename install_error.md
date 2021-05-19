# インストール時のトラブルシューティング
etrobo環境のインストール時に遭遇したトラブル事例を記載していきます。  
（他にも事例があればぜひお知らせください。インストール時の参考になれば幸いです。）

- [Windows 10編](#windows)
    - [etroboパッケージのインストールが失敗する。](#etroboパッケージのインストールが失敗する。)
- [macOS編](#macos)
    - [etroboパッケージのインストールが継続出来なくなってしまった。](#etroboパッケージのインストールが継続出来なくなってしまった。)
    - [sample_c4（サンプルプログラム）の実行に失敗する。](#sample_c4（サンプルプログラム）の実行に失敗する。)
- [Linux編](#linux)
    - [VisualStudioCodeにetrobo環境の設定が反映されません。](#VisualStudioCodeにetrobo環境の設定が反映されません。)





## Windows
### <a id="etroboパッケージのインストールが失敗する。"></a>etroboパッケージのインストールが失敗する。

Mirosoftアカウントによるログインを行っており、%USERPROFILE%\Desktopが存在しない、%USERPROFILE%\OneDriveのように、OneDrive上に保存する設定となっている可能性があります。この場合、用意されているインストーラの修正が必要となります。

＞インストーラ（コピー元コマンド）を修正し、ローカルドライブ上の、存在するフォルダを指定します。  
  例：%USERPROFILE%\Desktop　→ %USERPROFILE%

以下[ETロボパッケージのインストール](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_win)より抜粋。
>※デスクトップの場所がWindows標準設定とは別の場所に設定されている場合、上記コマンドはエラーになります。   この時は、'%USERPROFILE%\Desktop' の部分をお使いのPCでのデスクトップの場所に書き換えてください。例えばデスクトップに何かファイルを作成し、右クリックから「プロパティ」でデスクトップの実際の場所を確認できます。

____

## macOS
### <a id="etroboパッケージのインストールが継続出来なくなってしまった。"></a>etroboパッケージのインストールが継続出来なくなってしまった。
インストーラの処理が何らかの要因で中断してしまった場合などに、結果としてインストーラが処理を継続できなくなってしまうことがあります。BeerHallの環境変数をクリアすることでBeerHallの設定から再開出来るかもしれません。

＞.bash_Profileを開き、BeerHallの環境変数を空白(`BEERHALL=""` )に書き換えます。

    # ---- this section was added by jtBeerHall ----
    export BEERHALL="/Users/(UserName)/BeerHall"
    # ----------------------------- jtBeerHall end -

###  <a id="sample_c4（サンプルプログラム）の実行に失敗する。"></a>sample_c4（サンプルプログラム）の実行に失敗する。
- インストール済みの環境（Homebrew、BeerHall）が古い場合など、etrobo環境の想定と異なっている場合、`make sample`コマンドが正常に実行できないことがあります。
以下の操作を実施し、環境の更新を試してください。

  - etrobo環境を起動し、 `update` する。
  - etrobo環境を閉じる
  - ターミナルを開く
  - `./startetrobo_mac.command update BeerHall` を実行する
  - ターミナルを閉じ、etrobo環境を起動する
  - `update`する
  - etrobo環境を閉じる


- 上記手順を実行済み、または `bash: update: コマンドが見つかりません`という様なエラーが出ている場合は、etrobo環境の設定情報がVisual Studio Codeに反映出来ていない可能性があります。以下を確認してください。

  - デスクトップ上の `Start ETrobo.command` をダブルクリックして起動していますか？
  - 他の作業で既にVisual Studio Codeを実行していませんか？

  いずれか該当する項目があれば、起動中のVisual Studio Codeを`command+Q`で終了させてからデスクトップ上のStart ETrobo.commandを実行(ダブルクリック)してください。
____

## Linux
### <a id="VisualStudioCodeにetrobo環境の設定が反映されません。"></a>VisualStudioCodeにetrobo環境の設定が反映されません。
既にVSCode使用中で、etrobo環境を新たにインストールした場合うまく環境変数が反映されずに
コマンドが実行出来ないことがあります。設定を見直すことで改善するかもしれません。

＞VSCodeを開いた状態で、Code > Preferences > Setting へ移動します。

出現した検索窓に以下フレーズをそのままコピペすると、チェックボックスが現れると思います。  


`terminal.integrated.inheritEnv`

表示されたチェックボックスのチェックを外し、VSCodeを終了してください。  
その後ターミナルから./startetroboを実行してください。

＞他の用途にVSCodeを使用していない（ETロボコン開発用）場合は、`~/.config/Code/User/settings.json` を削除することでも解消する可能性があります。※様々な設定が消えることになります。慎重に検討してください。

____

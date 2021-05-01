# Q&A

## etrobo環境のインストール

### 昨年度環境からアップデートしたのですが、mrubyが使えません

昨年度のetrobo環境からアップデートする場合、以下の手順でetrobo環境コア周りのアップデートが必要です：
- etrobo環境を起動し、`update`する。FATAL ERRORが出るはず。
- etrobo環境を閉じる
- Ubuntuターミナル(Win)・ターミナル(Mac)・端末(Linux/ChromeOS)を開く
- Win/Linuxの場合、`./startetrobo update`を実行する。Macの場合、`./startetrobo_mac.command update BeerHall`を実行する
- ターミナル/端末を閉じ、etrobo環境を起動する
- `update`する
- etrobo環境を閉じる
- Linux(Ubuntu)の場合、OSを再起動する

## etrobo環境の利用

### 参加者向けシミュレータをインストールしたのですが、外部デモ用途に元のサンプルコースのシミュレータを使いたいです

`update sim public`で、サイボウズアカウントを空エンター2回でスキップすると公開版シミュレータに変更できます。参加者向けに戻す場合は`update sim`してください。

## ビルド＆実行

### 単にアプリを実行したいのですが、オートスタートする競技モードで走行してしまいます

- `sim`でシミュレータを単体起動します
- 必要に応じて走行体位置を手動で変更します
- `make skiphrp3 app=プロジェクト名 sim start`でビルド＆実行します
    - 一度プロジェクト名を指定してビルドした後は、次回以降プロジェクト名の指定を省略できます
- ビルド済みのアプリは`sim only launch`で実行可能です 

### 今年度のスタート位置ではなく、昨年度のクラスとスタート位置に戻されてしまいます

- `sim`を単体起動して今年度参加クラスを選択し、`TOOL`→`環境`からL/Rコース初期位置の右側にある`初期設定`ボタンを押します
- スタート位置を微調整する場合は値を変更し、シミュレータを閉じます
- `sim import launch`で一度走らせると、設定ファイルを今年度クラスのスタート位置で初期化できます。

### `ASSERTION FAILED:../src/device/peripheral/vdev/vdev_udp.c:device_init_vdev_udp:106:err == STD_E_OK`というエラーメッセージが出てアプリが起動しません

- まず、`sim stop apps`、続いて`asp deep stop`を実行します。その後にアプリが起動するか試してください。
- 起動しない場合、PCを再起動して試してください。
- それでも起動しない場合は、まず`make sample`が動作するか試してみてください。動作しない場合はetrobo環境のインストールに失敗しています。

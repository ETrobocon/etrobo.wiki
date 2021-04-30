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
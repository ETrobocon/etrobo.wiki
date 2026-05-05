# Proxy環境下でのセットアップ　（Windows版)  (2021.05.22)

**この作業が必要なのは、何らかの事情でWSL1にて動作をさせている方のみです。**

**WSL2ではWindows側のプロキシをそのまま利用して動作しますので、WSL上での設定は不要です。**

Windows(WSL) は Start ETrobo.cmd 内で wsl コマンドを直接起動しているため、  
プロキシ用環境変数が反映されません。そのため wget, git は個別にプロキシの設定が必要です。

> **注意:** 社内ネットワークなどでアクセス先に制限がある場合は、以下のドメインをネットワーク管理者に伝え、ホワイトリスト登録を依頼してください。
> - https://github.com/ETrobocon/etrobo/blob/master/proxy-whitelist-domains.txt

## 1.Ubuntu(WSL) の apt, git, wget, gem コマンド及び ~/.profile ファイルにProxy 用の設定を行う。
### [apt]
/etc/apt/apt.conf に以下を記述する。
```
Acquire::http::Proxy "http://proxy_server:port";
Acquire::https::Proxy "http://proxy_server:port";
```
### [git]
以下のコマンドを実行する。
```
$git config --global http.proxy http://proxy_server:port
$git config --global https.proxy http://proxy_server:port
```
### [wget]
~/.wgetrc に以下を記述する。
```
http_proxy=http://proxy_server:port/
https_proxy=http://proxy_server:port/
```

### [gem] (shellのインストール)
以下のコマンドを実行する。
```
$gem install shell -p  http://proxy_server:port
```
参考：まくまくRubyノート＞[プロキシ経由でgemコマンドを利用する](https://maku77.github.io/ruby/gem/gem-with-proxy.html)

### [~/.profile]
~/.profile に以下を記述する。
```
export HTTP_PROXY=http://proxy_server:port/
export HTTPS_PROXY=http://proxy_server:port/
```
定義した環境変数を子プロセスに継承させ、参照出来るようにするためには、`export`が必要です。

`proxy_server`, `port` は組織で指定されたものを記述する。  

#### 環境変数`http_proxy`にプロキシ設定が済んでいる場合、コマンド実行時は指定不要。
`gem`コマンド例
```
$gem install shell
```
または、特権ユーザーで実行。（`-E`オプションを忘れずに。）
```
$sudo -E gem install shell
```



## 2.Start ETrobo.cmd を起動する。
Start ETrobo.cmdについては、[こちら](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_win)をご覧ください。  

- __注1.__ WSLのホームに空の startetrobo ファイルがある場合は，消してからStart ETrobo.cmd を再度実行します。  
- __注2.__ セットアップの途中で etrobocon.cybozu.com のユーザ名，パスワードの入力を求められたら Enter だけで進めてください。  
(ETロボコンシミュレータ2021 Ver.4.47-publicがインストールされます。)  

`Install etrobo Environment: finish` と表示され、VSCodeが起動したら、シミュレータのアップデートを実行する。  
( セットアップ完了後 VScode内では環境変数が有効になるので cli-kintone が使用可能になります。)


## 3.最新版シミュレータのインストール
セットアップ完了時に起動している VSCode でターミナルを開いて以下のコマンドを実行する。
```
~/etrobo$ update sim
```
途中、以下のようにメッセージが表示されたらetrobocon.cybozu.com の`ユーザ名`，`パスワード`を入力する。
```
Download etrobosim2020_X.Y_win.tar.gz from cybozu kintone app
Log in to etrobocon.cybozu.com ... or hit ENTER key simply if you don't have such account
UserName: ユーザ名
Password: パスワード(※表示されません)
```

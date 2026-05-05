# Proxy環境下でのセットアップ　（Linux版:Ubuntu 18.04 LTS)

> **注意:** 社内ネットワークなどでアクセス先に制限がある場合は、以下のドメインをネットワーク管理者に伝え、ホワイトリスト登録を依頼してください。
> - https://github.com/ETrobocon/etrobo/blob/master/proxy-whitelist-domains.txt

## 1.システムの設定－ネットワークでプロキシの設定を行う。
![](images/sim_linux/network_proxy_settings.png)
環境変数(http_proxy, https_proxy, HTTP_PROXY, HTTPS_PROXY)がセットされます。

(上記の代わりに，~/.bash_profile でプロキシの環境変数を設定することも可能です。)

## 2.apt.confにProxy 用の設定を行う。
### [/etc/apt/apt.conf]
/etc/apt/apt.conf に以下を記述する。

```
Acquire::http::Proxy "http://proxy_server:port";
Acquire::https::Proxy "http://proxy_server:port";
```
`proxy_server`, `port` は組織で指定されたものを記述する。  

## 3.ターミナルからコマンド を実行する。
実行するコマンドについては、[こちら](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_linux)をご覧ください。  

- __注.__ セットアップの途中で、以下のようなメッセージが表示されたら  
etrobocon.cybozu.com の`ユーザ名`，`パスワード`を入力することで、  
最新のシミュレータのインストールが可能です。

```
Download etrobosim2020_X.Y_linux.tar.gz from cybozu kintone app
Log in to etrobocon.cybozu.com ... or hit ENTER key simply if you don't have such account
UserName: ユーザ名
Password: パスワード(※表示されません)
```

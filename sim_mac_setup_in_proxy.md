# Proxy環境下でのセットアップ　（macOS版:Catalina 10.15.6)

> **注意:** 社内ネットワークなどでアクセス先に制限がある場合は、以下のドメインをネットワーク管理者に伝え、ホワイトリスト登録を依頼してください。
> - https://github.com/ETrobocon/etrobo/blob/master/proxy-whitelist-domains.txt

## 1.~/.zprofile ファイルにProxy 用の設定を行う。
### [~/.zprofile]
~/.zprofile に以下を記述する。__注1)__
```
export http_proxy=http://proxy_server:port/
export HTTP_PROXY=http://proxy_server:port/
export https_proxy=http://proxy_server:port/
export HTTPS_PROXY=http://proxy_server:port/
```
`proxy_server`, `port` は組織で指定されたものを記述する。  

- __注1)__ macOSの場合，.zprofile などでプロキシ用環境変数をセットしておけば  
BeerHall 環境内でも有効なので個別の設定は不要となります。


## 2.Start ETrobo.command を起動する。
Start ETrobo.commandについては、[こちら](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_mac)をご覧ください。  

- __注2.__ セットアップの途中で、以下のようなメッセージが表示されたら  
etrobocon.cybozu.com の`ユーザ名`，`パスワード`を入力することで、  
最新のシミュレータのインストールが可能です。

```
Download etrobosim2020_X.Y_mac.tar.gz from cybozu kintone app
Log in to etrobocon.cybozu.com ... or hit ENTER key simply if you don't have such account
UserName: ユーザ名
Password: パスワード(※表示されません)
```

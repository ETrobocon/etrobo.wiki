### Mac

[etroboパッケージインストール前の動作環境構築手順](https://github.com/ETrobocon/etrobo/wiki/sim_mac)で準備します。

***

`Finder`の`アプリケーション`から`ユーティリティ`の中にある`ターミナル`を開き、以下のコマンドをコピー＆ペーストして実行してください。

**シミュレータを利用する方はこちら：**
```
cd Desktop; echo 'name=startetrobo_mac.command; if [ ! -f $name ]; then curl -O https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/$name; chmod +x ~/$name; fi; ~/$name' > "Start ETrobo.command"; chmod +x "Start ETrobo.command"

```

***

SPIKE-RTのみを利用する場合は、以下のコマンドをコピー＆ペーストして実行してください。

**SPIKE-RTのみを利用する方はこちら：**
```
cd Desktop; echo 'name=startetrobo_mac.command; if [ ! -f $name ]; then curl -O https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/$name; chmod +x ~/$name; fi; ~/$name SPIKE-RT' > "Start ETrobo SPIKE-RT.command"; chmod +x "Start ETrobo SPIKE-RT.command"

```

***

デスクトップに`Start ETrobo.command`または`Start ETrobo SPIKE-RT.command`が作成されるので、それをダブルクリックすると、インストールを開始します。
所要時間は1時間程度です。

インストール中、`Password:`と入力を求めれた際には、Macのログインパスワードを入力してください。
ただし、cybozuの`UserName`と`Password`の組を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、同じく`Start ETrobo.command`をダブルクリックすることによってetrobo環境を起動できます。


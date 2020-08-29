## etroboパッケージのインストール

各プラットフォームとも、インストールにはsudoers権限が必要です。インストール中にパスワードを聞かれましたら、ログインパスワードを入力してください。

### Windows

[etroboパッケージインストール前の動作環境構築手順](https://github.com/ETrobocon/etrobo/wiki/sim_win)で準備します。

`Windows`+`R`キーに続いて`cmd`と入力するなどしてコマンドプロンプトを開き、以下のコマンドをコピー＆ペーストして実行してください。

```
cd /d "%USERPROFILE%\Desktop" & echo wsl if [ ! -f ~/startetrobo ]; then wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; fi; ~/startetrobo > "Start ETrobo.cmd"
```

デスクトップに`Start ETrobo.cmd`が作成されるので、それをダブルクリックすると、インストールを開始します。
所要時間は10分程度です。

インストール中、`[sudo] password ～ :`と入力を求めれますが、そこにはUbuntuのログインパスワードを入力してください。
cybozuの`UserName`と`Password`を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、同じく`Start ETrobo.cmd`をダブルクリックすることによってetrobo環境を起動できます。

>**非推奨：WSLの動作に不具合がある場合**
>
>上記はWSL上のホームディレクトリにインストーラーが作成されます。ただし、一部のWSL環境では、WSLからWindows実行ファイルを起動できないトラブルが報告されています。
その症状が出た方は以下のコマンドを採用してください。
>
>```
>cd /d "%USERPROFILE%\Desktop" & echo cd %userprofile%^&wsl if [ ! -f ./startetrobo ]; then wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ./startetrobo; fi; ./startetrobo > "Start ETrobo.cmd"
>```
>ただし、この環境では以下のような制約があります：
>- Athrill仮想Bluetoothを利用できません
>- 今後実装されるシミュレータのコントロールやサーバへの接続など、ネットワークを用いた機能は利用できません

### Mac

[etroboパッケージインストール前の動作環境構築手順](https://github.com/ETrobocon/etrobo/wiki/sim_mac)で準備します。

`Finder`の`アプリケーション`から`ユーティリティ`の中にある`ターミナル`を開き、以下のコマンドをコピー＆ペーストして実行してください。

```
cd Desktop; echo 'name=startetrobo_mac.command; if [ ! -f $name ]; then curl -O https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/$name; chmod +x ~/$name; fi; ~/$name' > "Start ETrobo.command"; chmod +x "Start ETrobo.command"

```
デスクトップに`Start ETrobo.command`が作成されるので、それをダブルクリックすると、インストールを開始します。
所要時間は1時間程度です。

インストール中、`Password:`と入力を求めれた際には、Macのログインパスワードを入力してください。
ただし、cybozuの`UserName`と`Password`の組を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、同じく`Start ETrobo.command`をダブルクリックすることによってetrobo環境を起動できます。

### Linux

まず、VSCodeがインストールされている必要があります。

その後、`Ctrl`+`Alt`+`T`キーでターミナルを開き、以下のコマンドをコピペして実行してください。

```
wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; ~/startetrobo

```

ターミナル上でインストールが開始されます。
所要時間は10分程度です。

インストール中、`[sudo] password ～ :`と入力を求めれますが、そこにはLinuxのログインパスワードを入力してください。
cybozuの`UserName`と`Password`を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、ターミナルから`./startetrobo`でetrobo環境を起動できます。

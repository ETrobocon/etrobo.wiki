### Linux

まず、VSCodeがインストールされている必要があります。

***

その後、`Ctrl`+`Alt`+`T`キーでターミナルを開き、以下のコマンドをコピペして実行してください。

**シミュレータを利用する方はこちら：**
```
wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; ~/startetrobo

```

***

ARM64プラットフォームのChromebookやRaspberyPiなど、SPIKE-RTのみを利用する場合は、以下のコマンドをコピー＆ペーストして実行してください。

**SPIKE-RTのみを利用する方はこちら：**
```
wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; ~/startetrobo SPIKE-RT

```

***

ターミナル上でインストールが開始されます。
所要時間は10分程度です。

インストール中、`[sudo] password ～ :`と入力を求めれますが、そこにはLinuxのログインパスワードを入力してください。
cybozuの`UserName`と`Password`を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、ターミナルから`./startetrobo`でetrobo環境を起動できます。

## etroboパッケージのインストール

各プラットフォームとも、インストールにはsudoers権限が必要です。インストール中にパスワードを聞かれましたら、ログインパスワードを入力してください。

### Windows

[etroboパッケージインストール前の動作環境構築手順](https://github.com/ETrobocon/etrobo/wiki/sim_win)で準備します。

`Windows`+`R`キーに続いて`cmd`と入力するなどしてコマンドプロンプトを開き、以下のコマンドをコピー＆ペーストして実行してください。

```
cd /d "%USERPROFILE%\Desktop" & echo wsl if [ ! -f ~/startetrobo ]; then wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; fi; ~/startetrobo > "Start ETrobo.cmd"
```

>※デスクトップの場所がWindows標準設定とは別の場所に設定されている場合、上記コマンドはエラーになります。この時は、 `%USERPROFILE%\Desktop` の部分をお使いのPCでのデスクトップの場所に書き換えてください。例えばデスクトップに何かファイルを作成し、右クリックから「プロパティ」でデスクトップの実際の場所を確認できます。

デスクトップに`Start ETrobo.cmd`が作成されるので、それをダブルクリックすると、インストールを開始します。
所要時間は10分程度です。(※ご利用の通信環境に左右されます。)


>※カスペルスキー等、アンチウイルスソフトによっては上記コマンドの実行に失敗します。この場合、Ubuntuターミナルから `rm startetrobo` を実行し、アンチウイルスソフトを一時的に無効にしてから実行してください。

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

#### 詳細な手順（図入り）
上記で記載した手順を図入りで記載します。

#### 1. 下記のコマンドをコピー（マウスで全選択（またはトリプル左クリック）してから右クリックメニューでコピー（またはCtrl-C））します。
```
cd /d "%USERPROFILE%\Desktop" & echo wsl if [ ! -f ~/startetrobo ]; then wget https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; fi; ~/startetrobo > "Start ETrobo.cmd"
```
<img src="images/sim_win/etrobo_env_inst01.png" width="700">

#### 2. `Windows`+`R`キーに続いて`cmd`と入力するなどしてコマンドプロンプトを起動します。
<img src="images/sim_win/etrobo_env_inst02.png" width="800">

#### 3. 1.でコピーしたコマンドをコマンドプロンプトに貼り付け（「メニューバーで右クリック⇒編集⇒貼り付け」、またはCtrl-V）ます。
<img src="images/sim_win/etrobo_env_inst03.png" width="800">

#### 4. Enterキーを押下して、コマンドを実行すると、デスクトップに`Start Etrobo.cmd`が出来ます。`Start Etrobo.cmd`が出来たらコマンドプロンプトは閉じて（exitと入力してEnterキーを押すか、コマンドプロンプト右上の×ボタンを押す）ください。
<img src="images/sim_win/etrobo_env_inst04.png" width="800">

#### 5. デスクトップ上の`Start Etrobo.cmd`をダブルクリックして起動します。
<img src="images/sim_win/etrobo_env_inst05.png" width="800">

#### 6. `[sudo] password ～ :` にUbuntuのインストール時に設定したパスワードを入力し、しばらく待ちます。
<img src="images/sim_win/etrobo_env_inst06.png" width="700">

#### 7. ETロボコンシミュレータをインストールする際、UserName,Passwordが聞かれますので、参加者の方はチームに配布された情報を入力してください。
<img src="images/sim_win/etrobo_env_inst07.png" width="700">

#### 8. 後で更新する場合や、お試しの場合は空のまま、Enterキーを押下して処理を継続してください。
<img src="images/sim_win/etrobo_env_inst08.png" width="700">

#### 9. しばらく待つと`Install etrobo Environment: finish` と表示され、VSCodeが起動します。

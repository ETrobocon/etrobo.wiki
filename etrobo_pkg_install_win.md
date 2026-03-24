## etroboパッケージのインストール

各プラットフォームとも、インストールにはsudoers権限が必要です。インストール中にパスワードを聞かれましたら、ログインパスワードを入力してください。

### Windows

[etroboパッケージインストール前の動作環境構築手順](https://github.com/ETrobocon/etrobo/wiki/sim_win)で準備します。

***

`Windows`+`R`キーに続いて`powershell`と入力するなどしてWindows PowerShellを開き、以下のコマンドをコピー＆ペーストして実行してください。

**シミュレータを利用する方はこちら：**
```
$desktop=[Environment]::GetFolderPath('Desktop'); cd "$desktop"; Write-Output 'wsl --cd ~ bash -c "if [ ! -f ~/startetrobo ] || [ $(wc -c ~/startetrobo 2>&1 | sed -E "s/^([0-9]*).*$/\1/") -eq 0 ]; then wget --no-check-certificate https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; fi; ~/startetrobo"' | Out-File "Start ETrobo.cmd" -Encoding ascii
```

***

ARM版Windowsなど、SPIKE-RTのみを利用する場合は、以下のコマンドをコピー＆ペーストして実行してください。

**SPIKE-RTのみを利用する方はこちら：**
```
$desktop=[Environment]::GetFolderPath('Desktop'); cd "$desktop"; Write-Output 'wsl --cd ~ bash -c "if [ ! -f ~/startetrobo ] || [ $(wc -c ~/startetrobo 2>&1 | sed -E "s/^([0-9]*).*$/\1/") -eq 0 ]; then wget --no-check-certificate https://raw.githubusercontent.com/ETrobocon/etrobo/master/scripts/startetrobo -O ~/startetrobo; chmod +x ~/startetrobo; fi; ~/startetrobo SPIKE-RT"' | Out-File "Start ETrobo SPIKE-RT.cmd" -Encoding ascii
```

***

デスクトップに`Start ETrobo.cmd`または`Start ETrobo SPIKE-RT.cmd`が作成されるので、それをダブルクリックすると、インストールを開始します。
所要時間は10分程度です。(※ご利用の通信環境に左右されます。)


>※セキュリティソフトによっては上記コマンドの実行に失敗します。この場合、セキュリティソフトを一時的に無効にしてから実行してください。

インストール中、`[sudo] password ～ :`と入力を求めれますが、そこにはUbuntuのログインパスワードを入力してください。
cybozuの`UserName`と`Password`を求められた際には、ETロボコン参加者の方は参加者専用ページのユーザ名とパスワードを、参加者以外の方は両方空エンターで入力してください。

インストールが完了すると、自動的にetrobo環境を備えたVSCodeが起動します。

インストール後は、同じく`Start ETrobo.cmd`または`Start ETrobo SPIKE-RT.cmd`をダブルクリックすることによってetrobo環境を起動できます。


### 操作手順（イメージ図有り）
上記で記載した手順を図入りで以下に示します。

#### 1. コマンド右のコピーボタンでコピーします。
<img src="images/sim_win/etrobo_env_inst11.png" width="700">

#### 2. Windowsスタートボタンを右クリックして、「ターミナル」または「Windows Powershell」の(管理者)じゃない方を選択します。
<img src="images/sim_win/Ubuntu-setup2024-10.png" width="400">

#### 3. 1.でコピーしたコマンドをPowerShellに貼り付け（「メニューバーで右クリック⇒編集⇒貼り付け」、またはCtrl-V）ます。
#### 4. Enterキーを押下して、コマンドを実行すると、デスクトップに`Start Etrobo.cmd`が出来ます。`Start Etrobo.cmd`が出来たらPowerShellは閉じて（exitと入力してEnterキーを押すか、Windows PowerShell右上の×ボタンを押す）ください。
<img src="images/sim_win/etrobo_env_inst12.png" width="600">

#### 5. デスクトップ上の`Start Etrobo.cmd`をダブルクリックして起動します。
自宅など、安定してネットに接続でき、変なプロキシが挟まれていない環境で実行することが望ましいです。
<img src="images/sim_win/etrobo_env_inst13.png" width="600">

#### 6. `[sudo] password ～ :` にUbuntuのインストール時に設定したパスワードを入力し、しばらく待ちます。  
（10～30分程度、通信環境次第です。）  
<img src="images/sim_win/etrobo_env_inst14.png" width="600">

#### 7. ETロボコンシミュレータをインストールする際、UserName,Passwordが聞かれますので、参加者の方はチームに配布された情報を入力してください。
<img src="images/sim_win/etrobo_env_inst15.png" width="600">

#### 8. 後で更新する場合や、お試しの場合は空のまま、Enterキーを押下して処理を継続してください。
<img src="images/sim_win/etrobo_env_inst16.png" width="600">

#### 9. しばらく待ち`Install etrobo Environment: finish` と表示されればインストールは完了しています。  
wsl.localhostへの許可を求められた場合は、「永続的に許可する」にチェックを入れて「許可」を押してください。
<img src="images/sim_win/etrobo_env_inst17-2.png" width="500">

#### 10. VSCodeが起動した際にフォルダーの作成者を信頼するか確認してきたら、「親フォルダーすべてのファイル」のチェックボックスをチェックして「はい、～」ボタンを押します。  
「Gitが見つかりません。」は今は無視して構いません。×ボタンをクリックして閉じます。  
<img src="images/sim_win/etrobo_env_inst18-2.png" width="300">
<img src="images/sim_win/etrobo_env_inst18-1.png" width="300">

#### 11. 最左下部のリモートボタンを押すと、上部に一覧が開きますので、「WSL」を選択します。  
WSL拡張機能が自動的に
インストールされ、ウィンドウが開きなおされ、WSLサーバーのインストールが行われます。
<img src="images/sim_win/etrobo_env_inst19-2.png" width="300">
<img src="images/sim_win/etrobo_env_inst19-1.png" width="300">

#### 12. フォルダーの作成者を信頼するか確認してきたら、  
「親フォルダーすべてのファイル」のチェックボックスをチェックして「はい、～」ボタンを押します。  
<img src="images/sim_win/etrobo_env_inst20.png" width="300">

#### 13. ウィンドウ左下に青背景で「WSL:Ubuntu」などと表示されていたら次に進みます。  
[Ctrl]+[@]キーを押してターミナルペインを開いてください。  
「etrobo environment: ～」と共にUbuntuのプロンプトが出ていれば、セットアップ完了です。
<img src="images/sim_win/etrobo_env_inst21.png" width="300">  

#### 14. シミュレータの動作確認  
「make sample」を実行するとETロボコンシミュレータの動作を確認できます。  
<img src="images/sim_win/etrobo_env_inst22-1.png" width="500">  
Windowsセキュリティのダイアログでは
「表示を増やす」をしてから全てにチェックを入れ、「許可」ボタンを押してください。  
<img src="images/sim_win/etrobo_env_inst22-2.png" width="300">
<img src="images/sim_win/etrobo_env_inst22-3.png" width="300">  
※環境によっては「ドメインネットワーク」は表示されないこともあります。

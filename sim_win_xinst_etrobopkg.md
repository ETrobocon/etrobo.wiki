# etroboパッケージ（EV3RT/HRP3・Athrill/ASP3開発環境）のインストール

（※[こちら](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_win)にも記載があります。）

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

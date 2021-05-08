# etroboパッケージインストール前の動作環境構築手順（Windows 10）

下記の手順に従って下さい。（※最新のパッケージでは Ubuntu 20.04 LTS に対応しています。18.04 LTSでも動作する可能性はありますが対応外です。）

1. [WSL（Windows Subsystem for Linux）+ Ubuntu のインストール](#wslwindows-subsystem-for-linuxのインストール)
1. [Ubuntuターミナルの起動とディレクトリ構造](#ubuntuターミナルの起動とディレクトリ構造)
1. [Visual Studio Codeのインストール](#visual-studio-codeのインストール)
1. [Visual Studio CodeでWSLを利用する](#visual-studio-codeでwslを利用する)
1. [etroboパッケージ（EV3RT/HRP3・Athrill/ASP3開発環境）のインストール](#etroboパッケージev3rthrp3athrillasp3開発環境のインストール)

## WSL（Windows Subsystem for Linux）のインストール
　etrobo環境を動作させるためには、WSL（Windows Subsystem for Linux）のインストールが必要です。一般的にWSLと言われるものには、「WSL（またはWSL1）」と「WSL2」の2種類があり、「設定」→「アプリ」→「アプリと機能」→「プログラムと機能」→「Windows の機能の有効化または無効化」での表示ベースでは

- WSL1 … Windows Subsystem for Linux
- WSL2 … Virtual Machine Platform（仮想マシンプラットフォーム）

に相当します。ETロボコンシミュレータ環境は現状WSL2上で動作しませんので、WSL1がインストールされている必要があります（インストール後にWSL2からWSL1へ切り替えることも可能です）。

※インストールには管理者権限が必要です。自分に管理権限のないPCにインストールする際には、必ず管理者と相談してください。

インストールには、GUIで手作業で操作する方法とPowerShellを使う方法の以下の２つがあります。いずれか作業しやすい方法で作業して下さい。

1.  [WSL＋Ubuntuのインストール（GUI操作によるセットアップ）](#wslubuntuのインストールgui操作によるセットアップ)
1.  [WSL＋Ubuntuのインストール（PowerShellによるセットアップ）](#wslubuntuのインストールpowershellによるセットアップ)

### WSL＋Ubuntuのインストール（GUI操作によるセットアップ）
既にセットアップされている方は不要です。なお、Ubuntuは20.04 LTSで動作確認しています（過去に18.04をインストールしている場合は動作する可能性がありますので、まずはetrobo環境のインストールをお試し下さい）。

#### １）WSL1のセットアップ
Windows10 version1709(Fall Creatrs Update)以降が必要です。

##### 1. [スタート]メニューから、[設定]をクリックします。

<img src="images/sim_win/sim_win_ubt2004_01.png" width="700">

##### 2. [設定]から、[アプリ]をクリックします。

<img src="images/sim_win/sim_win_ubt2004_02.png" width="700">

##### 3. [アプリと機能]を下方にスクロールして[プログラムと機能]をクリックします。

<img src="images/sim_win/sim_win_ubt2004_03.png" width="700">

##### 4. [プログラムと機能]の左側、[Windowsの機能の有効化または無効化]をクリックします。
<img src="images/sim_win/sim_win_ubt2004_04.png" width="700">

##### 5. [Windowsの機能]から、[Linux用Windowsサブシステム]([Windows Subsystem for Linux])にチェックを入れてOKをクリックします。
<img src="images/sim_win/sim_win_ubt2004_05.png" width="700">

##### 6. OKをクリックしたら、下記画面が表示されるまで少し待ちます。表示されたら指示通り[今すぐ再起動]をクリックして、Windowsを再起動します。
<img src="images/sim_win/wsl_setup6.png" width="500">

##### 以上で、WSL1のセットアップは終了です。

#### ２）Ubuntuのインストール
Microsoft StoreからUbuntu 20.04 LTSをインストールします。
##### 1. タスクバーから、[Microsoft Store]アプリアイコンをクリックします。
※Microsoft Storeが使えない環境の場合は、後述の[PowerShellによるセットアップ](#wslubuntuのインストールpowershellによるセットアップ)で紹介しているサイトを参照してください。

<img src="images/sim_win/sim_win_ubt2004_06.png" width="700">

##### 2. 起動したストアアプリで[検索]をクリックし、検索欄に「ubuntu」と入力し、表示される候補一覧から「Ubuntu 20.04 LST」を選択します（Ubuntu 18.04 LTS ではありません。）。
<img src="images/sim_win/sim_win_ubt2004_07.png" width="700">

##### 3. [入手]をクリックしてインストールします。
サインインしなくても操作を続けることが出来ます。（※複数デバイスにインストールする場合など、必要に応じてMicrosoftアカウントへのサインインを行ってください。）

<img src="images/sim_win/sim_win_ubt2004_08.png" width="700">

<img src="images/sim_win/sim_win_ubt2004_09.png" width="700">

##### 5. ダウンロードが始まるので、完了までしばらく待ちます。
<img src="images/sim_win/sim_win_ubt2004_10.png" width="700">

##### 6. インストール済みになったら、[起動]をクリックし、Ubuntuのセットアップを続けます。（※キャプチャ画面は古い18.04版のものとなっています）
<img src="images/sim_win/Ubuntu_inst6.png" width="600">

##### 7. Ubuntuが起動するとターミナル画面が表示され、インストールが続けられます。
<img src="images/sim_win/Ubuntu_inst7.png" width="700">

##### 8. Ubuntuを使用するユーザ名とパスワードを設定します。
<img src="images/sim_win/Ubuntu_inst8.png" width="700">

##### 以上で、Ubuntu 20.04 LTSをWSLで使用する準備は終了です。

### WSL＋Ubuntuのインストール（PowerShellによるセットアップ）
　開発用PCにインストールされているOSが「Windows 10 Enterprise LTSC」の場合、Microsoft Storeアプリを利用したUbuntuのインストールができませんので、下記サイトの手順に従ってセットアップを行ってください（Microsoft Storeが使える方も、こちらの手法の方が楽かもしれません）。

@serlys 「[Windows Subsystem for LinuxでUbuntu](https://qiita.com/serlys/items/30f1b43deba257033342)」 2020/05/02閲覧

※「[Ubuntu 18.04ストアアプリのインストール](https://qiita.com/serlys/items/30f1b43deba257033342#ubuntu-1804%E3%82%B9%E3%83%88%E3%82%A2%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)」項の1行目のコマンドを実行すると、約220MBのファイル「Ubuntu.appx」をホームディレクトリ（C:\Users\ユーザ名）にダウンロードしますが、インストール完了後は削除してかまいません。また、複数台にインストールする場合は、このファイルをコピーしておき、2行目だけ実行すると時間短縮になります。

※「[Ubuntuの初期設定](https://qiita.com/serlys/items/30f1b43deba257033342#ubuntu%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)」項「Ubuntuのターミナルを立ち上げて」は、Windowsスタートボタンから「Ubuntu 18.04」の選択を意味しています。

※「[APTパッケージアーカイブを国内サイトに変更](https://qiita.com/serlys/items/30f1b43deba257033342#apt%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%82%A2%E3%83%BC%E3%82%AB%E3%82%A4%E3%83%96%E3%82%92%E5%9B%BD%E5%86%85%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AB%E5%A4%89%E6%9B%B4)」項最後の「sudo apt upgrade」中に「Configuring libssl1.1:amd64」では「&lt;yes&gt;」を選択して進めると少しだけ楽です。

「更新が終了したら、一旦ターミナルを閉じて再度開き直す。」は、「exit」と入力してターミナルを閉じ、再度Windowsスタートボタンから「Ubuntu 18.04」の選択を意味しています。

## Ubuntuターミナルの起動とディレクトリ構造

　Windowsスタートボタンから起動したUbuntuのターミナルでは、Windowsファイルシステム上でのホームディレクトリの場所が「C:\Users\(Windowsユーザ名)\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs\home\(Linuxユーザ名)」になっています。いちいち辿りたい人はおそらくこの世にいません。

　Windowsコマンドプロンプト（またはPowerShell）から「wsl」または「bash」と入力することによってUbuntu上のシェルを起動することも可能です。この場合、カレントディレクトリはWindowsでのカレントディレクトリがそのまま引き継がれます。

　UbuntuからWindowsファイルシステムへのアクセスは「/mnt」を経由して行います。例えば「C:\」は「/mnt/c/」です。ただし、Linuxファイルシステム的なアクセス権の設定は無効になりますので注意してください。

## Visual Studio Codeのインストール

既にインストールされている場合は不要です。
インストールされていない方は、[こちら](https://code.visualstudio.com/)の`Download for Windows`ボタンを押してダウンロードし、起動したインストーラの指示に従ってください。

#### 1. [Download for Windows]をクリックし、インストーラをダウンロードします。
<img src="images/sim_win/VSCode_inst1m.png" width="700">

#### 2. ダウンロードが完了したら、インストーラを起動します。
<img src="images/sim_win/VSCode_inst2m.png" width="700">

#### 3. 使用許諾契約書の内容を確認してください。
<img src="images/sim_win/VSCode_inst3.png">

#### 4. 確認が終わったら、[同意する]にチェックを入れて次へをクリックします。
<img src="images/sim_win/VSCode_inst4m.png">

#### 5. インストール先を確認し、問題なければ次へをクリックします。※通常は初期値から変更する必要はありません。
<img src="images/sim_win/VSCode_inst5m.png">

#### 6. プログラムグループの場所を確認し、問題なければ次へをクリックします。※通常は初期値から変更する必要はありません。
<img src="images/sim_win/VSCode_inst6m.png">

#### 7. 追加タスクを選択し、問題なければ次へをクリックします。
<img src="images/sim_win/VSCode_inst7m.png">

#### 8. ここまでの設定を確認し、問題なければインストールをクリックします。
<img src="images/sim_win/VSCode_inst8m.png">

#### 9. インストールが開始され、状況が表示されますのでしばらく待ちます。
<img src="images/sim_win/VSCode_inst9.png">

#### 10. インストールが終了すると以下のように表示が変わりますので完了をクリックします。
<img src="images/sim_win/VSCode_inst10.png">

#### 11. 日本語環境設定
インストール直後は英語環境で起動しますので、`Ctrl`+`Shift`+`X`キーで「拡張機能」を開き、一番上の検索窓へ`Japanese`ぐらい入力すると、`Japanese Language Pack for Visual Studio Code`と表示されているっぽいものが一番上に表示されますので、その`Install`ボタンを押します。

#### 12. その他
`C/C++`など、お好みで必要な拡張機能をインストールしましょう。
このドキュメントの作成には、`Github Markdown Preview`と`Paste Image`を使用しています。GitHubのプライベートリポジトリでプロジェクト開発をする際に便利です。

## Visual Studio CodeでWSLを利用する

[[こちら|sim_win_wsl_vscode]]の手順に従ってください。

## etroboパッケージ（EV3RT/HRP3・Athrill/ASP3開発環境）のインストール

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

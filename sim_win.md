# etroboパッケージインストール前の動作環境構築手順（Windows 10）

　etrobo環境を動作させるためには、WSL（Windows Subsystem for Linux）のインストールが必要です。一般的にWSLと言われるものには、「WSL（またはWSL1）」と「WSL2」の2種類あり、「設定」→「アプリ」→「アプリと機能」→「プログラムと機能」→「Windows の機能の有効化または無効化」での表示ベースでは

- WSL1 … Windows Subsystem for Linux
- WSL2 … Virtual Machine Platform

に相当します。ETロボコンシミュレータ環境は現状WSL2上で動作しませんので、WSL(1)がインストールされている必要があります。

※インストールには管理者権限が必要です。自分に管理権限のないPCにインストールする際には、必ず管理者と相談してください。

## WSL＋Ubuntuのインストール
　既にセットアップされている方は不要です。なお、Ubuntuは18.04で動作確認しています（20.04での動作は、可能になり次第お知らせします）。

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
インストールされていない方は、[こちら](https://code.visualstudio.com/)の`Download for Windows`ボタンを押してダウンロードし、起動するインストーラの指示に従ってください。

インストール直後は英語環境で起動しますので、`Ctrl`+`Shift`+`X`キーで「拡張機能」を開き、一番上の検索窓へ`Japanese`ぐらい入力すると、`Japanese Language Pack for Visual Studio Code`と表示されているっぽいものが一番上に表示されますので、その`Install`ボタンを押します。

その他、`C/C++`など、お好みで必要な拡張機能をインストールしましょう。
このドキュメントの作成には、`Github Markdown Preview`と`Paste Image`を使用しています。GitHubのプライベートリポジトリでプロジェクト開発をする際に便利です。

## Visual Studio CodeでWSLを利用する

[[こちら|sim_win_wsl_vscode]]の手順に従ってください。

## EV3RT/HRP3・Athrill/ASP3開発環境のインストール

[こちら](https://github.com/ETrobocon/etrobo)をご覧ください。


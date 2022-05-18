# etroboパッケージインストール前の環境準備手順（Windows 10 / Windows11）

etrobo環境の[動作環境](https://github.com/ETrobocon/etrobo)をまずご確認ください。etroboパッケージのインストールコマンド実行前に以下の準備が必要となります。  
1. [WSL + Ubuntu のインストール](#1.WSL+Ubuntuのインストール)
1. [Visual Studio Codeのインストール](#2.VisualStudioCodeのインストール)
1. [Visual Studio CodeでWSLを利用する](#3.VisualStudioCodeでWSLを利用する)

## <a id="1.WSL+Ubuntuのインストール"></a>１. WSL + Ubuntuのインストール
Windows 10 バージョン 2004以降、およびWindows 11をお使いの方は、「Windows PowerShell (管理者)」または「Windowsターミナル(管理者)」から `wsl --install -d Ubuntu-20.04` コマンドを用いてWSL+Ubuntuをインストールしてください。公式マニュアルは[こちら](https://docs.microsoft.com/ja-jp/windows/wsl/install)です。

特にWindows 11では、以下の方法でインストールすると、動かないばかりか `WSL` コマンド自体が動かなくなる不具合が生じます。もしもこうなってしまった場合は、「Linux用Windowsサブシステム」を手動でアンインストールしてください。

**※2022年度の推奨環境は、WSL2 + Ubuntu20.04LTSです。**  
[[参考：2021年度までのWSLのインストールと準備手順 |sim_win_old]]

## <a id="2.VisualStudioCodeのインストール"></a>２. Visual Studio Codeのインストール
既にインストールされている場合は不要です。
インストールされていない方は、[こちら](https://code.visualstudio.com/)の`Download for Windows`ボタンを押してダウンロードし、起動したインストーラの指示に従ってください。  
[[参考：Visual Studio Code（旧版）のインストール手順 |sim_win_inst_vscode]]

## <a id="3.VisualStudioCodeでWSLを利用する"></a>３. Visual Studio CodeでWSLを利用する
Windows上にインストールしたVisual　Studio CodeからWSLを操作するために、Remote-WSL拡張機能をインストールしてください。
[[参考：VSCodeからWSL上のフォルダを開く |sim_win_wsl_vscode]]


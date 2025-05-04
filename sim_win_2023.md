# etroboパッケージインストール前の環境準備手順（Windows 10 / Windows11）

etrobo環境の[動作環境](https://github.com/ETrobocon/etrobo)をまずご確認ください。etroboパッケージのインストールコマンド実行前に以下の準備が必要となります。  
1. [WSL + Ubuntu のインストール](#1.WSL+Ubuntuのインストール)
1. [Visual Studio Codeのインストール](#2.VisualStudioCodeのインストール)
1. [Visual Studio CodeでWSLを利用する](#3.VisualStudioCodeでWSLを利用する)

## <a id="1.WSL+Ubuntuのインストール"></a>１. WSL + Ubuntuのインストール
- 比較的自由にインターネットへ接続できる環境が必要です。インストール中はネットワークが切断されないようにしてください。
- まず、Windows Updateを確実に実行し切ってください。自動的にWindows Updateが実行され、スタートメニューの「電源」が「更新して再起動」になっている場合もありますので、適宜PCの電源を再投入しながら、OSを最新の状態にしてください。
- Windows 10 バージョン 2004以降、およびWindows 11をお使いの方は、「Windows PowerShell (管理者)」または「Windowsターミナル(管理者)」から `wsl --update` を実行してみてください。実行結果は問いません。実行が終了したら一度このウインドウを閉じます。
- 「Windows PowerShell」または「Windowsターミナル」（「(管理者)」が付いていない方です）から `wsl --install -d Ubuntu-22.04` コマンドを用いてWSL+Ubuntuをインストールしてください。公式マニュアルは[こちら](https://docs.microsoft.com/ja-jp/windows/wsl/install)です。

**※2023年度の推奨環境は、WSL2 + Ubuntu22.04LTSです。**  
[[参考：2021年度までのWSLのインストールと準備手順 |sim_win_2021]]

## <a id="2.VisualStudioCodeのインストール"></a>２. Visual Studio Codeのインストール
既にインストールされている場合は不要ですが、一度起動してしばらく待ち、Visual Studio Codeおよび拡張機能を最新の状態にアップデートしてください。
インストールされていない方は、[こちら](https://code.visualstudio.com/)の`Download for Windows`ボタンを押してダウンロードし、起動したインストーラの指示に従ってください。  
[[参考：Visual Studio Code（旧版）のインストール手順 |sim_win_inst_vscode]]

## <a id="3.VisualStudioCodeでWSLを利用する"></a>３. Visual Studio CodeでWSLを利用する
Windows上にインストールしたVisual　Studio CodeからWSLを操作するために、WSL拡張機能（旧名：Remote - WSL）をインストールしてください。
[[参考：VSCodeからWSL上のフォルダを開く |sim_win_wsl_vscode]]


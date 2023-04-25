※このページは旧バージョンのVSCodeに基づいて説明されています。最新バージョンでの操作はVSCodeのドキュメントをご参照ください。

※「Remote - WSL」拡張機能は、「WSL」拡張機能に名称が変更されました。  

# VSCodeからWSL上のフォルダを開く
参考：[Linux 用 Windows サブシステムで Visual Studio Code の使用を開始する](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode)

WSLのインストール後にVSCodeを起動すると、ウィンドウ右下で自動的に'Remote - WSL'のインストールを勧めてきますので、`インストール`ボタンを押します。

![](images/open_wsl_folder_from_vscode/2020-05-03-18-12-06.png)

もちろん`拡張機能`から普通にインストールしてもよいです。

![](images/open_wsl_folder_from_vscode/2020-05-03-18-35-41.png)

`リモート エクスプローラー`をクリックすると、`WSL TARGETS`にWSL経由で接続できるOSが表示されます。

![](images/open_wsl_folder_from_vscode/2020-05-03-18-43-25.png)

`Ubuntu-18.04`を選択すると、その行に`Connect to WSL`ボタンが同じ行の右側に表示されるので、それをクリックします。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-23-41.png)

新しいウィンドウが開き、左下に`リモートを開いています...`と表示され、WSL側の設定を開始します。その前に開いていたウィンドウは閉じて構いません。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-27-03.png)

Windows Defenderによる通信許可のダイアログが表示されますので、所属組織のポリシーに従って設定してください。大抵の方は全てにチェックして大丈夫です（`node`はVSCodeの動作に必要なものです）。設定が終わったら`アクセスを許可する`ボタンを押します。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-34-39.png)

左下に`WSL: Ubuntu-18.04`と表示されている新しいウィンドウが開きます。その前に開いていたウィンドウは閉じて構いません。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-39-05.png)

`Ctrl`+`Shift`+`P`キーを押してコマンドパレットを開き、`shell`ぐらいに入力すると、`ターミナル: 既定のシェルの選択`が出てくるので、これを選択します。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-45-44.png)

`優先するターミナル シェルを選択します。～`として一覧表が出るので、お好みで選択します。特に属する宗派がない方は`bash`を選択してください。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-50-39.png)

`Ctrl`+`@`キーを押すと、前の手順で選んだシェルが`ターミナル`で開きます。

![](images/open_wsl_folder_from_vscode/2020-05-03-19-55-33.png)

<!--

下記のコマンドをコピペして発給してください。
```
mkdir etrobosim   # 既にathrill環境を作成済みの方は不要
cd etrobosim
code .
```

![](images/open_wsl_folder_from_vscode/2020-05-03-19-58-52.png)

WSL上の`etrobosim`フォルダが開いた状態で、新しいウィンドウが開きます。その前に開いていたウィンドウは閉じて構いません。
まだathrill環境を構築していない方は、フォルダ一覧が空欄で`ETROBOSIM [WSL: UNUNT...`とだけ表示されているのであれば大丈夫です。

![](images/open_wsl_folder_from_vscode/2020-05-03-20-01-04.png)

`ファイル`メニューから`名前を付けてワークスペースを保存`を選択します。

![](images/open_wsl_folder_from_vscode/2020-05-03-20-04-46.png)

`ワークスペースを保存`ダイアログ右側の`ローカルを表示します。`ボタンを押します。

![](images/open_wsl_folder_from_vscode/2020-05-03-20-06-55.png)

任意の場所を選択し、`保存`ボタンを押します。

![](images/open_wsl_folder_from_vscode/2020-05-03-20-10-11.png)

次回以降は、このショートカットをダブルクリックしてVSCodeを起動してください。

![](images/open_wsl_folder_from_vscode/2020-05-03-20-13-17.png)
-->
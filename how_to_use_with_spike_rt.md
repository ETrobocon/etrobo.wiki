# etrobo環境を用いたRe-HackS/HackSPi(LEGO® Education SPIKE Prime)実機向けビルドと転送の方法について

※etrobo環境から`touch SPIKE_RT`を実行して環境を再起動すると、以降SPIKE-RTモードで動作します。

etrobo環境を用いて、実機向けのビルドと転送を行うことができます。
- このドキュメントでは、etrobo環境を実際に利用するPCを「ホストPC」と呼びます。
- 多くのデバイスでは、デバイスを基準として、デバイスからの転送を「アップロード」、デバイスへの転送を「ダウンロード」と呼びますが、
etrobo環境ではEV3RTでの呼称を継承し、ホストPCを基準として、ホストPCからの転送を「アップロード」、ホストPCへの転送を「ダウンロード」と呼びます。

etrobo環境のすべてのコマンドは、環境起動直後にいるetroboディレクトリ上から実行してください。

SPIKE-RTアプリ（ファームウェア）のアップロードとダウンロードを行うには、SPIKE PrimeハブをDFUモードにする必要があります。
1. SPIKE Primeハブの電源を切り、USBケーブルを抜きます。
2. SPIKE Primeハブ表面右上の「Bluetoothボタン」をしっかりと押さえ、手順の最後まで押しっぱなしにします。
3. ボタンを離さないようにUSBケーブルでホストPCと接続します。ボタンの周りが紫色に点灯しますが、ボタン長押しは続けてください。
4. ボタンの周りがカラフルに変化し始めたら、DFUモードへの移行が完了です。ボタンを離してください。
  - ChromeOSでは画面右下に「USBデバイスが検出されました」ダイアログが出るので、その下部の「Linuxに接続」を押してください。

DFUモードによるSPIKE Primeハブの操作には、sudoers権限が必要です。
パスワード入力を要求された際には適宜承認してください。
また、WindowsではデバイスのバインドにWindows管理者権限が必要です。
ユーザーアクセス制御のダイアログが出た際には適宜承認してください。

SPIKE-RTはPybricksのファームウェアを基に作成されており、SPIKE Appで利用するHubOSのファームウェアを上書きする必要があります。
SPIKE PrimeをSPIKE Appでも使用する方は、まずHubOSのファームウェアをバックアップしておくとスムーズです。

## 1. HubOSのバックアップとPybricks・RasPike-ARTファームウェアの準備
1. 電源ボタン長押しでHubOSが起動して、起動音の後にハートが表示されることを確認してください。
  - RasPike-ARTを導入済みなど、既にファームウェアを書き換えている場合は、
    [Pybricksのコード作成画面](https://code.pybricks.com)から「Restore Official LEGO® Firmware」を実行した後で、
    SPIKE AppでSPIKE Primeハブに接続してHubOSのアップデートを行なうと復旧できます。
2. SPIKE PrimeハブをDFUモードでホストPCに接続します。
3. 以下のコマンドを実行してバックアップします。
```
spike download HubOS
```
  - バックアップしたファイルは `./workspace/HubOS.bin` として格納されます
  - この際、またはspikeコマンドを最初に実行した際に、Pybricksファームが
    `./workspace/Pybrics.bin` として格納されます
4. 以下のコマンドを実行すると、RasPike-ARTのファームウェアをビルドし、DFUモード接続がある場合は転送します。
```
make raspike
```
  - ビルドしたファームウェアは `./workspace/RasPike-ART.bin` として格納されます

## 2. SPIKE-RTアプリを作成する
etrobo環境でのSPIKE-RTは、EV3RT準拠のディレクトリ構造を継承し、`./spike-rt/sdk/workspace/`を実体パスとする `./workspace/`ディレクトリにアプリのプロジェクトを配置します。
あらかじめサンプルプロジェクトがいくつか配置されていますので、これらを基にして作成すると良いでしょう。ここでは、`sample00`を基にして`MyFirstApp`を作成します。
1. 以下のコマンドを実行して、sample00のコピーをMyFirstAppとして作成します。
```
cp -rf ./workspace/sample00 ./workspace/MyFirstApp
```
2. Visual Studio Codeのファイルエクスプローラーから `workspace/MyFirstApp` を展開し、必要に応じてそれらを変更してアプリを開発します。
- ソースコードを管理する場合、このMyFirstAppプロジェクトディレクトリごと取り扱ってください。

## 3. SPIKE-RTアプリをビルドする
- ビルドは `make app=プロジェクト名` を用いて行います。
  - または `make img=プロジェクト名` を用います。これらの動作は全く同一ですので、単純に叩き慣れてる方を使用して頂いて構いません。
- MyFirstAppプロジェクトをビルドするには、以下のコマンドを実行します。
```
make app=MyFirstApp
```
- 同じプロジェクトを連続してビルドする場合、プロジェクト名は省略して構いません。
```
make
```
- ビルド済みSPIKE-RTアプリのバイナリは、`./workspace/asp.bin`として作成されます。これはビルドのたびに上書きされますので、保存する場合は`MyFirstApp.bin`等拡張子.binでファイル名を変更してください。

## 4. SPIKE-RTアプリを実機へ転送する
1. SPIKE PrimeハブをDFUモードでホストPCに接続します。
2. `make upload`を実行して、ビルド済みのasp.binをSPIKE Primeハブにアップロードします。
- ファイル名を変更したバイナリをアップロードする際は、`spike upload ファイル名`を利用してください。.binは省略可能です。
  例えば`./workspace/MyFirstApp.bin`をアップロードする場合は、`spike upload MyFirstApp`とします。

## 5. SPIKE-RTアプリのビルドと転送を同時に行う
- 上記３・４の手順を合わせ、ビルドコマンド末尾に`up`を付加することで、ビルドしたSPIKE-RTアプリを即時にアップロードして実行することも可能です。
```
make app=MyFirstApp up
```
連続してビルドする場合、プロジェクト名は省略可能です。
```
make up
```
- DFUモードのSPIKE Primeハブが接続されていない場合は、ビルドのみ行われます。

## 6. `spike`スクリプトの主なコマンド
これまで見てきたように、オートマウント機能によってSPIKE Primeハブとの接続確立は自動で行われますが、以下の操作を手動で行うことも可能です。

- `spike device`
  - 接続されているSPIKE Primeハブのモードを表示します。
    - `HubOS` ... 公式のSPIKE Appで利用可能な状態です
    - `Pybricks` ... SPIKE-RTアプリがインストールされている状態、またはPybricksで利用可能な状態です。
    - `DFU` ... DFUモードで接続されています。

- `spike usbipd bind`
  - Windowsが認識している一番最初のSPIKE PrimeハブをWSL（etrobo環境）にバインドします。
- `spike usbipd unbind`
  - WSLにバインドされているSPIKE PrimeハブをWindowsに返します。
  - udevからデタッチされていない場合は自動的にデタッチします。
- `spike usbipd attach`
  - Windowsが認識している一番最初のSPIKE Primeハブをudevにアタッチします。
  - WSLにバインドされていない場合は自動的にバインドします。
- `spike usbipd detach`
  - 接続されているSPIKE Primeハブをudevからデタッチします。

## 7. SPIKE PrimeハブのファームウェアをHubOS・Pybricks・RasPike-ARTにする
- ファームウェアをSPIKE Appで利用可能なように標準状態のHubOSへ戻すには、以下のコマンドを実行します。
  このコマンドは、1.の手順でバックアップをとっていることが前提です。
```
spike upload HubOS
```
- ファームウェアをPybricksで利用可能なようにするには、以下のコマンドを実行します。
```
spike upload Pybricks
```
- ファームウェアをRasPike-ARTで利用可能なようにするには、以下のコマンドを実行します。
```
spike upload RasPike-ART
```

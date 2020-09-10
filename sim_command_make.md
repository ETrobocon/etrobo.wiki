# makeコマンドの説明

## 書式
### *make [sample] [import] [left|right] [manual] [noset|unprefd] [app=＜projName＞] [sim|start] [up]*

## 説明
ETロボコンシミュレータで実行するプログラムを操作するためのコマンド。

### [sample]
- sample_c4プログラムをコンパイルして、ETロボコンシミュレータ上で実行します。

### [import]
- sim upと併せて使用します。
- $ETROBO_HRP3_WORKSPACE/simdist/＜projName＞にシミュレーションの環境設定ファイルsettings.jsonファイルを出力します。

### [left|right]
- **l** or **left**　・・・　LEFTコースを選択します。
- **r** or **right**　・・・　RIGHTコースを選択します。どちらか一つを指定できます。
- 本オプションを使用し、コースを明示することでビルドするプログラム(.aspファイル)にl_プレフィックス|r_プレフィックスを付与します。

### [manual]
- 計測モードを使わず、手動で動作します。（以前の動作と同じ）
- 例） `make manual app=sample01 sim up`

### [app=＜projName＞]
ビルドするプロジェクトを指定します。
省略した場合、現在選択されているプロジェクトを対象とします。

### [sim|start]
- **sim**　・・・　ETロボコンシミュレータ向けにビルドを実行します。
- **start**　・・・　ビルド済みプログラムでAthrillアプリを実行します。

### [up]
- ETロボコンシミュレータを起動し、アプリを実行します。

## ETロボコンシミュレータでRコースを走行する場合[manual]
1. `make right manual app=xxx sim up` でビルドとETロボコンシミュレータを起動します。
1.  ETロボコンシミュレータ上で、`.`キーを押して、Rコースに走行体を生成します。
1. `[スペース]`キーまたは、タッチセンサを押下してスタートします。

## ETロボコンシミュレータとアプリ（CPUエミュレータ(athrill)で実行するプログラム）を異なる端末で実行する場合
1. ETロボコンシミュレータ実行用端末：[`sim`](sim_command_sim)コマンドを実行し、シミュレータのみ起動します。
1. アプリ実行用端末：[`make sim start`](sim_command_make)で、ビルド後にアプリを実行します。

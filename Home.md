# etrobo all-in-one installer/builder/launcher environment
[ETロボコン](https://etrobo.jp/)のEV3/シミュレータ双方に対応する開発環境です。

注：ここでは、`startetrobo`によってインストールされるファイル群を「**etroboパッケージ**」、`startetrobo`によって起動する開発環境を「**etrobo環境**」と呼びます。

## etroboパッケージ
> ### インストール前の動作環境構築手順
- [[Windows|sim_win]]
    - [[WSL拡張機能（旧名：Remote - WSL）|sim_win_wsl_vscode]]
    - [[Proxy環境下でのセットアップ|sim_win_setup_in_proxy]]（WSL1の場合のみ）
- [[macOS|sim_mac]]
    - [[Proxy環境下でのセットアップ|sim_mac_setup_in_proxy]]
- Linux
    - [[Proxy環境下でのセットアップ|sim_linux_setup_in_proxy]]
- ChromeOS/ChromiumOS

> アクセス先（プロキシ環境など）の制限がある場合は、[[ホワイトリスト登録について|sim_proxy_whitelist]] をご確認ください。

> ### インストール手順
- [[Windows|etrobo_pkg_install_win]]
- [[macOS|etrobo_pkg_install_mac]]
- [[Linux|etrobo_pkg_install_linux]]

> ### バージョンアップ・再インストール・アンインストール
- [[バージョンアップ手順等|etrobo_pkg_update_etc]]

## よくある質問
- [[Q&A|q_and_a]]
- [[インストール時のトラブルシューティング|install_error]]

## シミュレータと実機との差異による実装上の注意
- [ETロボコンシミュレータで利用できるSPIKE-RTのAPIについて(別リポジトリに遷移します)](https://github.com/ETrobocon/raspike-athrill-v850e2m#api%E3%81%AE%E5%AF%BE%E5%BF%9C)  
- [[ETロボコンシミュレータにおけるEV3RTのAPI対応|api_ev3rt_on_athrill]]
- [[ETロボコンシミュレータにおける実機とシミュレータの切り分け方|sim_raspike_src_change]]
- [[ETロボコンシミュレータにおける実装時の制限事項|sim_ev3_restrictions]]  

## コマンドリファレンス
- [[etrobo環境固有のコマンド、スクリプトについて|sim_command_reference]]

   #### シミュレータ用拡張API
   - [[競技終了通知|sim_extended_api]]


## 参考：実装例、練習方法など
-
   #### 左右コースの切り替え方
   - [[ETロボコンシミュレータにおける左右コースの切り替え方について|sim_ev3_lr_course_change]]

-
   #### etrobo環境の使い方
   - [[実機向けビルドと転送方法について(SPIKE-RT)|how_to_use_with_spike_rt]]
   - [[実機向けビルドと転送方法について(EV3RT)|how_to_use_with_mindstorms_ev3]]
   - [[難所練習方法について|sim_tips_practice]]

-
   #### GitHubとの連携
   - [[etrobo環境のworkspaceを、GitHubのプライベートリポジトリでソース管理するには|how_to_use_with_github]]
   - [[GitHub Desktop(Windows)でetrobo環境のworkspaceを管理する|how_to_use_with_github_desktop]]

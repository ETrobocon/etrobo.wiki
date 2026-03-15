# ETロボコンシミュレータ用拡張API (2021年度大会向け)

**こちらは2021年度大会向けのAPI情報です。最新API仕様はこちら → [最新版](sim_extended_api.md)**

## はじめに
ETロボコンシミュレータ向けに用意されている拡張APIについて記載します。  
※シミュレータ対応バージョンにご注意ください。  （2021/5/1 現在参加者向けに公開されているバージョンは 5.0.3 です。）
* 全クラス共通
* アドバンストクラス向け  

## 定義ファイル
workspaceディレクトリ内の ___etroboc_common/etroboc_ext.h___ で定義されています。  
使用したいソースファイル,ヘッダーファイルで上記ヘッダーファイルをインクルードしてください。  

``#include "etroboc_ext.h"``でインクルードするために、
Makefile.incに1行 `INCLUDES += -I$(ETROBO_HRP3_WORKSPACE)/etroboc_common` を追加してください。
最終行に追加した際には改行も必要です。

## ETRoboc_notifyCompletedToSimulator - 競技終了通知
___inline static void ETRoboc_notifyCompletedToSimulator(void)___

__【全クラス共通】__ シミュレータに競技が終了したことを通知する。これまでの大会における **「リタイヤ宣言」** に相当。  
必須ではないが、競技の進行を素早くするために、走行が終わったら呼び出すことを推奨する。  
実機構成では空関数となる。  

__【対応バージョン】__ ETロボコンシミュレータVer. ___3.0___ 以降

#### 引数
- なし

#### 戻り値
- なし


## enum ETROBOC_COURSE_INFO_ID
__【アドバンスト】__ コース情報取得関数用ID定義  

| 列挙値      | 説明/取得対象 |備考 |
|--------|--------|--------|
| ETROBOC_COURSE_INFO_CARD_NUMBER| 数字カードの数字  |ETロボコンシミュレータ2020コース向け|
| ETROBOC_COURSE_INFO_BLOCK_NUMBER| 黒ブロックに書かれた数字 |ETロボコンシミュレータ2020コース向け|
| ETROBOC_COURSE_INFO_BLOCK_POS_START| ブロック位置情報指定の開始 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_BLACK1 | 黒ブロック1の位置情報（ブロック位置情報指定の開始） ||
| ETROBOC_COURSE_INFO_BLOCK_POS_BLACK2 | 黒ブロック2の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_RED1|  赤ブロック1の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_RED2|  赤ブロック2の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_YELLOW1| 黄ブロック1の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_YELLOW1| 黄ブロック2の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_BLUE1| 青ブロック1の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_BLUE2| 青ブロック2の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_GREEN1| 緑ブロック1の位置情報 ||
| ETROBOC_COURSE_INFO_BLOCK_POS_GREEN2| 緑ブロック2の位置情報 （ブロック位置情報指定の終了）||
| ETROBOC_COURSE_INFO_BLOCK_POS_END  | ブロック位置情報指定の終了 ||
| ETROBOC_COURSE_INFO_MAX   | コース情報取得ID最大値（ブロック位置情報指定の終了） ||


## ETRoboc_getCourseInfo() - コース情報の取得
___inline static int ETRoboc_getCourseInfo(enum ETROBOC_COURSE_INFO_ID info)___

__【アドバンスト】__ 以下の値を使用してコース情報を取得する。  
- ETROBOC_COURSE_INFO_CARD_NUMBER：数字カードの数字
- ETROBOC_COURSE_INFO_BLOCK_NUMBER：黒ブロックに書かれた数字
- ETROBOC_COURSE_INFO_BLOCK_POS_BLACK1〜  
ETROBOC_COURSE_INFO_BLOCK_POS_GREEN2：各ブロックの位置情報

実機構成では空関数となります。  
また、ブロックビンゴ2021において、`数字`は使用しないため、  
～_CARD_NUMBER、～BLOCK_NUMBERを指定した場合、取得できる値は初期状態から変化しません。


__【対応バージョン】__ ETロボコンシミュレータVer. ___2.5___ 以降（センターマークの __'9'__ については ___5.0.3___ 以降）

#### 引数
- ___info___  ・・・取得するコース情報のID

#### 戻り値
- ___int___  ・・・上記情報をintの値で返します。  
引数に指定したIDが正しくない場合、__-1__ を返します。  
また、数字情報に関してはまだ取得でいない場合は __0__ が返ります。  
アドバンストクラス以外のコースで使用した場合も __0__ が返ります。

##### ブロックの位置情報について
ETROBOC_COURSE_INFO_BLOCK_POS_XXXを指定した際に返ってくる位置情報は以下のようになります。  
__交点サークルの場合: _'A'〜'S'のASCIIコード___  
~~~
A  B  C  D
E  F  G  H
J  K  L  M
P  Q  R  S
~~~
__端点サークルの場合: _'0'のASCIIコード___
~~~
0
~~~  
__ブロックサークル、センターマークの場合: _'1'〜'9'のASCIIコード___  
~~~
1  2  3
4  9  5
6  7  8
~~~

__ASCIIコード（一部抜粋）__

|文字| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|16進|30 |31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 |
|10進| 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 | 56 |57 |

|文字| A | B | C | D | E | F | G | H | J | K | L | M | P | Q | R | S |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|16進|41 | 42 | 43 | 44 | 45 | 46 | 47 | 48 | 4a | 4b | 4c | 4d | 50 | 51 | 52 | 53 |
|10進|65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 74 | 75 | 76 | 77 | 80 | 81 | 82 | 83 |

参考：[ASCII](https://ja.wikipedia.org/wiki/ASCII)コード（ウィキペディア（Wikipedia））

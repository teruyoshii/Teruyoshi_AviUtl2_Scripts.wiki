てるよしが AviUtl2(AviUtl ExEdit2)向けに制作したスクリプトの説明です。
スクリプト本体は[リポジトリ](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts)からダウンロードできます。
AviUtl ExEdit2 version 2.1.18b で動作を確認しています。

## スクリプト一覧

### グラデーション

| プレビュー | スクリプト | 内容 |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/noise-gradient.png" width="96"> | [ノイズグラデーション](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/ノイズグラデーション) | 2色をノイズや網点などの模様で混ぜるグラデーション |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/path-gradient.png" width="96"> | [パスグラデーション](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/パスグラデーション) | ベジェ曲線に沿って色が変わるグラデーション |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/step-gradient-icon.png" width="96"> | [段階グラデーション](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/段階グラデーション) | 色が段階的に切り替わるグラデーション |

### ぼかし・透明度

| プレビュー | スクリプト | 内容 |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/path-blur.webp" width="96"> | [パスブラー](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/パスブラー) | オブジェクトをベジェ曲線の形に沿って流す方向ブラー |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/alpha-noise-icon.png" width="96"> | [透明度をノイズに適用](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/透明度をノイズに適用) | 半透明の部分を、不透明か透明かの点の集まりに置き換える |

### 色の変換

| プレビュー | スクリプト | 内容 |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/color-extract-icon.png" width="96"> | [特定色抽出](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/特定色抽出) | 指定した色に近い部分だけを残し、他を透明にする |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/color-replace-icon.png" width="96"> | [特定色変換](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/特定色変換) | 指定した色に近い部分だけを別の色に置き換える |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/color-mapping-icon.png" width="96"> | [色マッピング](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/色マッピング) | 指定した2色の間の色を、別の2色の間の色に移す |

### 変形

| プレビュー | スクリプト | 内容 |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/density-curve-icon.png" width="96"> | [密度カーブ](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/密度カーブ) | 指定した方向に、場所ごとに違う割合で伸び縮みさせる |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/polar-icon.png" width="96"> | [極座標変換_Te](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/極座標変換_Te) | 長方形を円の形に曲げる。範囲の指定や逆変換もできる |

### 配置・動き

| プレビュー | スクリプト | 内容 |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/corner-layout.webp" width="96"> | [四隅に配置](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/四隅に配置) | オブジェクトを画面の四隅に並べる |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/rect-loop.webp" width="96"> | [矩形ループ_Te](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/矩形ループ_Te) | 矩形の外に出た部分を反対側からループさせる |
| <img src="https://raw.githubusercontent.com/wiki/teruyoshii/Teruyoshi_AviUtl2_Scripts/images/audio-sync.webp" width="96"> | [音声同期](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/wiki/音声同期) | 音量に合わせてトラックバーの値を動かす(トラックバーの移動方法) |

## 導入方法

1. [リポジトリ](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts)から使いたいスクリプトのファイル(`.anm2`・`.tra2`)をダウンロードします。
   まとめて入手する場合は、リポジトリのページの「Code」→「Download ZIP」を使います。
2. ファイルを AviUtl2 のプレビュー画面にドラッグ&ドロップします。
   または、スクリプトのフォルダ(`ProgramData\aviutl2\Script`、もしくはその1つ下のフォルダ)に置いて AviUtl2 を起動し直します。

> [!NOTE]
> スクリプトのフォルダとして読み込まれるのは**1つ下のフォルダまで**です。それより深い階層のフォルダに置くと読み込まれません。

## 使い方

| ファイルの種類 | 使い方 |
|---|---|
| `.anm2` | オブジェクトにフィルタ効果として追加します。 |
| `.tra2` | オブジェクト設定のトラックバーで、移動方法として選びます。 |

※フィルタ効果を追加するメニューでは、どのスクリプトも「teruyoshi」に入っています。

## 既知の不具合

- **パスグラデーション・段階グラデーション**: 開始色透明度・終了色透明度を `99` から `100` に変えると、色が急に変わります。
- **段階グラデーション**: 形状が「線形」の時に段階数を `0` にすると、全体が終了色の1色になります。
- **色マッピング**: 変換元色1と変換元色2で値が同じチャンネル(赤・緑・青)は、正しく変換されません。

不具合の報告や要望は、リポジトリの[Issues](https://github.com/teruyoshii/Teruyoshi_AviUtl2_Scripts/issues)へお願いします。

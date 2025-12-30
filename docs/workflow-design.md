# Podcast編集ワークフロー設計書

## 概要

本ドキュメントは「なんとなく」Podcastのエピソード01の編集ワークフローを定義します。

## 編集方針

| 項目 | 設定 |
|------|------|
| パート単位 | 5〜10分（チェック・編集用） |
| 最終エピソード長 | 20〜30分/本 |
| 分割 | 68分 → パート分割 → マージして2〜3本 |
| フィラー除去 | 有効（えーと、あのー等） |
| 無音カット | 1秒以上の無音を0.5秒に短縮 |

## 出力仕様（Spotify配信用）

| 項目 | 設定 |
|------|------|
| フォーマット | MP3 |
| ビットレート | 128kbps CBR |
| チャンネル | ステレオ |
| サンプルレート | 44100Hz |
| ラウドネス | -16 LUFS |

**設定ファイル**: `config/ep01.yaml`

## 入力ファイル

| ファイル | パス | 長さ | フォーマット |
|---------|------|------|-------------|
| 合成音声 | `inputs/nantonaku/ep01/all.wav` | 68分8秒 | WAV, 44100Hz, モノラル |
| ikeura | `inputs/nantonaku/ep01/ikeura.wav` | 68分8秒 | WAV, 44100Hz, モノラル |
| suthio | `inputs/nantonaku/ep01/suthio.wav` | 68分8秒 | WAV, 44100Hz, モノラル |
| イントロ | `inputs/nantonaku/intro/intro.mp3` | 17.7秒 | MP3, 48000Hz, ステレオ |

## 音量分析結果

| ファイル | 平均音量 | 最大音量 | 備考 |
|---------|---------|---------|------|
| ikeura.wav | -44.9 dB | -11.0 dB | **かなり小さい** |
| suthio.wav | -29.0 dB | -0.1 dB | 適切なレベル |
| intro.mp3 | -24.7 dB | -6.5 dB | 適切なレベル |

### 問題点
- **ikeuraさんの音声がsuthioさんより約16dB小さい**
- この差は非常に大きく、リスナーにとって聴きづらい状態

---

## 編集ワークフロー

### Step 1: 文字起こし（Transcription）
**出力先**: `outputs/nantonaku/ep01/step1_transcription/`

目的:
- 会話内容の把握
- カットポイントの特定
- 話者ごとの発言タイミング確認

生成ファイル:
- `all.txt` - 全体の文字起こし（プレーンテキスト）
- `all.json` - タイムスタンプ付き
- `all.srt` - 字幕形式
- `all.vtt` - WebVTT形式
- `ikeura.txt/json/srt/vtt` - ikeuraさんの発言
- `suthio.txt/json/srt/vtt` - suthioの発言

### Step 2: 音量正規化（Normalization）
**出力先**: `outputs/nantonaku/ep01/step2_normalization/`

目的:
- 両話者の音量を同じレベルに揃える
- イントロと本編の音量を統一

処理:
1. **loudnorm**フィルタを使用してEBU R128規格に準拠
2. ターゲットラウドネス: -16 LUFS（Podcast標準）
3. True Peak: -1.5 dB

生成ファイル:
- `ikeura_normalized.wav`
- `suthio_normalized.wav`
- `intro_normalized.wav`

推奨コマンド例:
```bash
ffmpeg -i input.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" output.wav
```

### Step 3: 自動編集（Auto Edit）
**出力先**: `outputs/nantonaku/ep01/step3_edit/`

目的:
- フィラーワードの自動除去
- 長い無音区間の短縮
- 雑音の除去

処理:
1. 文字起こし結果からフィラーワードを検出
2. 音声解析で無音区間を検出
3. 自動カット処理を実行

対象フィラーワード（`config/ep01.yaml`で設定）:
- えーと、えー、えっと
- あのー、あの
- まあ、なんか、こう
- そのー、うーん、んー

無音設定:
- 閾値: -40dB以下を無音と判定
- 1秒以上の無音 → 0.5秒に短縮
- 文の切れ目では0.8秒残す

生成ファイル:
- `filler_list.json` - 検出されたフィラー一覧
- `silence_list.json` - 検出された無音区間一覧
- `edit_log.json` - 編集ログ
- `ikeura_edited.wav`
- `suthio_edited.wav`

### Step 3.5: 手動編集確認（Manual Review）

目的:
- 自動編集結果の確認
- 追加カットの指定
- 話題の区切りポイント決定

生成ファイル:
- `manual_cuts.json` - 手動カット指示
- `topic_breaks.json` - 話題区切りポイント

### Step 4: パート分割（Split Parts）
**出力先**: `outputs/nantonaku/ep01/step4_split/`

目的:
- 68分の収録を細かいパート（5-10分）に分割
- 各パートごとにチェック・編集可能にする

処理:
1. 文字起こしを参照して話題の区切りを特定
2. 5-10分ごとにパート分割
3. 各話者の音声を同じポイントで分割

生成ファイル:
```
step4_split/
├── part01_ikeura.wav
├── part01_suthio.wav
├── part02_ikeura.wav
├── part02_suthio.wav
├── ...
└── part08_suthio.wav  (68分÷8分≒8パート)
```

### Step 5: ミキシング・マージ（Mix & Merge）
**出力先**: `outputs/nantonaku/ep01/step5_mixing/`

目的:
- 各パートの両話者音声をミックス
- パートをマージして最終エピソード（20-30分）を構成

処理:
1. 各パートをミックス（ikeura + suthio → stereo）
2. チェック済みパートをマージしてエピソード構成
3. イントロを追加

生成ファイル:
```
step5_mixing/
├── part01_mixed.wav
├── part02_mixed.wav
├── ...
├── episode1_content.wav  (part01-03をマージ)
├── episode1_with_intro.wav
├── episode2_content.wav  (part04-06をマージ)
└── episode2_with_intro.wav
```

### Step 6: 最終出力（Final）
**出力先**: `outputs/nantonaku/ep01/step6_final/`

目的:
- Spotify配信用MP3の生成
- メタデータの付与

処理:
1. MP3形式に変換（128kbps CBR ステレオ）
2. ID3タグの設定
3. アートワークの埋め込み（あれば）

生成ファイル:
```
step6_final/
├── ep01_episode1.mp3  # 20-30分
├── ep01_episode2.mp3  # 20-30分
└── ep01_episode3.mp3  # （必要に応じて）
```

**Spotify要件**:
- フォーマット: MP3
- ビットレート: 128kbps
- チャンネル: ステレオ
- ラウドネス: -14〜-16 LUFS

---

## ディレクトリ構造

```
podcast/
├── config/
│   └── ep01.yaml          # 編集設定ファイル
├── inputs/
│   └── nantonaku/
│       ├── ep01/
│       │   ├── all.wav
│       │   ├── ikeura.wav
│       │   └── suthio.wav
│       └── intro/
│           └── intro.mp3
├── outputs/
│   └── nantonaku/
│       └── ep01/
│           ├── step1_transcription/  # 文字起こし
│           ├── step2_normalization/  # 音量正規化
│           ├── step3_edit/           # 自動編集（フィラー・無音）
│           ├── step4_split/          # エピソード分割
│           ├── step5_mixing/         # ミキシング
│           └── step6_final/          # 最終出力
└── docs/
    └── workflow-design.md
```

---

## 次のアクション

1. [ ] 文字起こし結果の確認
2. [ ] カットポイントの決定
3. [ ] 音量正規化の実行
4. [ ] 編集の実行
5. [ ] ミキシング
6. [ ] 最終出力

---

## 技術メモ

### ffmpegコマンド例

#### 音量分析
```bash
ffmpeg -i input.wav -af "volumedetect" -f null -
```

#### ラウドネス正規化
```bash
ffmpeg -i input.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" output.wav
```

#### 音声ミックス
```bash
ffmpeg -i track1.wav -i track2.wav -filter_complex "[0:a][1:a]amerge=inputs=2[a]" -map "[a]" output.wav
```

#### 音声結合
```bash
ffmpeg -i intro.wav -i main.wav -filter_complex "[0:a][1:a]concat=n=2:v=0:a=1[a]" -map "[a]" output.wav
```

#### MP3変換
```bash
ffmpeg -i input.wav -codec:a libmp3lame -qscale:a 2 output.mp3
```

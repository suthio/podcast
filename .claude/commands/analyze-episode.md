# 音声ファイル分析

エピソードの音声ファイルを分析し、音量差や基本情報を確認します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 入力ファイルの存在確認
   - inputs/$ARGUMENTS/all.wav
   - inputs/$ARGUMENTS/ikeura.wav
   - inputs/$ARGUMENTS/suthio.wav

2. 各ファイルの基本情報を取得（ffprobe）
   - 長さ（duration）
   - サンプルレート
   - チャンネル数

3. 音量分析（ffmpeg volumedetect）
   - 平均音量（mean_volume）
   - 最大音量（max_volume）

4. 分析結果をまとめて報告
   - 話者間の音量差を計算
   - 問題点があれば指摘

結果は outputs/$ARGUMENTS/analysis.json に保存してください。

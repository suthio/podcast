# 文字起こし

Whisperを使用して音声ファイルを文字起こしします。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 出力ディレクトリを作成
   - outputs/$ARGUMENTS/step1_transcription/

2. Whisper largeモデルで文字起こし（順番に実行）
   ```bash
   whisper inputs/$ARGUMENTS/all.wav --model large --language Japanese --output_dir outputs/$ARGUMENTS/step1_transcription --output_format all
   whisper inputs/$ARGUMENTS/ikeura.wav --model large --language Japanese --output_dir outputs/$ARGUMENTS/step1_transcription --output_format all
   whisper inputs/$ARGUMENTS/suthio.wav --model large --language Japanese --output_dir outputs/$ARGUMENTS/step1_transcription --output_format all
   ```

3. 生成されるファイル
   - .txt: プレーンテキスト
   - .json: タイムスタンプ付き
   - .srt: 字幕形式
   - .vtt: WebVTT形式

注意: largeモデルは初回実行時に2.88GBのダウンロードが必要です。
CPUで68分の音声を処理するには時間がかかります。

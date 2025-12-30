# 音量正規化

話者間の音量差を揃えるためにラウドネス正規化を実行します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 設定ファイルを読み込み
   - config/$ARGUMENTS.yaml から normalization 設定を取得
   - デフォルト: -16 LUFS, True Peak -1.5 dB

2. 出力ディレクトリを作成
   - outputs/$ARGUMENTS/step2_normalization/

3. 各話者の音声を正規化（EBU R128準拠）
   ```bash
   ffmpeg -i inputs/$ARGUMENTS/ikeura.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" outputs/$ARGUMENTS/step2_normalization/ikeura_normalized.wav
   ffmpeg -i inputs/$ARGUMENTS/suthio.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" outputs/$ARGUMENTS/step2_normalization/suthio_normalized.wav
   ```

4. イントロも正規化
   ```bash
   ffmpeg -i inputs/nantonaku/intro/intro.mp3 -af "loudnorm=I=-16:TP=-1.5:LRA=11" outputs/$ARGUMENTS/step2_normalization/intro_normalized.wav
   ```

5. 正規化後の音量を確認し、結果を報告

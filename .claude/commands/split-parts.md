# パート分割

音声を細かいパート（5-10分）に分割します。チェック・編集用です。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 文字起こし結果を確認
   - outputs/$ARGUMENTS/step1_transcription/all.json

2. 話題の区切りポイントを特定
   - 5-10分ごとの自然な区切りを探す
   - 文の終わり、話題の転換点を優先

3. 分割ポイントを提案
   - config/$ARGUMENTS.yaml の parts.parts に記載

4. 各パートを分割出力
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step2_normalization/ikeura_normalized.wav \
          -ss 00:00:00 -to 00:07:30 \
          outputs/$ARGUMENTS/step4_split/part01_ikeura.wav
   ```
   同様にsuthioも分割

5. 生成ファイル
   ```
   outputs/$ARGUMENTS/step4_split/
   ├── part01_ikeura.wav
   ├── part01_suthio.wav
   ├── part02_ikeura.wav
   ├── part02_suthio.wav
   ...
   ```

6. 各パートの情報をまとめて報告
   - パート数、各パートの長さ

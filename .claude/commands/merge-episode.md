# エピソードマージ

編集済みパートをマージして最終エピソード（20-30分）を構成します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 設定ファイルからエピソード構成を取得
   - config/$ARGUMENTS.yaml の episodes セクション

2. 各パートをミックス（ikeura + suthio）
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step4_split/part01_ikeura.wav \
          -i outputs/$ARGUMENTS/step4_split/part01_suthio.wav \
          -filter_complex "[0:a][1:a]amerge=inputs=2,pan=stereo|c0<c0|c1<c1[a]" \
          -map "[a]" \
          outputs/$ARGUMENTS/step5_mixing/part01_mixed.wav
   ```

3. パートを結合してエピソードを構成
   ```bash
   # episode1 = part01 + part02 + part03
   ffmpeg -i outputs/$ARGUMENTS/step5_mixing/part01_mixed.wav \
          -i outputs/$ARGUMENTS/step5_mixing/part02_mixed.wav \
          -i outputs/$ARGUMENTS/step5_mixing/part03_mixed.wav \
          -filter_complex "[0:a][1:a][2:a]concat=n=3:v=0:a=1[a]" \
          -map "[a]" \
          outputs/$ARGUMENTS/step5_mixing/episode1_content.wav
   ```

4. イントロを追加
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step2_normalization/intro_normalized.wav \
          -i outputs/$ARGUMENTS/step5_mixing/episode1_content.wav \
          -filter_complex "[0:a][1:a]concat=n=2:v=0:a=1[a]" \
          -map "[a]" \
          outputs/$ARGUMENTS/step5_mixing/episode1_with_intro.wav
   ```

5. 各エピソードの長さを確認し報告

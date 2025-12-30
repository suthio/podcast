# エピソードミキシング

編集済みの音声をミックスし、イントロを追加します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 入力ファイルを確認
   - outputs/$ARGUMENTS/step3_edit/ikeura_edited.wav
   - outputs/$ARGUMENTS/step3_edit/suthio_edited.wav
   - outputs/$ARGUMENTS/step2_normalization/intro_normalized.wav

2. 両話者の音声をミックス
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step3_edit/ikeura_edited.wav \
          -i outputs/$ARGUMENTS/step3_edit/suthio_edited.wav \
          -filter_complex "[0:a][1:a]amerge=inputs=2[a]" \
          -map "[a]" \
          outputs/$ARGUMENTS/step5_mixing/mixed.wav
   ```

3. イントロを先頭に結合
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step2_normalization/intro_normalized.wav \
          -i outputs/$ARGUMENTS/step5_mixing/mixed.wav \
          -filter_complex "[0:a][1:a]concat=n=2:v=0:a=1[a]" \
          -map "[a]" \
          outputs/$ARGUMENTS/step5_mixing/with_intro.wav
   ```

4. 最終音量チェック
   - ラウドネスが-16 LUFS前後か確認

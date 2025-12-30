# エピソード出力

最終的なMP3ファイルを生成します（Spotify配信用）。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 設定ファイルから出力設定を取得
   - config/$ARGUMENTS.yaml の output, metadata セクション
   - デフォルト: 128kbps ステレオ（Podcast標準）

2. 各エピソードをMP3に変換
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step5_mixing/episode1_with_intro.wav \
          -codec:a libmp3lame \
          -b:a 128k \
          -ac 2 \
          -ar 44100 \
          outputs/$ARGUMENTS/step6_final/ep01_part1.mp3
   ```

3. メタデータを設定（ID3タグ）
   ```bash
   ffmpeg -i outputs/$ARGUMENTS/step6_final/ep01_part1.mp3 \
          -metadata title="なんとなくPodcast EP01 Part1" \
          -metadata artist="なんとなくPodcast" \
          -metadata album="なんとなくPodcast" \
          -metadata genre="Podcast" \
          -metadata year="2024" \
          -codec copy \
          outputs/$ARGUMENTS/step6_final/ep01_part1_final.mp3
   ```

4. Spotify要件チェック
   - フォーマット: MP3
   - ビットレート: 128kbps
   - サンプルレート: 44100Hz
   - チャンネル: ステレオ
   - ラウドネス: -14〜-16 LUFS推奨

5. 最終ファイル情報を報告
   - ファイルサイズ
   - 長さ
   - ビットレート

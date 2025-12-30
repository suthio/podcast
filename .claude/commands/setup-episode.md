# エピソード初期設定

新しいエピソードの編集環境をセットアップします。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 入力ファイルの存在確認
   - inputs/$ARGUMENTS/all.wav
   - inputs/$ARGUMENTS/ikeura.wav
   - inputs/$ARGUMENTS/suthio.wav

2. 出力ディレクトリを作成
   ```
   outputs/$ARGUMENTS/
   ├── step1_transcription/
   ├── step2_normalization/
   ├── step3_edit/
   ├── step4_split/
   ├── step5_mixing/
   └── step6_final/
   ```

3. 設定ファイルのテンプレートを作成
   - config/$ARGUMENTS.yaml
   - 既存の場合はスキップ

4. 音声ファイルを分析
   - 長さ、サンプルレート、音量を確認
   - 話者間の音量差を報告

5. 設計書を更新
   - docs/workflow-design.md に入力ファイル情報を追記

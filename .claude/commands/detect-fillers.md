# フィラー検出

文字起こし結果からフィラーワードを検出します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 設定ファイルからフィラーワードリストを取得
   - config/$ARGUMENTS.yaml の filler.words を参照

2. 文字起こしJSONを読み込み
   - outputs/$ARGUMENTS/step1_transcription/ikeura.json
   - outputs/$ARGUMENTS/step1_transcription/suthio.json

3. フィラーワードを検出
   対象ワード（デフォルト）:
   - えーと、えー、えっと
   - あのー、あの
   - まあ、なんか、こう
   - そのー、うーん、んー

4. 検出結果を保存
   - outputs/$ARGUMENTS/step3_edit/filler_list.json

   フォーマット:
   ```json
   {
     "speaker": "ikeura",
     "fillers": [
       {"word": "えーと", "start": 10.5, "end": 11.2},
       ...
     ]
   }
   ```

5. 統計を報告
   - 話者ごとのフィラー数
   - 最も多いフィラーワード
   - 削除した場合の時間短縮見込み

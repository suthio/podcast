# 無音区間検出

音声ファイルから長い無音区間を検出します。

## 引数
- $ARGUMENTS: エピソードパス（例: nantonaku/ep01）

## 実行内容

1. 設定ファイルから無音設定を取得
   - config/$ARGUMENTS.yaml の silence セクション
   - threshold_db: -40（無音と判定する閾値）
   - min_duration: 1.0（検出する最小長さ秒）
   - max_keep: 0.5（残す最大長さ秒）

2. ffmpegで無音区間を検出
   ```bash
   ffmpeg -i inputs/$ARGUMENTS/all.wav -af "silencedetect=noise=-40dB:d=1" -f null - 2>&1
   ```

3. 検出結果をパースして保存
   - outputs/$ARGUMENTS/step3_edit/silence_list.json

   フォーマット:
   ```json
   {
     "silences": [
       {"start": 120.5, "end": 123.2, "duration": 2.7},
       ...
     ]
   }
   ```

4. 統計を報告
   - 検出された無音区間の数
   - 合計無音時間
   - 短縮後の見込み時間

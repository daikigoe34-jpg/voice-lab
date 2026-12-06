# VOICE LAB v0.1
無料の静的Webアプリ。依存ライブラリ、API、サーバー不要。

## 公開
GitHubの公開リポジトリのルートに全ファイルを配置し、Settings → Pages → Deploy from a branch → main / (root) → Save。公開されたHTTPS URLをSafariで開く。共有メニュー → ホーム画面に追加。

## 検証
- Node.js構文チェック済み。
- 44.1/48 kHz、70–1000 Hzの正弦波および倍音付き合成信号40ケースで最大絶対誤差5.60 cent。無音検出なし。
- 実際の歌声、iPhone Safari、Apple Musicとの同時マイク動作、PWAの実機確認は未実施。
- 音程推定はYIN型の累積平均正規化差分。単音用。伴奏や複数音声の分離は行わない。
- 採点は目標音に対する±50 centのフレーム一致率（切替直後0.18秒を除外、無声も分母に含める）。医学的・商用カラオケ採点の指標ではない。
- 自由歌唱では原曲音程を取得しない。原曲との比較や曲固有の採点は未実装。
- リズムの独立採点、録音再生、音源分離、詳細な歌唱診断は未実装。
- マイク音声は端末内で処理し、測定値のみlocalStorageに保存。オフラインは初回のキャッシュ成功後。

参考: de Cheveigné & Kawahara (2002), YIN, a fundamental frequency estimator for speech and music, JASA 111, 1917–1930. DOI: 10.1121/1.1458024.

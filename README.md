# AIカメラマン

イベント中にカメラマンとして振る舞い、笑顔・目線・ピント・動きを見て自動でシャッターを切るWebアプリ。

- PCのWebカメラ / iPhoneをワイヤレスカメラとして接続(PC画面のQRコードをiPhoneで読み取り、WebRTCで映像と音声を送信。シャッター時はiPhoneから高画質の静止画を取得)/ Macの連係カメラ
- 動画撮影: 手動録画と、盛り上がり場面の自動クリップ録画(音声付き、mp4またはwebm)
- iPhone Safari対応(前面/背面カメラ、共有シートで写真に保存)
- タイムラプス: 指定間隔(0.5〜600秒)でコマを記録し、停止時にMP4(H.264)へ書き出し。WebCodecs+mp4-muxerで高速に作成、非対応ブラウザはMediaRecorderで作成
- 撮影リスト: 笑顔のアップ・集合写真(カウントダウン)・盛り上がり・会場の雰囲気
- 顔認識: MediaPipe Face Mesh
- 接続: PeerJS(公開シグナリングサーバー)。映像はP2Pで送られ、写真・動画はPCのブラウザ内に保存

GitHub Pages: https://rimgo.github.io/ai-cameraman/

Created by RinK

## License

MIT License — 詳細は [LICENSE](LICENSE) を参照。

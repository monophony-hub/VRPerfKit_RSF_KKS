# KKS 拡張設定仕様

以下は YAML のトップレベルに記述する。既存キーと重複させない。

| キー | 型 | 初期値 | 意味 |
|---|---|---|---|
| openvrDiagnostics | bool | false | OpenVR・VRS の診断ログを有効化 |
| openvrCompositorVersion | int | 0 | IVRCompositor のフック対象バージョン |
| openvrSystemVersion | int | 0 | IVRSystem のフック対象バージョン |

0 は従来の選択方式。非ゼロは厳密なフィルターであり、フォールバック、インターフェース置換、FnTable フックは行わない。既存の vtable インデックスを使用する。

KKS 設定例：

```yaml
openvrDiagnostics: true
openvrCompositorVersion: 26
openvrSystemVersion: 0
```

診断カウンターはプロセス全体の累積値で、初回および600回ごとに出力する。秒間回数ではない。EnableVRS の成功は NVAPI が設定を受理したことを示すが、視覚的効果を保証しない。

比較診断では設定変更ごとにゲームを再起動し、ログを保存する。FFR を有効にし、upscaling と hiddenMask を無効にして、Compositor/System の 0/0、26/0、必要なら26/22を比較する。

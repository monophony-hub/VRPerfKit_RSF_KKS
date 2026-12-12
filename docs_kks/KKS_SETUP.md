# Koikatsu Sunshine CharaStudio 向け設定

対象：KKS_VR、SteamVR/OpenVR、D3D11。ユーザー報告環境は RTX 5060 / Quest 2。

1. BUILD.md に従って x64 Release をビルドする。
2. Studio を終了し、既存 dxgi.dll と vrperfkit_RSF.yml をバックアップする。
3. 生成した dxgi.dll と本フォルダの vrperfkit_RSF.yml を Studio 実行ファイルと同じ場所へ配置する。
4. VR モードで起動し、vrperfkit_RSF.log を確認する。問題があれば終了してバックアップを戻す。

主要設定：Compositor 26、System 0、診断 true、gameMode left、VRS 有効、preciseResolution false、fastMode true、fastModeUsesHRMCount false、HRM 無効。FFR 半径は 0.40 / 0.65 / 0.90。NIS 有効、renderScale 70、sharpness 0.30、radius 0.95。

これはユーザー提供の設定例であり、全環境での互換性を保証しない。FFR の性能改善はユーザー報告あり。NIS の効果は未確認、HRM と Dynamic FFR は無効・未検証。追加キーの仕様は CONFIGURATION.md を参照する。

# VRPerfKit_RSF_KKS ローカルビルド手順

## 1. 開発環境

Windows 11、Visual Studio 2022 または Build Tools 2022 を使用する。
[Visual Studio](https://visualstudio.microsoft.com/ja/downloads/) の Installer で「C++ によるデスクトップ開発」、MSVC v143 x64/x86、Windows 10 または 11 SDK、C++ CMake ツールを選択する。HLSL コンパイラ (fxc) も必要。
[Git for Windows](https://git-scm.com/download/win) を導入する。

Developer Command Prompt for VS 2022 を開き、git --version、cmake --version、where cl、where msbuild を実行して確認する。

## 2. ソース取得

```bat
git clone https://github.com/monophony-hub/VRPerfKit_RSF_KKS.git
cd VRPerfKit_RSF_KKS
git submodule update --init --recursive
git submodule status --recursive
git rev-parse HEAD
```

MinHook、yaml-cpp、DXVK、Vulkan-Headers、OpenVR はサブモジュールで取得する。既存の作業ツリーを更新する場合はローカル変更を保存し、対象ブランチを確認してから git pull --ff-only とサブモジュール更新を実行する。

## 3. NVIDIA NVAPI

NVIDIA 公式リポジトリから取得する。

```bat
git clone https://github.com/NVIDIA/nvapi.git ThirdParty\nvapi
git -C ThirdParty\nvapi rev-parse HEAD
```

既に配置済みの場合は再 clone 不要。以下が存在することを確認する。

- ThirdParty/nvapi/nvapi.h
- ThirdParty/nvapi/amd64/nvapi64.lib

過去の成功時の NVAPI コミットは未確認。再現性確保のため使用した SHA を記録する。

## 4. Oculus PC SDK

[公式 Oculus SDK for Windows](https://developer.oculus.com/downloads/package/oculus-sdk-for-windows) を入手し、利用条件を確認して展開する。アーカイブ内の LibOVR フォルダを ThirdParty にコピーする。

```text
ThirdParty/
  LibOVR/
    include/
      OVR_CAPI.h
```

LibOVR が二重階層にならないよう注意する。関連ヘッダーも保持する。現行 CMake は LibOVR のヘッダーを参照するが LibOVR の静的ライブラリはリンクしていない。過去の成功時の SDK バージョンは未確認。SDK は公開リポジトリへ無断で追加しない。

## 5. CMake とコンパイル

リポジトリのルートで実行する。

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Visual Studio ジェネレータを使用する。現行 CMake は Visual Studio の HLSL ビルド機能でヘッダーを生成するため Ninja は使用しない。構成やジェネレータを変更する場合は別のビルドディレクトリを使用する。

成功時の出力：

```text
build\Release\dxgi.dll
```

## 6. 既知の問題（修正ソース反映待ち）

過去のローカルビルドでは RDM シェーダーの生成設定を修正して成功したとの記録がある。現在の master の CMakeLists.txt には shader_rdm_mask.h と shader_rdm_reconstruction.h の生成設定がない。元の HLSL は src/hrm/radial_density_mask.frag.hlsl と src/hrm/reconstruction.compute.hlsl。ユーザーの修正済みソースを反映するまで、クリーンビルドの成功は保証しない。

| エラー | 確認事項 |
| --- | --- |
| nvapi.h / nvapi64.lib 不足 | NVAPI の配置と x64 ライブラリ |
| OVR_CAPI.h 不足 | LibOVR/include の配置 |
| shader_rdm_mask.h 等の不足 | CMake の RDM シェーダー生成設定 |
| HLSL コンパイラ不足 | Windows SDK と Visual Studio の C++ コンポーネント |

## 7. 配置・動作確認

Studio を終了し、ゲーム実行ファイルと同じフォルダにある既存 dxgi.dll を別の場所へバックアップしてから差し替える。既存の vrperfkit_RSF.yml は保持する。新規導入時は README の配置手順を参照する。

Studio を VR モードで起動し、vrperfkit_RSF.log、OpenVR の初期化、FFR 等の動作を確認する。問題があれば終了してバックアップを戻す。測定時はソースの SHA、SDK バージョン、設定、DLL を記録する。

## 8. 検証状況

本手順は過去のローカルビルド記録と現行リポジトリに基づく。現行 master のクリーンビルドは未検証。修正済みソースの反映後に再検証する。GitHub Actions の導入は別作業とする。

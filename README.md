# VoiceNote

[![Build and Release](https://github.com/denpadokei/VoiceNote/actions/workflows/build-and-release.yml/badge.svg)](https://github.com/denpadokei/VoiceNote/actions/workflows/build-and-release.yml)

マイクに入力された音量に応じてノートの表示を変化させる MOD です。静かなうちはノートがほとんど見えず、声を出すほどノートが見えるようになるため、声を出し続けないとプレイできない「酸欠」系の演出になります。

## 機能

- マイク入力の音量を毎フレーム取得し、直近 10 フレームの最大値でノートの表示を制御
- 音量が小さいときはノートをカットアウト（非表示）、大きいときは通常表示に近づける
- 通常ノートと BurstSlider のノートに適用
- マイクデバイスと感度（Gain）をゲーム内設定から変更
- NoodleExtensions を使用する譜面では無効化
- Ghost ノート（`NoteVisualModifierType.Ghost`）は対象外
- 設定で機能全体を無効化可能

## 動作環境

| 項目 | 内容 |
| --- | --- |
| Beat Saber | 1.47.0 |
| 依存 MOD | BSIPA 4.3.6 / SiraUtil 3.2.0 / BeatSaberMarkupLanguage 1.12.5 / SongCore 3.15.3 |

## インストール

1. Beat Saber を 1.47.0 に合わせる (BSManager などのバージョン管理ツールを推奨)
2. BSIPA と上記の依存 MOD をインストールする
3. [Releases](https://github.com/denpadokei/VoiceNote/releases) から `VoiceNote-2.0.0-bs1.47.0.zip` をダウンロードし、`Plugins` フォルダをゲームフォルダへ上書きコピーする

## 使い方

1. ゲーム内の Mod Settings の **VoiceNote** を開きます。
2. **Device name** で使用するマイクを選びます。
3. **Gain** で感度を調整します。値が大きいほど小さな声でもノートが見えるようになります。
4. 譜面をプレイし、マイクに向かって声を出すとノートが表示されます。無音に近い状態ではノートが見えなくなります。

マイクの選択と Gain はプレイ開始時に読み込まれるため、変更は次のプレイから反映されます。

## 設定

設定は `UserData/VoiceNote.json` に保存されます。

| 項目 | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| Enable | bool | true | 機能全体の有効／無効 |
| MicrophoneDeviceName | string | 最初のマイク | 使用するマイクデバイス名 |
| Gain | int | 10 | マイク音量に掛ける感度 |

## ビルド

```powershell
git clone https://github.com/denpadokei/VoiceNote.git
cd VoiceNote
dotnet build .\VoiceNote\VoiceNote.csproj -c Release
```

`BeatSaberDir` に Beat Saber のインストール先を設定すると、ゲームの参照アセンブリを解決できます。

GitHub Actions の `build-and-release.yml` が push ごとにビルドし、`X.X.X` 形式のタグを push するとリリースを作成します。

## ライセンス

MIT License（`LICENSE.txt`）。

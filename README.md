[한국어](README.ko.md) | [English](README.en.md) | **日本語**

# TSMP Codec Luma4

Luma4 は TSMP の標準 codec です。豊富な色情報に依存せず、輝度ベースのシンボルで TSMP データを記録するため、セットアップが簡単で安定したデコード経路の基準 codec として使えます。

TSMP を初めて導入する場合やストリーム経路を確認する場合は、まず Luma4 を使用してください。

## 特徴

- TSMP 標準 codec
- 色への依存が少なく、デコード経路が単純
- VRChat カメラ キャプチャ、OBS、Spout などの映像経路で確認しやすい基準パターン
- `TSMPSetup` の Codec タブで自動検出

## 要件

- TSMP Core: https://github.com/kibalab/TSMP-Core
- Unity 2022.3
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- VRChat ワールドで使用する場合のみ VRChat Worlds SDK 3.9.0 以降が必要

## インストール

VRChat Creator Companion で VPM リポジトリを追加します。

```text
https://vpm.kiba.red/index.json
```

VCC の Settings → Packages で **Show Pre-Release Packages** を有効にし、Luma4 1.1.1-beta.1 を選びます。上記のベータ依存パッケージも VPM がインストールします。

通常の Unity では、UPM の **Add package from disk** で Core 1.2.0-beta.1 とこのパッケージをインストールします。VRCSDK/UdonSharp は不要です。両環境で同じ Controller プレハブと自動セットアップを使用します。

## 使い方

1. Core パッケージの `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` をシーンに配置します。
2. `TSMPSetup` の Codec タブで `Refresh Codecs` を押します。
3. `Luma4` を選択します。
4. 入出力設定を確認します。コンポーネントとバインディングは自動準備され、`Apply Setup` で手動更新することもできます。

## リリース状態

[Luma4 1.1.1-beta.1](https://github.com/kibalab/TSMPCodec-Luma4/releases/tag/v1.1.1-beta.1)にはベータ版 Core でコンパイルした Udon プログラムが含まれます。直前の正式版は [Luma4 1.1.0](https://github.com/kibalab/TSMPCodec-Luma4/releases/tag/v1.1.0) です。

## ライセンス

MIT License. Copyright (c) 2026 KIBA_Labs.

## 準備 API の互換性

このリリースには Core 1.2.0-beta.1 のコーデック準備・出力 API が必要です。コーデックをインストールする前に Core を更新してください。準備マテリアルがない場合は従来のシェーダー経路を使用できますが、互換性のない Core API を補うことはできません。

UPM と VPM はどちらも上記のベータ版を指定します。ローカルまたは Git からインストールする場合は、プロジェクトの依存関係に Core を直接指定してください。VRChat Worlds SDK は VPM のみの依存関係です。

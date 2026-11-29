# TSMP Codec Color256

TSMP 用の Color256 codec パッケージです。制限された色シンボルを使い、Luma4 より高い payload 密度と明確なデコード判定を両立します。

## 要件

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat で使用する場合のみ Worlds SDK 3.9.0 以降が必要です。通常の Unity には不要です。

通常の Unity では、Unity Package Manager の **Add package from disk** で Core 1.2.0-beta.1、Luma4 1.1.1-beta.1、Color256 2.2.0-beta.1 の `package.json` を順に追加します。

## 使い方

TSMP Core と一緒にこのパッケージをインストールし、Core の `Samples/TSMPController.prefab` をシーンに配置します。その後、`TSMPSetup` の Codec タブで `Color256` を選択します。設定は自動適用され、SDK の有無で操作手順は変わりません。

### 受信時のサンプリング

`Use Bilinear 4` は既定でオフです。対応する TSMP Core と組み合わせ、入力テクスチャが指定解像度と一致し、サンプル範囲が 4×4 のときだけ、16 点の平均を 4 回のバイリニアサンプリングで求めます。それ以外は従来どおり各点を読み取ります。
キャリブレーション LUT は従来どおり Robust Refine モードだけで使用します。

## リリース状態

[Color256 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-Color256/releases/tag/v2.2.0-beta.1)ではネイティブ送信時にフレームバッファを再利用します。直前の正式版は [Color256 2.1.0](https://github.com/kibalab/TSMPCodec-Color256/releases/tag/v2.1.0) です。

## 準備 API の互換性

このリリースには Core 1.2.0-beta.1 のコーデック準備・出力 API が必要です。コーデックをインストールする前に Core を更新してください。準備マテリアルがない場合は従来のシェーダー経路を使用できますが、互換性のない Core API を補うことはできません。

UPM と VPM はどちらも上記のベータ版を指定します。ローカルまたは Git からインストールする場合は、プロジェクトの依存関係に Core と Luma4 を直接指定してください。VRChat Worlds SDK は VPM のみの依存関係です。

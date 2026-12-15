# Latent Voice: Fire sample for Unreal Engine

An Unreal Engine 5.8 project for the Mac and Windows (Windows is a preview): say ファイア and a campfire lights and flares up, higher when you say it loudly; say ストップ and it goes out. Hold ウィンドー (ウィンドーーー) and mist gathers on the ground; then say ブロウ and the wind blows it away and the fire dips.

This repository has the sample only. The plugin comes from the developer portal. Add it before you open the project.

## What you need

- A Mac with Apple silicon, or a Windows PC (x64; a preview). Intel Macs are not supported.
- Unreal Engine 5.8 and the Latent Voice Unreal plugin 0.5.0 or later.
- On a Mac, Xcode; on Windows, Visual Studio with the C++ tools. Each in a version that Unreal Engine 5.8 supports.
- This is a C++ project: the plugin comes as source and is built with it.
- A folder path with ASCII letters only. Spaces are fine.

## Try it

1. Clone this repository.
2. Sign in to the developer portal, download the Unreal plugin, and create an AccessKey for **サンプルプロジェクト(焚き火)**. The sample's words belong to that project.
3. Unpack the plugin so that `Plugins/LatentVoice/LatentVoice.uplugin` exists in this folder.
4. Open `FireUnreal.uproject`. When it asks to rebuild the missing modules, choose **Yes**.
5. Open **Tools > Latent Voice > SDK のセットアップ**, paste the key and press **セットアップ**. The files go to `Content/LatentVoice/` and stay out of version control.
6. Press **Play**, allow the microphone, and say ファイア, then ストップ. Hold ウィンドー, then say ブロウ. On Windows, allow microphone access in Settings, under Privacy & security. The first start needs the network for the license check.

To package a game of your own, see the plugin's `Install.md`.

## The sample

The level is `Content/Fire/FireMap`. The Blueprints are in `Content/Fire/Blueprints`.

The words are set in two places: in **Tools > Latent Voice > Words（単語とレベル）** for the level, and on **Voice Control** in **Details > Voice > Words**. The order there gives each word's number for the campfire: ファイア is 0, ストップ is 1, ウィンドー is 2.

## License

This sample is under the [MIT License](LICENSE). The plugin isn't part of this repository and has its own license.

The MIT License doesn't cover the sound. `SourceAssets/FireLoop.wav` and `Content/Fire/FireLoop.uasset`, made from it, are
[Steady Burning Fireplace Crackling 31](https://sfxmint.com/sounds/ambience-fireplace-31) from SFXMint, under CC0 1.0, and it's AI-generated.

Unreal Engine is a trademark of Epic Games, Inc. This sample is not made or endorsed by Epic Games.

---

# Latent Voice: Fire サンプル（Unreal Engine）

「ファイア」と言うと焚き火がついて炎が燃え上がり（大きな声なら高く）、「ストップ」と言うと消える、Mac と Windows 用の Unreal Engine 5.8 プロジェクトです（Windows はプレビュー）。「ウィンドー」と伸ばして言うと地面に霧が集まり、続けて「ブロウ」と言うと風が霧を吹き払い、炎がいったん小さくなります。

このリポジトリにはサンプルだけが入っています。プラグインは開発者ポータルから入手します。プロジェクトを開く前に追加してください。

## 必要なもの

- Apple シリコンの Mac、または Windows の PC（x64、プレビュー）。Intel Mac には対応していません。
- Unreal Engine 5.8 と Latent Voice Unreal プラグイン 0.5.0 以降。
- Mac では Xcode、Windows では Visual Studio（C++ のツール）。どちらも Unreal Engine 5.8 が対応するバージョン。
- C++ プロジェクトであること。プラグインはソースで提供され、プロジェクトと一緒にビルドされます。
- 英数字だけのフォルダーパス。スペースは使えます。

## 試す

1. このリポジトリをクローンします。
2. 開発者ポータルにログインし、Unreal 用プラグインをダウンロードして、**サンプルプロジェクト(焚き火)** の AccessKey を作ります。サンプルの単語はこのプロジェクトのものです。
3. プラグインを展開し、このフォルダーに `Plugins/LatentVoice/LatentVoice.uplugin` ができるように置きます。
4. `FireUnreal.uproject` を開きます。足りないモジュールを再ビルドするか聞かれたら、**Yes** を選びます。
5. **Tools > Latent Voice > SDK のセットアップ** を開き、キーを貼り付けて **セットアップ** を押します。ファイルは `Content/LatentVoice/` に入り、バージョン管理には含まれません。
6. **Play** を押し、マイクを許可して、ファイア、ストップ と話します。ウィンドー と伸ばして言ってから、ブロウ と言います。Windows では、設定の「プライバシーとセキュリティ」でマイクを許可します。初回は、ライセンスの確認にネットワークが必要です。

自分のゲームをパッケージ化するときは、プラグインの `Install.md` を見てください。

## サンプルの場所

レベルは `Content/Fire/FireMap`、Blueprint は `Content/Fire/Blueprints` にあります。

単語は 2 か所で設定します。レベルで聞き取る単語を **Tools > Latent Voice > Words（単語とレベル）** で、焚き火に渡す単語を **Voice Control** の **Details > Voice > Words** で設定します。Words の順番が単語の番号になります（ファイアが 0、ストップが 1、ウィンドーが 2）。

## ライセンス

このサンプルは [MIT ライセンス](LICENSE)（[参考訳](LICENSE.ja.md)）です。プラグインはこのリポジトリに含まれず、別のライセンスです。

音は MIT ライセンスの対象外です。`SourceAssets/FireLoop.wav` と、それから作った `Content/Fire/FireLoop.uasset` は SFXMint の
[Steady Burning Fireplace Crackling 31](https://sfxmint.com/sounds/ambience-fireplace-31) で、CC0 1.0 の AI 生成音です。

Unreal Engine は Epic Games, Inc. の商標です。このサンプルは Epic Games が作成・推奨したものではありません。

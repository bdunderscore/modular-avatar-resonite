**This project is under heavy development. API and save file compatiblity is not guaranteed.**

This package provides support for building NDMF/Modular Avatar avatars for resonite, including
automatic conversion of VRC physbones.

Currently supported:
* Conversion of VRCSDK viewpoint, viseme, physbone data
* Conversion of skinned and unskinned meshes
* Conversion of textures (including dynamically generated textures)
* Conversion of materials (including dynamic materials)
  * All materials are currently converted to XiexeToonShader
 
For more information, and installation instructions, please see [the documentation](https://modular-avatar.nadena.dev/dev/docs/experimental-features/resonite-support), and also refer to the installation instructions for [Modular Avatar itself](https://modular-avatar.nadena.dev/dev/docs/intro).

Note: Some NDMF plugins may not work correctly, especially if it requires VRChat SDK. Please see [`nadena.dev.ndmf.platform` API documentation](https://ndmf.nadena.dev/api/nadena.dev.ndmf.platform.html) to add platform declaration, if you are a plugin developer.

# 日本語版

**このプロジェクトは開発中です。APIやセーブファイルの互換性は保証されません。**

このパッケージは、Modular AvatarにResonite対応を追加するためのものです。
VRCの揺れもの設定の自動変換などにも対応しています。

詳しい情報とインストール方法については、[ドキュメンテーションページ](https://modular-avatar.nadena.dev/dev/ja/docs/experimental-features/resonite-support)にご参照ください。また、[Modular Avatar 本体のインストール方法にもご参照ください](https://modular-avatar.nadena.dev/dev/ja/docs/intro).

※VRChat SDKに依存しているプラグインなど、一部のNDMFプラグインは正常に動作しない可能性があります。あなたがプラグインの開発者である場合、[`nadena.dev.ndmf.platform` API documentation](https://ndmf.nadena.dev/api/nadena.dev.ndmf.platform.html) を参照してプラットフォーム宣言を追加することができます。

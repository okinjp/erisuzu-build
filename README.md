# erisuzu-build

エリすず用に、カスタムプラグインを組み込んだ Elythia の Docker image を GitHub Actions でビルドするためのリポジトリ。

- `.github/workflows/build-matrix-image.yml` を手動実行すると、上流 Elythia の reusable workflow (build-with-plugins) を呼んで、指定したプラグイン入りの bundled image を GHCR (`ghcr.io/okinjp/elythia`) に publish する。
- Elythia 本体への PR 用フォーク (okinjp/elythia) とは分けてある。

# ZARIGANI(リポジトリ名: rob-draft1)

日本の田んぼで、ザリガニになって逃げて生き延びる、ロブロックス(Roblox)のゲームの開発用リポジトリです。
Claude Code(AIの開発チーム)と一緒に、小さく作って育てます。

## 必要なもの
- Roblox Studio(制作ツール、無料)
- Rojo(コードとStudioをつなぐ同期ツール): https://rojo.space/
  - 版は `rokit.toml` で 7.7.1 に固定しています。Rokit(ツール管理ソフト、https://github.com/rojo-rbx/rokit)を入れて、リポジトリ内で `rokit install` を実行すると、同じ版が入ります。
  - Studio側のRojoプラグインも、同じ版(7.7.1)にしてください。
- Claude Code

## はじめかた
1. このリポジトリをパソコンにクローンする。
2. ターミナルで `rojo serve` を実行する。
3. Roblox Studioを開き、Rojoのプラグインから「Connect」を押す。
4. `src/` の中のコードが、Studioに自動で反映される。
5. Claude Codeを開き、`/agents` で scripter と reviewer が表示されることを確認する。

## 次にやること
1. `docs/game-concept.md` を埋めて、ゲームのコンセプトを決める。
2. 最初の機能の仕様書を `docs/specs/` に書く。
3. scripter に実装を頼み、reviewer に確認してもらう。

詳しいルールは `CLAUDE.md` を見てください。

# nyanko-power-tech-article

自作のオリジナルゲーム「にゃんこパワーウォーズ」の技術解説記事（Qiita 向け）の原稿リポジトリです。

- 記事本文: [article.md](article.md)（約 14,000 文字）
- 題名: フレームワークなしのバニラJSで作るタワーディフェンス ― AI（Claude Code + Codex）に作らせて Cloudflare Workers で公開するまで
- 対象のゲーム: https://nyanko-power-wars.shimanto.workers.dev/ （リポジトリ: shimanto/nyanko-power-wars）

## 記事の中身

1. ゲームの技術構成: フレームワーク・ビルドなしのバニラ JS（IIFE で分けた 5 ファイル、計 1,331 行）、Canvas 2D の戦場と DOM の HUD、requestAnimationFrame のループ、data.js にまとめた数値、WebAudio の効果音、localStorage のセーブ、カメラ追従
2. 作成プロセス: Muse が指示書を作り、Claude Code（Fable）が実装、Codex ImageGen が画像 14 枚、Playwright で確認と自動プレイ、PR → マージ
3. Cloudflare Workers: Static Assets による配信、Pages との違い、wrangler でのデプロイ
4. まとめ: AI に分担させるときのコツ

記事の技術的な記述は、ゲームのコード（コミット 554fbce）を読んで確かめています。

関連 Issue: #1

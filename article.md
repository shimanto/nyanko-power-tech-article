---
title: フレームワークなしのバニラJSで作るタワーディフェンス ― AI（Claude Code + Codex）に作らせて Cloudflare Workers で公開するまで
tags:
  - JavaScript
  - Canvas
  - CloudflareWorkers
  - ClaudeCode
  - 生成AI
---

# はじめに

横視点のタワーディフェンスゲーム「**にゃんこパワーウォーズ**」を作り、Cloudflare Workers で公開しました。自作のオリジナルゲームで、ブラウザだけで遊べます。

- 公開 URL: https://nyanko-power-wars.shimanto.workers.dev/

左の自陣からねこのユニットを出して、右の敵拠点を落とすゲームです。「にゃんこパワー」は時間がたつと貯まり、コストを払ってユニットを出します。ユニットは自分で前に進み、敵に当たると攻撃します。ステージは 5 つで、最後はボス戦です。ほかに、必殺技の「にゃんこ砲」、XP でユニットを強くする強化画面、1倍速/2倍速の切り替えとポーズがあります。

このゲームは、私が 1 行ずつ書いたものではありません。パーソナル AI エージェントの **Muse** が仕様を指示書にまとめ、**Claude Code** が実装し、**Codex** が画像を作り、**Playwright** で動作を確かめました。

この記事では、次の 3 つを書きます。

1. ゲームの技術構成（実際のコードから）
2. AI に作らせた手順
3. 公開に使った Cloudflare Workers（静的アセット配信）

# 1. ゲームの技術構成

## 使った技術：フレームワークもビルドもなし

| 項目 | 中身 |
| --- | --- |
| 言語 | HTML / CSS / JavaScript だけ（TypeScript は使わない） |
| フレームワーク・ライブラリ | **なし**。ゲームエンジンも UI フレームワークも npm パッケージも使わない |
| ビルド | **なし**。`package.json` もバンドラもない。`index.html` を開けば動く |
| 描画 | 戦場は **Canvas 2D**。メニュー・HUD・ボタンは **DOM** |
| 効果音 | **Web Audio API** でその場で合成する（音声ファイルは 0 個） |
| セーブ | `localStorage` |
| 画像 | 14 枚（PNG 12 枚＋JPEG 2 枚）。すべて AI で生成 |
| 公開 | Cloudflare Workers の静的アセット配信（`wrangler.jsonc` だけ） |

ファイル構成と行数です（`wc -l` で数えました）。

```text
nyanko-power-wars/
├── index.html        137 行  画面（タイトル・ステージ選択・強化・戦闘・結果）を全部持つ
├── css/style.css     170 行
├── js/
│   ├── data.js        70 行  ユニット・敵・ステージ・強化の数値
│   ├── audio.js       73 行  WebAudio の効果音
│   ├── save.js        54 行  localStorage のセーブ
│   ├── game.js       593 行  戦闘エンジン（更新と Canvas 描画）
│   └── ui.js         234 行  画面の切り替え・HUD・強化画面
├── assets/           画像 14 枚（合計 約 1.6MB）
├── wrangler.jsonc    Workers の設定
└── .assetsignore     配信しないファイルの一覧
```

HTML・CSS・JS を合わせて **1,331 行**（JS は 1,024 行）です。

### 「モジュール分割」は ES Modules ではない

JS は 5 つのファイルに分けていますが、`import` / `export`（ES Modules）は使っていません。普通の `<script>` タグを順に読み込みます。

```html
<script src="js/data.js"></script>
<script src="js/audio.js"></script>
<script src="js/save.js"></script>
<script src="js/game.js"></script>
<script src="js/ui.js"></script>
```

どのファイルも、**すぐに実行する関数（IIFE）** で中身を包み、外に見せたいものだけを 1 つのグローバル定数にして返します。昔からある「モジュールパターン」です。

```js
// js/audio.js（抜粋）
'use strict';
const Sound = (() => {
  let ctx = null;   // 外からは見えない
  // ...
  return { unlock() { ... }, spawn() { ... }, hit() { ... } };
})();
```

こうしてできるグローバルは `DATA`・`Sound`・`Save`・`Game` の 4 つだけです。`ui.js` は何も返さない IIFE で、イベントをつなぐ役目だけを持ちます。依存の向きは `data → audio → save → game → ui` の一方向で、`<script>` の並び順がそのまま依存の順になります。ES Modules と違って `file://` で直接開いても CORS エラーにならないので、「`index.html` を開くだけで遊べる」状態を保てます。

## 画面は DOM、戦場は Canvas

画面の切り替えは、`index.html` の中にある `<section class="screen">` のうち 1 つに `.active` を付けるだけです。

```js
function show(id) {
  $$('.screen').forEach(s => s.classList.toggle('active', s.id === id));
}
```

戦闘画面では、真ん中の `<canvas id="game-canvas" width="1600" height="900">` にだけ Canvas 2D で描きます。お金の表示、ユニットのボタン、クールダウンの表示、にゃんこ砲のゲージは DOM の要素で、`style.height` の割合を毎フレーム書き換えています。ボタンは押しやすさ（タップ、`disabled`、CSS の見た目）が大事なので DOM に、たくさんのユニットが動く戦場は Canvas に、と分けています。

## ゲームループ：requestAnimationFrame と「2倍速は2回更新」

ループは `requestAnimationFrame` で、**更新（update）と描画（render）を分けて**います。

```js
function loop(ts) {
  rafId = requestAnimationFrame(loop);
  if (!state) return;
  if (!lastTs) lastTs = ts;
  let dt = Math.min(0.1, (ts - lastTs) / 1000);   // 最大 0.1 秒で止める
  lastTs = ts;
  if (!state.paused && !state.ended) {
    const steps = state.speed;                    // 1 か 2
    for (let i = 0; i < steps; i++) update(dt);
  }
  fitCanvas();   // カメラ
  render();      // 描画は 1 回だけ
  if (callbacks.onUpdate) callbacks.onUpdate(hudInfo());
}
```

ポイントは 3 つです。

- **経過時間 `dt` で動かす**。速さは「px/秒」で決めてあり、モニターのリフレッシュレートが違っても同じ速さで動きます。
- **`dt` は 0.1 秒までに抑える**。タブを戻したときなどに大きな `dt` が来ても、ユニットが一気にワープしません。
- **2倍速は、同じ `dt` で `update()` を 2 回呼ぶ**だけです。`dt` を 2 倍にすると当たり判定を飛び越すことがありますが、この方法ならその心配がありません。描画は 1 回のままです。

ポーズは `state.paused` で `update()` を止めるだけで、`render()` は動き続けます（暗い幕と「ポーズ中」の文字を描くため）。さらに `visibilitychange` を見ていて、**タブが隠れたら自動でポーズ**します。

## ユニット：状態が 4 つのステートマシン

味方も敵も、同じ `Unit` クラスです。`team` が `'player'` か `'enemy'` かで向き（`dir = ±1`）を変えるだけなので、移動・攻撃・距離の計算は 1 つのコードで済みます。

状態は `walk`（歩く）→ `attack`（攻撃）→ `kb`（ノックバック）→ `dead`（倒れた）の 4 つです。

- **walk**: 射程の中に敵か敵拠点があれば `attack` へ。なければ `speed × 6` px/秒で進む
- **attack**: 攻撃間隔 `interval` の **45% の時点でダメージを与える**（ため→振り下ろし）。間隔が終わったら `walk` に戻り、また相手を探す
- **kb**: HP が「最大 HP ÷ ノックバック回数」減るごとに、0.45 秒だけ後ろに下がる。重いユニットほど回数が少なく、なかなか下がりません
- **dead**: 0.5 秒かけて透明になってから消える

`area: true` のユニットは、射程の中の相手全員に当たる範囲攻撃です。`heal` を持つユニット（回復ねこ）は、攻撃の代わりに、射程の中にいる自分以外の味方を回復します。

描画では、歩くときの上下の揺れ、攻撃のためで縦に伸びる・振り下ろしで横につぶれる、という小さな伸び縮み（スクワッシュ＆ストレッチ）を `ctx.scale()` で付けています。画像は 1 キャラ 1 枚の静止画ですが、これだけで動いて見えます。

## データ設計：数値は data.js に全部まとめる

ゲームバランスに関わる数値は、すべて `js/data.js` にあります。ロジック（`game.js`）には「ねこ兵」のような具体名は出てきません。

```js
// 味方ユニット（配列。並び順＝ボタンの順＝キーボードの 1〜6）
{ id: 'archer', name: '遠距離ねこ', img: 'cat_archer', cost: 250, hp: 130, atk: 55,
  speed: 10, range: 320, interval: 2.2, cooldown: 6, kb: 3, size: 125, w: 60, area: true, ... },

// 敵（id をキーにしたオブジェクト。ステージから名前で引くため）
dragon: { id: 'dragon', name: 'ドラゴン王', hp: 5000, atk: 300, ..., area: true, boss: true },
```

ステージの敵の出方は、時間割（`spawns`）として書きます。

```js
{ id: 5, name: 'ドラゴンの城', baseHp: 12000, mult: 2.2, xp: 2000, boss: true,
  spawns: [ { type: 'rat',  first: 1,  every: 4 },
            { type: 'crow', first: 6,  every: 6 },
            { type: 'boar', first: 20, every: 25 },
            { type: 'dragon', onBaseHit: true, count: 1 } ] },
```

- `first` 秒後に最初の 1 体、その後は `every` 秒ごと（`count` があればその数まで）
- `onBaseHit: true` は、**敵拠点が初めてダメージを受けたとき**に出てきます。ボスは「拠点を叩くと目を覚ます」仕組みです
- `mult` はステージごとの敵の強さの倍率で、HP と攻撃力にかかります
- 時間がたつほど出現の間隔が短くなります（`Math.max(0.5, 1 - time / 400)` を掛けるので、最短で半分）

強化の計算式も `data.js` にあります。ユニットは 1 レベルごとに HP と攻撃が +15%（`1 + 0.15 * (lv - 1)`）、次のレベルに必要な XP は `150 * lv^1.5` です。バランスを変えたいときは、このファイルだけを直せば済みます。

## 効果音：Web Audio でその場で作る（ファイル 0 個）

効果音は `audio.js`（73 行）で、オシレーターとノイズを組み合わせて作ります。部品は 2 つだけです。

```js
// 音程のある音：オシレーター＋音量を指数関数で下げる（＋音程を滑らせる）
function tone(freq, dur, type = 'square', vol = 0.5, slide = 0, delay = 0) { ... }
// 打撃音・爆発音：ランダムな値のバッファ → ローパスフィルター → 音量を下げる
function noise(dur, vol = 0.4, freq = 1000, delay = 0) { ... }
```

この 2 つを組み合わせて、出撃・命中・回復・ノックバック・撃破・コイン・にゃんこ砲・勝利・敗北など 12 種類の音を作っています。たとえば勝利のファンファーレは、`[523, 659, 784, 1047]`（ド・ミ・ソ・ド）の三角波を 0.14 秒ずつずらして鳴らすだけです。

ブラウザの自動再生の制限に引っかからないよう、`AudioContext` は**最初の `pointerdown` か `keydown` で作る（または `resume()` する）**ようにしています。全部の音はマスターの GainNode（音量 0.35）を通り、ミュートは `tone()` / `noise()` の最初で処理を飛ばすだけです。

## セーブ：localStorage と「足りない項目は初期値で埋める」読み込み

```js
const KEY = 'nyanko-power-wars.save.v1';
// 中身: { xp, units: {basic: 1, ...}, upgrades: {wallet: 1, ...}, cleared: [1, 2], muted, bestTimes: {1: 83.2} }
```

- キーの名前に `v1` を入れ、いつか形を変えるときに古いデータと分けられるようにしています
- 読み込むときは、**初期値に保存済みの値を `Object.assign` で重ねます**。あとからユニットや強化の項目を足しても、古いセーブに無い項目は Lv1 で埋まります
- `JSON.parse` と `localStorage` は `try/catch` で囲み、壊れたデータやプライベートモードでもゲームは止まりません

## カメラ追従：縦向きのスマホではズームして先頭を追う

戦場は横長（論理サイズ 1600×900）です。スマホを縦に持つと全体がとても小さくなるので、`fitCanvas()` で画面の縦横比を見て切り替えます。

- 横幅 ÷ 高さが **1.25 未満**なら縦向きとみなし、**1.7 倍にズーム**。Canvas の論理的な高さも、画面の比率に合わせて最大 1600 まで伸ばす
- カメラは**いちばん前にいる味方の 200px 先**をねらい、毎フレーム差の 8% ずつ近づく（`cam.x += (target - cam.x) * 0.08`）。急に飛ばず、なめらかに追います
- 指でドラッグすると手動でスクロールでき、その後 **3 秒**は自動追従を止める

描画のはじめに `ctx.scale(zoom)` → `ctx.translate(-cam.x, -cam.y)` をかけ、ユニットの描画はワールド座標のまま書けるようにしています。経過時間やポーズの表示は `ctx.restore()` の後に描くので、カメラが動いても画面上の同じ場所に出ます。

## そのほかの細かいところ

- **画像の読み込み**: `Promise.all` で全部の画像を読み終えてから「ステージ選択」ボタンを出します。読めない画像があっても `onerror` で先へ進み、描画では色の付いた四角を代わりに出すので、ゲームは止まりません
- **にゃんこ砲**: ゲージは味方の攻撃（攻撃力 × 0.02）と時間で貯まります。撃つと画面にいる敵全員にダメージを与えてノックバックさせ、敵拠点にも半分のダメージが入ります
- **奥行き**: ユニットごとに少しずつ Y をずらし（6 段階）、ずれの順に並べ替えてから描くので、重なっても自然に見えます

# 2. 作成プロセス：AI に分担させる

## 役割分担

| 役割 | 担当 |
| --- | --- |
| 企画・仕様・指示書 | **Muse**（パーソナル AI エージェント） |
| 設計・実装・デプロイ・報告 | **Claude Code**（モデル: Fable `claude-fable-5-1`） |
| 画像 14 枚 | **Codex** の画像生成（ImageGen） |
| 動作確認・バランス確認 | **Playwright**（Claude Code がスクリプトを書いて実行） |
| 最後の確認 | 人間 |

## 指示書（task.md）を渡して、あとは任せる

Muse は、作るものを 1 つの指示書 `task.md` にまとめました。書いたのはおもに次のことです。

- **担当**: 実装は Claude Code、画像は Codex の ImageGen（`codex exec` で頼む）
- **守ること**: 既存のゲームの素材・名前・キャラクターは使わず、オリジナルとして作る。トークンなどの認証情報は読まない・記録しない
- **成果物**: ローカルのフォルダ、GitHub の private リポジトリ、Workers での公開、デスクトップのショートカット、`REPORT.md`
- **仕様**: 味方 6 種以上、敵数種＋ボス、3 ステージ以上、にゃんこ砲、XP 強化（localStorage）、倍速・ポーズ、スマホ対応、WebAudio の効果音
- **進め方**: 画像生成 → 実装（`node --check` で構文確認）→ 確認 → commit → PR → merge → デプロイ → 200 の確認 → 報告
- **正直に書くこと**: 詰まったら代替案と一緒に `REPORT.md` に書く。完了を偽らない

この指示書を、Windows のタスクスケジューラから起動するスクリプトで、そのまま Claude Code に渡しています。

```powershell
Get-Content task.md -Raw | claude -p --dangerously-skip-permissions *>> run.log
```

`claude -p` は、対話せず 1 回だけ実行するモードです。人が横で見ていなくても、最後まで進めて `REPORT.md` を残すことを前提にしています。

## 画像は Codex ImageGen で 14 枚

Claude Code は、画像 1 枚ごとにプロンプトのファイルを作り、`codex exec` に渡して Codex に生成させました。プロンプトには、毎回同じ「画風の指定」（太い茶色の輪郭・フラットな塗り・ちびキャラの体型）を入れ、14 枚の絵柄をそろえています。さらに「PIL や SVG などのコードで描くのは禁止。必ず画像生成ツールを使う」と書いています。

- 1 枚あたり約 4 分。5 枚と 8 枚に分けて並列に生成し、14 枚とも作り直しなし
- 生成後に Claude Code が余白を切り取り、キャラクターは 320px に縮小（合計 約 1.6MB）
- 敵は左向きにそろえる必要があり、右向きで出てきた 1 枚は左右を反転
- タイトル画像には文字を入れず、タイトルの文字は HTML と CSS で重ねています

## Playwright で自動確認

Claude Code は Playwright（Chromium）の確認スクリプトを自分で書き、**ローカルと公開 URL の両方**で実行しました。

- タイトル → ステージ選択 → 戦闘（出撃・2倍速・ポーズ・にゃんこ砲）→ 勝利（XP が増える・次のステージが開く・セーブされる）→ 強化 → 敗北、の流れ
- スマホの縦・横（390×844 / 844×390）
- `console` のエラーと警告、`pageerror`、`requestfailed`、**ステータス 400 以上のレスポンス**を全部集めて、0 件であることを確認

```js
page.on('console', m => { if (m.type() === 'error' || m.type() === 'warning') errors.push(...); });
page.on('pageerror', e => errors.push(...));
page.on('requestfailed', r => errors.push(...));
page.on('response', r => { if (r.status() >= 400) errors.push(`[http ${r.status()}] ${r.url()}`); });
```

公開 URL では、HTML・CSS・JS・画像が 200 を返し、配信しないはずの `README.md` と `wrangler.jsonc` が 404 になることも確かめています。

## 自動プレイでバランスを確かめる

「最後までクリアできるか」も Playwright で確かめました。ゲームの中の `Game`・`Save` はグローバルなので、`page.evaluate()` から直接さわれます。スクリプトは次のことをします。

1. セーブデータを書き換えて、調べたいステージを開放し、ユニットのレベルを決める
2. 2倍速にする
3. 0.4 秒ごとに簡単な作戦で操作する（パワー上限を上げる → タンクねこを 2 体 → 遠距離ねこを 4 体まで → 余れば重量級・回復 → ゲージが満タンで敵が 2 体以上ならにゃんこ砲）
4. 勝ったか負けたかを記録する

最初はステージ 3 が Lv1 では勝てなかったので、敵の倍率を 1.4 → 1.3 に下げ、カラスの出方を遅く、間隔を広くしました（ステージ 4 も 1.8 → 1.7）。最後は次のレベルで全ステージをクリアできることを確かめています。

| ステージ | クリアできたユニットのレベル |
| --- | --- |
| 1・2 | Lv1 |
| 3 | Lv2 |
| 4 | Lv5 |
| 5（ボス） | Lv7 |

「強化しながら進めば、最後までクリアできる」ことを、人が遊ぶ前に機械で確かめられました。

## 完了の条件は「PR をマージした」

指示書では、完了を「ローカルにコミットした」ではなく、**GitHub で PR を作ってマージした**ことと決めています。今回は `feature/game-v1` ブランチから PR #1 を作ってマージしました。PR の説明には、変更の中身と確認したこと（`node --check`、Playwright、自動プレイの結果）を書いています。あとから人が見たとき、「何を作り、何を確かめたか」が PR と `REPORT.md` だけでわかります。

# 3. Cloudflare Workers で公開する

## Workers とは

Cloudflare Workers は、Cloudflare の世界中の拠点（エッジ）でコードを動かすサーバーレスの環境です。コンテナや VM ではなく、**V8 の isolate** という軽い単位でコードを動かすので、起動が速いのが特長です。サーバーを用意する必要はなく、`wrangler` という CLI でデプロイします。

## 静的アセット配信（Static Assets）

Workers には、HTML・CSS・JS・画像などのファイルをそのまま配る **Static Assets** の機能があります。このゲームは**サーバーで動くコードを 1 行も書いていません**。`wrangler.jsonc` はこれだけです。

```jsonc
{
  // Cloudflare Workers の静的配信（ビルド不要。リポジトリ直下をそのまま配信する）
  "name": "nyanko-power-wars",
  "compatibility_date": "2026-11-29",
  "assets": {
    "directory": "./",
    "html_handling": "auto-trailing-slash",
    "not_found_handling": "404-page"
  },
  "workers_dev": true
}
```

- `main`（Worker のスクリプト）を書かず、`assets` だけを書いています。これで、ファイルを配るだけの Worker になります
- `assets.directory: "./"`: ビルドの出力先（`dist/` など）が無いので、**リポジトリのいちばん上をそのまま配ります**
- `html_handling: "auto-trailing-slash"`: `.html` を省いた URL で HTML を返す設定（既定値）。`/foo` は `foo.html` を、`/folder/` は `folder/index.html` を返し、`/foo/` は `/foo` へ、`/folder` は `/folder/` へ 307 でリダイレクトします
- `not_found_handling: "404-page"`: 無いパスは、いちばん近い `404.html` を 404 で返す（このゲームには `404.html` が無いので、ただの 404 になります）。`"single-page-application"` にすると `index.html` を 200 で返しますが、このゲームはそうしません
- `workers_dev: true`: `<Worker名>.<アカウントのサブドメイン>.workers.dev` で公開する

リポジトリのいちばん上を配るので、配りたくないファイルは `.assetsignore` で外します（書き方は `.gitignore` と同じです）。

```text
.git
.gitignore
wrangler.jsonc
README.md
node_modules
.wrangler
icon
```

デプロイしたあと、`/README.md` と `/wrangler.jsonc` が 404 になることを確かめています。

## デプロイの流れ

```bash
npx wrangler deploy
```

これだけで、指定したフォルダのファイルがアップロードされ、`https://nyanko-power-wars.<サブドメイン>.workers.dev/` で見られるようになります。独自ドメインは使わず、`workers.dev` のまま公開しました。このプロジェクトには `package.json` が無いので、`npx` で wrangler を呼ぶのが手軽です。CI から動かすときは、API トークンを環境変数（`CLOUDFLARE_API_TOKEN`）で渡せば、ログインの画面を出さずにデプロイできます。

## Pages との違いと使い分け

静的サイトなら Cloudflare Pages でも公開できます。大きな違いは次のとおりです。

| | Workers（Static Assets） | Pages |
| --- | --- | --- |
| 出発点 | Worker（サーバーで動くコード）に、ファイル配信を足したもの | 静的サイトの公開に特化したサービス |
| 設定 | `wrangler.jsonc` 1 つ | ダッシュボードの設定か `wrangler` |
| あとでサーバー処理を足す | 同じ Worker に `main` を書き足せばよい | Pages Functions（`functions/` フォルダ）で書く |
| URL | `*.workers.dev` | `*.pages.dev` |

公式の「Pages から Workers への移行ガイド」には、「特に書いていない限り、Pages でできることは Workers でもできる」とあり、Workers のほうが機能が広いと書かれています。一方で、Cloudflare で管理していないドメインを独自ドメインにする機能は Workers では使えず、ファイルの置き場所で URL が決まるルーティングや Pages Plugins は Workers では一部だけの対応です。違いは時期によって変わるので、使う前に公式ドキュメント（[Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)）で確かめてください。

## このゲームで Workers を選んだ理由

- **ビルドの無い静的サイトを、そのまま配れる**。`assets.directory: "./"` と `.assetsignore` だけで済み、ビルドの手順も出力フォルダも要りません
- **設定がファイル 1 つで、コマンド 1 つでデプロイできる**。AI エージェントがコマンドラインだけで最後まで進めるのに向いています。ダッシュボードを操作する手順がありません
- **あとでサーバーの処理を足せる**。ランキングなどを足すことになっても、同じ Worker にスクリプトを書き足すだけです
- **無料プランで足りる**。公式の料金ページに「静的アセットへのリクエストは無料・無制限（Requests to static assets are free and unlimited）」とあります。このゲームは Worker のスクリプトを持たず、配るのは HTML・CSS・JS と画像だけです。ファイル数は約 20、合計は 2MB 弱で、無料プランの上限（1 バージョンあたり 20,000 ファイル、1 ファイル 25 MiB）よりずっと小さく収まります（2026 年 12 月時点の[公式ドキュメント](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)による）

# 4. まとめ：AI に作らせるときのコツ

今回の分担は、**仕様と指示は Muse、実装は Claude Code、画像は Codex、確認は Playwright** でした。やってみてわかったコツを書きます。

1. **指示書に「完了の条件」と「正直に書くこと」を入れる**。「PR をマージしたら完了」「詰まったら REPORT.md に書く。完了を偽らない」と最初に決めておくと、人が見ていなくても、終わったかどうかを事実で判断できます。
2. **構成はできるだけ単純にする**。フレームワークもビルドも無い構成は、AI が書いたコードを人が読んで確かめやすく、`node --check` とブラウザだけで確認が終わります。バランスの数値を `data.js` に集めたので、「この数を変えて」という指示も出しやすくなりました。
3. **画像は「画風の指定」をそろえて別の AI に任せる**。毎回同じ画風の文をプロンプトに入れれば、14 枚でも絵柄がそろいます。コードで描いてごまかさないよう、禁止することも書いておきます。
4. **確認も AI に書かせ、機械で判断できる形にする**。コンソールエラーと 404 が 0 件か、自動プレイでクリアできるか。「動いたと思う」ではなく数字で残すと、報告を信じやすくなります。
5. **グローバルに見えるゲームの状態は、テストの入り口になる**。`Game.getState()` や `Save.get()` を Playwright から直接さわれたので、ステージの開放やレベルの変更を UI を操作せずにでき、自動プレイを短く書けました。

ブラウザの標準機能（Canvas・Web Audio・localStorage）だけで、タワーディフェンスは 1,300 行ほどで作れます。それを AI に分担させ、Workers で静的に配れば、インフラの手間もほとんどかかりません。

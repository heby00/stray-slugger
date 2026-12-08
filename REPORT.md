# GitHub Pages 用分割ビルド — STRAY SLUGGER (build 2026-12-04.24)

作成 2026-12-07（v3）。元ファイル `files/swords-magic-roguelike/index.html`（16,947,510 B）は変更していない。

v3 で直したこと: push の実際の上限はさらに低く、6.0 MB の単独 push で HTTP 413 になった。そこで**全ファイルを 3,500,000 B 以下**にした（実際の最大は 2,946,627 B）。
- 音声定数 `AUD` を2分割から**5分割**にした（assets1〜5.js）。
- index.html も 4.6 MB あったので、カード絵 `CARD_IMG` とスプライト `SPRITE_IMG` の中身を `assets_img.js` に移した。

## ファイル一覧（全ファイル 3,500,000 B 以下）

| ファイル | サイズ (B) | 内容 |
|---|---:|---|
| `index.html` | 2,927,485 | ゲーム本体。フォント・背景・敵・アイコンなどの画像は従来どおり埋め込み。`AUD`・`CARD_IMG`・`SPRITE_IMG` を組み立てる処理もここにある |
| `assets1.js` | 2,697,095 | 音声 1/5: BGM title, battle |
| `assets2.js` | 2,349,759 | 音声 2/5: BGM boss, town |
| `assets3.js` | 2,121,568 | 音声 3/5: BGM shadow, alchemy |
| `assets4.js` | 2,946,627 | 音声 4/5: BGM ending, climax_dragon |
| `assets5.js` | 2,213,233 | 音声 5/5: BGM climax_darkren, rest と効果音 32個 |
| `assets_img.js` | 1,695,398 | カード絵 `CARD_IMG`（42枚）とレンのスプライト `SPRITE_IMG`（17ポーズ） |
| `.nojekyll` | 0 | Jekyll を無効にする |
| `REPORT.md` | 約 6 KB | 本書 |

push 対象は上の9ファイル。8ファイル（REPORT.md 以外）は互いに依存しているので、同じビルドの組をそろえて置くこと。v2 の assets1.js / assets2.js と混ぜると動かない（ファイル名は同じだが中身が違う）。

sha256（先頭8桁…末尾8桁）: index.html `617a906a…6c4355a9` / assets1.js `75154816…fcca04e6` / assets2.js `7cb0b9ab…1a1be34e` / assets3.js `20b38648…1047252e` / assets4.js `87d89e89…60a1b90a` / assets5.js `4feb5f8b…58eff071` / assets_img.js `189702e5…03652931`

`paths.bin`・`paths1.bin`・`p.bin` は v2 のときのもので、更新していない（今回は不要とのこと）。push 対象には含めないこと。

## 分割方法（機械的・可逆）

スクリプト: `hidden_files/gh-pages-tools/split3.py`（push 対象外）。実行: `python3 -I split3.py <分割前index.html> <出力先> 3400000`（余裕をみて 3.4 MB を目標にした）。

1. **入力**: 分割前の gh-pages 版 index.html（16,947,699 B）。元ファイルの5行目の後に meta 3行と空行1行を入れて作った。これを v2 の split2.py にかけると、push 済みの v2 の index.html・assets1.js・assets2.js と**バイト一致**した。入力が正しいことはこれで確認した。
2. **音声**（v2 と同じ方式）: `/* AUDIO-BEGIN … */` ブロックの中の `const AUD = { bgm: {…}, se: {…} };` は、1曲・1効果音が1行になっている。その行を**行単位でそのまま**、元の順序のまま連続する区間に分けた。パート数は、全パートが上限に収まる最小の数を自動で選んだ（結果は5）。各 `assetsK.js` は切り出した行を `(self.__AUDP = self.__AUDP || []).push({ bgm: {…}, se: {…} });` で包んだだけ。index.html では元の `const AUD` の位置に結合式を置いた（v2 と同じ。最後に `self.__AUDP` を消す）。
3. **画像**（v3 で追加）: `const CARD_IMG = {` と `const SPRITE_IMG = {` から `};` までの間にあるエントリ行を、そのまま `assets_img.js` に移した。形は `(self.__GHIMG = self.__GHIMG || {}).CARD_IMG = {…元の行…};`。index.html では元の宣言の位置を `const CARD_IMG = (function () { const o = self.__GHIMG.CARD_IMG; delete self.__GHIMG.CARD_IMG; return o; })();` に置き換えた（SPRITE_IMG も同じ形）。中身は文字列リテラルだけなので、オブジェクトを作るタイミングが少し早まっても挙動は変わらない。前後のマーカーコメント（`CARDILL-BEGIN/END`、`SPRITE-BEGIN/END`）は残した。
4. **読み込み**: メインの `<script>` の直前に `<script src="assets1.js">` 〜 `assets5.js`、`assets_img.js` の6行を足した。どれも同期読み込みなので、書いた順に実行され、メインスクリプトより先に終わる。
5. **バイト列**: 各行のバイト列は変えていない。再エンコードも再圧縮もしていない。
6. **可逆性**: split3.py の中の assert で次を確認している。assets から元の `const AUD = {…};`、`const CARD_IMG = {…};`、`const SPRITE_IMG = {…};` を組み立て直して元の位置に戻し、script タグ6行を除くと、分割前ファイルと**バイト一致**する。

## 検証（http 配信: `python3 -m http.server`、Playwright/Chromium）

分割前の単一ファイル版も同じ方法で http 配信し、同じテストを流して比較した。

| 項目 | 分割版 v3 | 分割前（基準） |
|---|---|---|
| 既存 smoke（`tests/smoke_browser.js` の `file://` を http URL に差し替えただけの `smoke_http.js`） | **NG 0 / 130 項目、JSエラー 0件** | NG 0 / 130、JSエラー 0件（項目リストも同じ） |
| タイトル | title「STRAY SLUGGER ～異世界バット冒険～」、h1「STRAY SLUGGER」 | 同じ |
| ネットワーク | index.html と assets1〜5.js、assets_img.js がすべて 200（text/html, text/javascript）、サイズも一致。失敗リクエスト 0 | — |
| データの中身 | `CARD_IMG`・`SPRITE_IMG`・`AUD` の `JSON.stringify` とキー順をまとめた sha256 が基準と**一致**（`718a519b…`）。分割用のグローバル（`__AUDP`、`__GHIMG` の中身）は組み立て後に残っていない | — |
| 音声再生 | 「冒険を始める」を押すと AudioContext が running になり、タイトル曲（実音源）が流れる。BGM 10 / SE 32、デコード 34、realErr 0 | 同じ |
| フォント | DotGothic16 / Press Start 2P とも loaded | 同じ |
| コンソールエラー | 0 | 0 |
| タイトル画面のスクショ（時計・乱数シード固定、アニメーション無効、1440×900 と 390×844） | 基準と **PNG がバイト一致** | — |

ログ（`hidden_files/gh-pages-tools/`）: `smoke_split_v3.txt`、`smoke_base_v3.txt`、`net_split_v3.json`、`imgeq_v3.txt`（`imgeq.js`）、`detshot_v3.txt`

## 注意

- 元ファイル（`files/swords-magic-roguelike/`）は読み取りしかしておらず、変更していない。
- 1ファイルずつ push するなら、先に assets1〜5.js と assets_img.js を置き、最後に index.html を置くと、途中の状態が見えにくい。

## fb11 更新（2026-12-07、build 2026-12-04.24）

本体 index.html（16,949,189 B）に meta 3行＋空行を足した分割前ファイル（16,949,378 B）を split3.py で分割。assets1〜5.js・assets_img.js は .23 とバイト一致のため再pushなし。index.html のみ更新。http smoke NG 0/130・JSエラー0。

## fb18 更新（2026-12-08、build 2026-12-04.32、未push）

本体 index.html（17,007,250 B）の5行目の後に meta 3行を足した分割前ファイル `gh-pages-tools/pre_split_32.html` を split3.py（3.4MB）で分割した。assets1〜5.js・assets_img.js は .31 とバイト一致。**変わったのは index.html だけ**（2,992,005 B、md5 56f1dcf9c3ff5652e0c57da26c0fdbe7）。http smoke（`gh-pages-tools/fb18/smoke_http_32.js`）は NG 0/130・JSエラー 0。push は監督側（承認待ち）。push するのは index.html の1ファイルだけ。

## title_hires 更新（2026-12-09、build 2026-12-04.33）

タイトル統合3件（高解像度背景・採用顔アイドル立ち絵・「異世界バット冒険」文言削除）。本体 index.html（17,145,142 B）の5行目の後に meta 3行を足した分割前ファイル `gh-pages-tools/pre_split_33.html` を split3.py（3.4MB）で分割。変わったのは index.html（3,099,885 B、md5 79337169aaecba2f49aee77de463315d）と assets_img.js（1,718,950 B、md5 9b48f57cbe6d9adda898467927043657）の2ファイル。assets1〜5.js は .32 とバイト一致。http smoke は NG 0/130・JSエラー 0、配信 BUILD_NO .33 を確認。

# Z80 オセロ AI プロジェクト (RVS8)

Super AKI-80 (TMPZ84C015 / 10MHz) で動作するオセロ AI。Z80 アセンブラ実装。
第7回自作CPU大会 (2026-05-09) 出場作品。

## ドキュメント全体構成 ★最初に読む

このファイルは**入口**。日常的に必要な情報だけを置き、詳細は個別ファイルに分けている。

| ファイル | 記録している内容 | いつ読むか |
|---|---|---|
| **CLAUDE.md**（本ファイル） | 作業対象、開発フロー、ハード仕様、Git規約、現在の最優先タスク | 毎回 |
| [docs/PITFALLS.md](docs/PITFALLS.md) | 既知の注意事項（レジスタ破壊・オーバーフロー・インデックス計算の罠） | **アセンブラを書く前に必ず** |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 版の系譜、実装済み機能、評価式、POS_WEIGHT テーブル、処理時間実測値、ROM化構成 | 仕様を確認するとき |
| [docs/REFERENCE.md](docs/REFERENCE.md) | 関数リファレンス（入出力・破壊レジスタ）、RFCT000 命名規則 | 既存関数を呼ぶ・名前を決めるとき |
| [docs/TODO.md](docs/TODO.md) | TODO 一覧（消化済み含む） | 次の作業を決めるとき |
| [DEVLOG_RVS8.md](DEVLOG_RVS8.md) | 詳細な時系列の開発ログ（変更・実機計測・バグ調査・大会報告） | 経緯を追うとき／作業後に追記 |
| [README.md](README.md) | 公開用のプロジェクト概要 | 対外的な説明を書くとき |
| `README.local.md` | ローカル専用メモ（Git 管理外・非公開） | 些末なメモを書くとき |
| `asm/FLOW.md` | 制御フロー図。※ MM2_AB_EG 時点で更新停止、行番号は当てにしない | 参考程度 |

**記録の使い分け**: 経緯・実測値は DEVLOG に追記 → 確定した仕様・規約・TODO は
CLAUDE.md / docs 配下に反映。細かい内部メモは `README.local.md`（公開リポジトリには上げない）。

## 現在の状況（2026-11-29）

**2026-11-28「第8回 自作CPUを語る会」: 急きょ本戦に参加し、総当たりで 2勝0敗（対戦は4人。2勝とも相手のフリーズ・エラーによる）。
持参版は `RF150ROM`。**
**Z80 での大会参戦はこれで最後にする（ユーザー決定）。** `RF150ROM` が Z80 版の最終参戦版。改造の凍結は役目を終えた。
TODO 33/36/37・SF_NODE_CAP は大会向けの期限なし（手を付けるかは未定）。次の大会に向けた本命は自作4bit CPU。

以下は 11/21 までの経緯（詳細は DEVLOG）。

**✓ 2026-11-13 達成: RF150ROM（修正2件入り）を EPROM 単独起動で4局（先手2・後手2）、すべて終局。
2回パスによる終局も1局あり、石数で正しく勝敗判定。→ 11/28 に持っていく版は `RF150ROM` に決定。**
**凍結日は 11/26 に延期**（11/21 決定）。11/26 以降はバグ修正以外の改造をしない。閾値調整・TODO 36（完全読みの手の質）・SF_NODE_CAP は 12 月以降。

- 11/21: ブレッドボードから**基板＋スイッチを載せた台（3D プリンター製）に組み直し、動作確認済み**。Z80・Pico・液晶だけで単体動作。
  18650 バッテリー駆動・USB 電源駆動も確認済み。
- 11/26 までに余裕があれば: Pico の表示を磨く（例: ボタン入力に合わせて置く位置を赤い点で表示）。Z80 側に影響する可能性あり。未着手。

以下は 11/12 までの経緯（詳細は DEVLOG）。

**★喫緊の目標（達成）: 終盤でフリーズしないオセロであることを実機で確認すること。**
機能追加・性能向上（評価関数の質、ENDGAME_THRESHOLD 引き上げ等）はすべてその後に回す。

**期限: 2026-11-28「第8回 自作CPUを語る会」で希望者と対戦デモ（展示のみ・エントリー外）。**
**11/25 を目途にバグ修正を終え、持っていく版を決める。** 11/21 以降はバグ修正以外の改造をしない
（閾値の調整は 12 月以降）。全体の予定はルートの `F:\ClaudeCode\PLAN_2026Q4.md`。

- **最優先①: 2回パスでループから戻らないバグ**（2026-10-30 判明）。
  2026-11-09 にコード読みで原因候補を特定: `AIset` は全候補手のスコアが `NM_SCORE_MIN`(-8192) 以下だと
  何も打たずに戻り、`DoTurn` はそれを PASS と数えない → 人も打てないと無限ループ（大差で負けている終盤で起きる）。
  `asm/RFCT120_CP.ASM` に修正（`AS_ACCEPT`＝最初の合法手を無条件採用）。11/10 アセンブル（Errors 0）。
  11/12: 棋譜 K0008 で AI の Eval −8500 でも着手・正常終局（修正が働いた跡あり。人が打てない局面での2回パス終局は未確認）。
  同じ修正を `asm/RFCT150_CP.ASM`・`asm/RF150ROM.ASM` にも入れた（11/12）。
- 棋譜記録: Pico が `/kifu/` に自動記録 → `python/kifu_viewer.py` で再現（2026-11-09 実機確認済み）。
  棋譜の版名は Pico の `Z80_VER` を書き換え忘れると違う（K0011 は RFCT150_CP なのに RFCT120_CP と記録）。
- **最優先②: RFCT150 のフリーズ** — 2026-11-12 に主因を特定。RFCT150_CP の棋譜 K0011（相手パス直後、空き4の完全読みで停止）から、
  `EG_GetSaveAddr` が depth≥2 で BC を壊し `SF_HasMove` の着手が空打ちになって再帰が止まらないことが判明。
  **`asm/RFCT150_CP.ASM` で BC 保護に修正済み**。同日アセンブル（Errors 0）・実機2局（K0012/K0013）で完全読みを含め終局まで止まらず。
  RFCT150 作成時（5/3）からあるバグ。同日 `asm/RF150ROM.ASM` に2件の修正（AS_ACCEPT・BC 保護）を移植。
- ~~次の作業: RF150ROM をアセンブル → EPROM 書き込み → 実機確認~~ → 11/13 完了（4局終局・2回パス終局あり）。完全読みの手の質の不具合（TODO 36）は 12 月以降。
- **作業対象**: `asm/RF150ROM.ASM`（ROM起動版・修正2件入り）／`asm/RFCT150_CP.ASM`（モニタ経由で同じ修正・実機2局OK）／`asm/RFCT120_CP.ASM`（2回パスの修正のみ）／`asm/RFCT150.ASM`（大会出場版・未修正）
- 11/25 で直っていなければ RFCT120 を持っていき、2回パスの局面は手動で終局させる。
- フォールバック: `asm/RFCT120.ASM`（終盤完全読み無効の安全版・実機確認済み、2026-09-30 に終局まで再確認。ただし2回パスのバグあり）。
  `asm/RFCT120_CP.ASM` はその作業用コピー（2回パスの修正入り・アセンブル済み・実機で終局まで複数局確認）。
  → 詳細は [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) の「フォールバック版」節
- 確認が取れた後の課題: `SF_NODE_CAP` の実測決定（`python/measure_eg_nodes.py`）、
  評価関数の質向上（次回大会 2026年秋〜冬予定）、自作4bit CPU の完成

## 実コードの場所
`F:\ClaudeCode\Z80-Othello\asm\` 以下を絶対パスで参照・編集する
（旧パス `F:\oke\Z80\ASM\オセロ\` は参照しない）

**現在の作業対象: `RFCT150.ASM` / `RF150ROM.ASM`**
- `RFCT150.ASM`: RFCT120 + 終盤完全読み（AIset_EG/SearchFull, ENDGAME_THRESHOLD=4）有効化版。第7回自作CPU大会（2026-05-09）に出場。終盤完全読み発動時のフリーズは 2026-09-03 に原因の一つを修正したが、2026-09 上旬の実機確認でもフリーズした（原因調査中）。
- `RF150ROM.ASM`: RFCT150 の ROM（27C256）起動対応版。ORG 0000H + InitSIOA/InitCTC3 + RAM変数分離。実機確認済み。
- `RFCT120.ASM`: 安定版フォールバック（終盤完全読みなし）。現状維持。
- `RFCT100.ASM`: 参照用・編集しない。

大会出場版: `F:\ClaudeCode\Z80-Othello\asm\RFCT150.ASM`（ROM版: `RF150ROM.ASM`）

## 開発フロー（Python版を正とする）

AIロジックの変更は必ず **Python → 検証 → Z80移植** の順で行う。
Z80アセンブラで直接デバッグするより Python で先に確認する方がサイクルが速い。

```
1. python/othello_mm3_ab.py でロジックを変更・検証（A/Bテスト等）
2. 動作確認できたら asm/MM2_AB_EG.ASM に移植
3. アセンブル → 実機確認
```

### Python ↔ Z80 対応表

| Python (mm3_ab.py) | Z80 (MM2_AB_EG.ASM) | 備考 |
|---|---|---|
| `ai_choose_move()` | `AIset` / `AIset_EG` | 通常/終盤で切り替え |
| `negamax()` | `SearchFull` | 終盤完全読み |
| `eval_board()` | mm_score計算（AIset内） | 序盤/中盤/終盤切り替えは未移植 |
| `get_legal_moves_ordered()` | `CountAllFlips` ループ | Z80はPOS_WEIGHT順ソートなし |
| `apply_move()` | `ApplyMove` | Z80はB,C破壊に注意 |
| `count_flips()` | `CountAllFlips` | — |
| `count_mobility()` | `CountMobility` | Z80はAF破壊に注意 |
| `count_stable_stones()` | （未実装） | Phase2評価改善、Z80移植待ち |
| `POS_WEIGHT_V1` | `POS_WEIGHT` | Z80は正値のみ（byte制約） |
| `POS_WEIGHT_V2` | 移植不可（負値あり） | Python専用 |
| `EARLY_GAME` / `MID_GAME` 分岐 | （未実装） | Phase2評価改善、Z80移植待ち |

### Z80移植時の制約

- 評価値は **符号なし8bit (0-255)** が基本（depth-2通常探索）
- 負値・符号付き演算は終盤スコア（`SearchFull`）のみ使用可
- POS_WEIGHT_V2（負値テーブル）はZ80に移植できない → V1のまま維持
- `IXL`/`IXH` 非対応 → D/E レジスタで代替
- `LD r,(nn)` は A のみ有効

## ハードウェア仕様

| 項目 | 値 |
|---|---|
| CPU | TMPZ84C015-BF10 (Super AKI-80) |
| 外部クロック | 約20MHz → CGC(1/2) → CPU/CTC: 10MHz (1T = 0.1μs) |
| シリアル | SIOA: DAT=18H, CTL=19H |
| PIOA | DATA=1CH, CMD=1DH（D7: 計測トリガ出力） |
| PIOB | DATA=1EH, CMD=1FH（SW0-SW4: スイッチ入力, Mode3） |
| CTC | **利用不可**（Super AKI-80では動作しない） |

## 計測システム

```
Z80 PIOA D7 ──→ Pico GPIO15 → measureTimeWithZ80.py
Z80 SIOA  ──┬──→ PC ターミナル
            └──→ Pico UART → LCD盤面描画（gameDisplay.py・動作確認済み）
                             └→ 棋譜記録 /kifu/K0001.txt～（kifu_rec.py・2026-11-09 実機確認済み）
                                  → PC: python/kifu_viewer.py で1手ずつ再現
```

## Gitコミット

- コミットメッセージ形式: `[ファイル名] 変更内容の概要`
- ビルド成果物（.err .hex .lin .lst .sym）はコミットしない

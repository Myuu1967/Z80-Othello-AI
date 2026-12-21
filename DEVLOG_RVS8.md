# RVS8 オセロ AI 開発ログ

対象ハード: Super AKI-80 (Z80 10MHz)  
作業日: 2026-04-01 ～  
**ファイル系譜・関数仕様・TODO は CLAUDE.md を正とする**

---

## 運用ルール

- 新機能・バグ修正・設計変更時に更新（動作確認済みのものを記録）
- コミットメッセージ: `[ファイル名] 変更内容の概要`
- ビルド成果物（.err .hex .lin .lst .sym）はコミットしない

---

## 初期開発サマリー (2026-04-01〜04-20)

### ファイル進化 (各段階で実機確認済み)

| ファイル | 追加内容 | 処理時間 |
|---|---|---|
| RVS8_GREEDY | Greedy | — |
| RVS8_POSWEIGHT | POS_WEIGHT (手動設計) | — |
| RVS8_MINIMAX1(_16) | depth-1 minimax | — |
| RVS8_MM1_MOB | +モビリティ差評価 | ≈700ms |
| RVS8_PIOSW | PIOB スイッチ入力 | ≈700ms |
| RVS8_MM2_AB | depth-2 α-β | ≈2秒以下 |

### 主なバグ記録

- `ApplyMove` が B,C を破壊 → `PUSH BC` は必ず ApplyMove より前
- `CountMobility` が A を破壊 → `PUSH AF / POP AF` 必須
- CTC 利用不可（Super AKI-80 では全カウント 0）→ Pico 外部計測に移行

### 計測インフラ

PIOA D7 → Pico GPIO15 → measureTimeWithZ80.py でμs精度計測。  
SIOA → Pico UART → LCD（gameDisplay.py）で盤面描画。

### gameDisplay.py 主要機能（実機確認済み）

先後手選択 (Choose:)、AI手/人手/スコア/処理時間/評価値の5行表示、  
AI PASS / YOU PASS、GAME OVER + 勝者、リトライ (PB0)、投了 (PB5)、ログ再生。

---

## MM2_AB_EG 〜 MM2_AB_D3 (2026-04-15〜04-22)

### 終盤完全読み (MM2_AB_EG) — 凍結中

- SearchFull: negamax 再帰 + α-β、SF_ALPHA_TBL[depth] で depth 別 alpha 管理
- 主なバグ3点を修正（NEG(80H) オーバーフロー → 81H に変更、EG_BESTSCORE 退避漏れ等）
  - **NEG(80H) オーバーフロー詳細**: α の初期値（-INF）として 80H（8bit符号付き -128）を使用していたが、
    negamax では子ノードのスコアを符号反転して親に返す（`score = -SearchFull(相手)`）。
    Z80 の `NEG` 命令は `NEG(80H) = 80H`（-(-128) = 128 が 8bit に収まらずオーバーフロー）。
    結果として「相手にとって最悪の局面」を否定しても -128 のまま → α が更新されず
    α-β 枝刈りが誤って大量発火 → 探索がほとんどできない状態に。
    → **81H（-127）に変更**: `NEG(81H) = 7FH`（+127）と正しく反転するため問題なし。
- 閾値=1 でもフリーズ発生 → 原因不明のため凍結

### MM2_AB_MO 〜 MM2_AB_EV (2026-04-20)

- ムーブオーダリング追加 → 処理時間大幅短縮（体感）
- CountStable 実装（コーナー＋辺の連続石）
- フェーズ切り替え（EARLY/MID/LATE）+ mob/stable 重み付け評価

### MM2_AB_D3 — 大会用確定版 (2026-04-21〜04-22)

- depth-2/3 切り替え: 空き < D3_THRESHOLD(=25) → depth-3
- **実機計測: 先手・後手ともに処理時間4秒以下確認 → 大会用確定**
- GA最適化 POS_WEIGHT (optimize_weights.py, 2026-04-22):
  `corner=128, x_sq=1, near_x=36, center=1` が優勝値

---

## AT28C256 非互換問題 (2026-04-23)

27C256 と AT28C256 はピン非互換（ピン1: VPP vs A14、ピン27: A14 vs WE#）。  
Super AKI-80 ソケットに直挿し不可。改造コスト高のため AT28C256 を却下。  
**→ 27C256 EPROM（UV消去型）を使用する方針に確定。イレーサー・ライター手元にあり。**

---

## リファクタリング RFCT000〜003 (2026-04-24〜04-25)

### 背景

MM2_AB_BCUT.ASM で D2_MOB_MAX=2016 (大きすぎ) のため β-cutoff が dead code 化。  
`OD2_BETA = AI_BEST_SCORE - AMM_POS_W - 2016` が常に負 → cutoff 発火せず。  
同様に α-cutoff (AMM_BETA_SKIP) も未発火。コードの複雑さがデバッグ困難の根本原因と判断。

### 各ステップ

| ファイル | 内容 | 結果 |
|---|---|---|
| RFCT000 | 変数・ラベル・関数名リネーム + デッドコード削除 | アセンブル ✓ |
| RFCT001 | MOB_STABLE_CAP をフェーズ別3定数に分割 | アセンブル ✓ |
| RFCT002 | P2_ALPHA 初期値を OBS_SCORE_MAX(192) に修正 + depth-2 専用閾値追加 | アセンブル ✓ |
| RFCT003 | D3_THRESHOLD=20、評価値表示 (PrintDec4/Signed)、PB5 投了機能 | 実機確認 ✓ |

### RFCT002 実機テスト (2026-04-25)

残り25手付近で1回 4秒超え → D3_THRESHOLD を 25 → 20 に変更。

### RFCT003 動作確認

- TeraTerm: `Eval:XXXX` 毎ターン表示 ✓
- Pico LCD: 5行目に評価値表示 ✓
- PB5 押下 → `Game aborted.` → リトライ画面 ✓

---

## benchmark_vs.py 結果と AI強化方針 (2026-04-26)

| 対戦 | 結果 |
|---|---|
| V1/d2 vs V2/d2 | **V2/d2: 80%** |
| V1/d2 vs V1/d3 | V1/d3: 55% |
| V1/d2 vs V2/d3 | **V2/d3: 95%** |

**AI 強化の主因は深さより負値テーブル（V2）**。  
→ 符号付き POS_WEIGHT を Z80 に実装する方針に決定 → RFCT100 へ。

---

## RFCT100 AIコア再構築 (2026-04-26〜04-28)

### 設計方針

RFCT003 の 4段分割ループ（Ply2Best_D2/D3, Ply3Best, LeafEval）を廃止。  
**再帰 negamax（NegaMax 関数）+ 符号付き POS_WEIGHT** に全面置き換え。  
ゲーム制御・I/O・盤面操作等のインフラは流用。

### 探索構造

```
AIset:
  for pos in POS_ORDER:
    ApplyMove(AiSide)
    score = -NegaMax(HumSide)   ← 符号反転
    if score > NM_ROOT_SCORE: 採用

NegaMax(side):
  if NM_CALL_DEPTH == NM_TOTAL_DEPTH: return EvalLeaf(side)
  for pos in POS_ORDER:
    ApplyMove(side)
    child = -NegaMax(3-side)    ← 符号反転 (negamax の核心)
    if child > alpha: alpha = child
  return alpha
```

depth-2: NM_TOTAL_DEPTH=1 / depth-3: NM_TOTAL_DEPTH=2  
切り替え: 空き < D3_THRESHOLD(20) → depth-3

### EvalLeaf 評価式

```
EARLY (空き≥44): pos_diff + mob_diff×2 + stable_diff×4
MID   (空き≥12): pos_diff + mob_diff×2 + stable_diff×6
LATE  (空き<12):  stone_diff×100 + stable_diff×30

pos_diff = Σ(自石:+POS_WEIGHT) - Σ(相手石:+POS_WEIGHT)  (符号付きテーブル)
```

### 実装中のバグ・修正記録

| バグ | 原因 | 修正 |
|---|---|---|
| AI が手を指さない (Step4) | NM_SCORE_MIN=-255 不足（V2 負値で score < -255 が発生） | -32767 → 比較オーバーフロー |
| AI が手を指さない（続き） | score - NM_SCORE_MIN > 32767 → 符号ビット誤立ち | NM_SCORE_MIN=-512 (0xFE00) |
| 処理時間8秒・評価値おかしい | NM_SCORE_MIN=-2048 不足（mob/stable 追加後 max|score|≈2608） | -4096 (0xF000) に変更 |
| depth-2 で高すぎる正値が続く | ホライゾン効果（仕様）+ NM_SCORE_MIN 不足のコンボ | NM_SCORE_MIN 修正で一部解消 |

### POS_WEIGHT テーブル変遷

| 時期 | テーブル | 用途 |
|---|---|---|
| Step1 | V2 (corner=120, x_sq=-40) | 初期値 |
| Step6 | GA_D3 優勝 (corner=66, edge_ctr=44, x_sq=-45) | POS_WEIGHT_D3 |
| Step6 | GA_D2signed 優勝 (corner=114, x_sq=-54) | POS_WEIGHT_D2 (初期) |
| 2026-04-29 | GA_RFCT100 優勝 (corner=157, x_sq=-49, 内陸全負値) | POS_WEIGHT_D2 (廃止) |
| 2026-04-29 | **GA_D2S 優勝 (corner=114, x_sq=-54, 内陸正値)** | POS_WEIGHT_D2 (現行) |

### EvalLeaf mob/stable ウェイト変遷

| 変更 | mob_w | stable_w | 理由 |
|---|---|---|---|
| 初期 | ×12/8/4 | ×30/50/30 | Python 実装と同値 |
| 修正1 | ×3 | ×8/12 | pos_diff が支配されすぎ |
| 修正2 | ×1 | ×4/6 | d2 でコーナー誘い取り頻発 |
| **現行** | **×2** | **×4/6** | mob 項が小さすぎたため微増 |

---

## GA 最適化結果まとめ

### GA_D3 (optimize_weights.py, depth=3, 2026-04-26)

優勝: `[66, -32, -1, 44, -45, 22, 1, 10, 23, -29]`  
→ RFCT100 POS_WEIGHT_D3 に採用

### GA_D2signed (optimize_weights_d2signed.py, depth=2, 2026-04-27)

所要時間: 約38.4分。優勝 (101/560勝): `[114, -5, -16, -7, -54, -16, 7, 6, 2, -12]`  
→ RFCT100 POS_WEIGHT_D2 初期値として採用

### GA_RFCT100 (optimize_weights_rfct100.py, depth=2, mob×2/stable×4/6, 2026-04-29)

所要時間: 約51.6分（GA 35.7分 + トーナメント 15.9分）。12個体 1320ゲーム。

| 順位 | 勝数/1320 | 備考 |
|---|---|---|
| **1位** | **153** | `[157,-12,2,5,-49,-16,-4,-19,-15,-24]` ← **現行採用** |
| 3位 | 118 | GA_D2signed（旧値） |
| 12位 | 46 | GA_D3（depth-2評価関数には不適） |

```
POS_WEIGHT_D2 (現行):
  ;     A   B   C   D   E   F   G   H
  DEFB  157,-12,  2,  5,  5,  2,-12, 157  ; 1
  DEFB  -12,-49,-16, -4, -4,-16,-49, -12  ; 2
  DEFB    2,-16,-19,-15,-15,-19,-16,   2  ; 3
  DEFB    5, -4,-15,-24,-24,-15, -4,   5  ; 4/5
  DEFB    2,-16,-19,-15,-15,-19,-16,   2  ; 6
  DEFB  -12,-49,-16, -4, -4,-16,-49, -12  ; 7
  DEFB  157,-12,  2,  5,  5,  2,-12, 157  ; 8
corner=157、x_sq=-49、内陸マス全て負値が特徴
```

---

## RFCT100 実機対局観察・depth-2 分析 (2026-04-29)

### 対局ログ（AI=O）と動作確認

```
X:07 O:12  AI→C7  Eval:-134  (C6:X→O 1枚フリップ ✓)
X:06 O:14  人間→C2            (D3:O→X 対角1枚 ✓)
X:08 O:13  AI→B1  Eval:-50   (C2/D3/E4:X→O 対角3枚 ✓)
X:05 O:17
```

石数・フリップ数の整合 全て確認 → **negamax は正しく動作している**。

Eval 符号が負の理由: X が H1(コーナー=+157) を保有、O の石は内陸（負値マス）集中。  
石数で O が有利でも pos_diff は O が大幅マイナス（X の H1 だけで 157 点差）。

### depth-2 の本質的限界

depth-2 が選択する手:
```
max_AI手 [ min_相手手 [ EvalLeaf ] ]  ← 相手の最善応手まで折り込んだ minimax スコア
```

**防げるもの:** 「今打つと次の手で角を取られる」（1手後の脅威）  
**防げないもの:** 「n手後に角が取られる」「石数が多くなり合法手が枯渇する」

オセロ中盤の原則「石数多い = 相手の合法手が増える = 自分の合法手が減る」は  
EvalLeaf の `mob_diff×2` で部分的に捉えるが、depth-2 では2手後の mob しか見えない。

### 今後の改善方針

1. **α-β 枝刈り追加（TODO #24）** → 速度改善 → D3_THRESHOLD 引き上げ
2. D3_THRESHOLD を 20→30 程度に上げることで depth-3 の適用範囲を広げる
3. mob_diff の重みを上げることも検討（ただし GA で再調整が必要）

---

## NM_RECURSE バグ修正 (2026-04-29)

### 原因

`ApplyMove` 内で `TryDirCount` が `LD D,0` を実行するため、`ApplyMove` 返り時点で D=0。
その後の opponent side 判定コードが **D (=0) をそのまま参照** していた。

```asm
; 修正前 (バグあり)
CALL ApplyMove     ; D は TryDirCount の LD D,0 で破壊され D=0
LD   A,BLACK       ; A = 1
CP   D             ; 1 vs 0 → 常に NZ
JR   NZ,NMR_OPP_WHITE  ; 常にジャンプ
LD   D,WHITE       ; スキップ
NMR_OPP_WHITE:
LD   D,BLACK       ; 常に D=BLACK になる
```

### 影響

- **AI=BLACK** (HumSide=WHITE): 偶然正しく動作（opponent=BLACK が正解）
- **AI=WHITE** (HumSide=BLACK): 誤動作（opponent=WHITE のはず → BLACK を設定）
  → NegaMax が WHITE 側も BLACK として評価 → 評価符号が反転 → 最悪手を選択するに等しい動作

### 修正

`ApplyMove` 後に `NM_SIDE_TBL[depth]` から現サイドを再ロードして正しい opponent を設定。
RFCT100.ASM / RFCT120.ASM 両方に適用済み。

---

## RFCT100 v2 評価関数設計・GA スクリプト作成 (2026-04-29)

### 動機

depth-2 対局観察で「石を多く取る手が mob を下げる」問題を確認。  
中盤に石が多くなると相手の合法手が増え、自分の合法手が減る。  
mob_diff×2 では捉えきれない部分を **石数差ペナルティ** で補う。

### 新評価式 (optimize_weights_rfct100_v2.py)

```
EARLY (empty≥44): pos_diff + mob_diff×3 + stable_diff×4  - stone_diff×2
MID   (empty≥12): pos_diff + mob_diff×3 + stable_diff×6  - stone_diff×1
LATE  (empty<12):  stone_diff×100 + stable_diff×30  (変更なし)
```

`-stone_diff×w` = 自石が相手より多いほどスコアが下がる → 石の取り過ぎを抑制。  
`mob_diff` を ×2→×3 に強化（全滅リスクの安全なプロキシとして）。  
EARLY に比べ MID のペナルティを小さくして終盤移行を意識。

### ウェイト選択の根拠

| 項 | EARLY | MID | 理由 |
|---|---|---|---|
| mob_diff | ×3 | ×3 | mob は石数リスクの最も安全なプロキシ |
| stable_diff | ×4 | ×6 | 変更なし |
| stone_diff | −×2 | −×1 | 序盤は差が小さく影響軽微、中盤で緩める |

### 作成ファイル

`python/optimize_weights_rfct100_v2.py`  
- 初期集団の起点: GA_RFCT100_PARAMS（現行優勝値 `[157,-12,2,5,-49,-16,-4,-19,-15,-24]`）  
- 出力: `python/result2.txt` に結果記録済み

### GA v2 結果 (optimize_weights_rfct100_v2.py, 2026-04-29)

所要時間: 約52.6分（GA 40.8分 + トーナメント 11.8分）。20個体 900ゲーム。

| 順位 | 勝数/900 | 備考 |
|---|---|---|
| **1位** | **128** | `[114,-5,-16,-7,-54,-16,7,6,2,-12]` [GA_D2S] ← **現行採用** |
| 2位 | 111 | `[195,-16,-17,2,-3,-54,-16,-11,-2,-30]` |
| 4位 | 94 | `[157,-12,2,5,-49,-16,-4,-19,-15,-24]` [GA_RFCT100、廃止] |
| 8位 | 61 | `[66,-32,-1,44,-45,22,1,10,23,-29]` [GA_D3] |

**結果考察**: v2評価関数（石数差ペナルティ）では内陸マスに正値（inner=6, inner2=2）を持つ GA_D2S が最適。  
新しい GA 個体（corner=195〜207）は GA_D2S に届かなかった。  
→ RFCT100.ASM の POS_WEIGHT_D2 と POS_ORDER_D2 を GA_D2S 値に更新済み。  
→ `play_vs_ai.py` の POS_WEIGHT テーブルも同値に更新済み。

### ウェイト改訂 (2026-04-29 対人試験後)

ユーザーが play_vs_ai.py で対局し「強くなった」と確認したウェイトに更新:

| 項 | 初期案 | 対人試験後 |
|---|---|---|
| mob_diff (EARLY/MID) | ×3 | ×8 |
| stable_diff EARLY | ×4 | ×8 |
| stable_diff MID | ×6 | ×16 |
| stone_diff EARLY | −×2 | −×8 |
| stone_diff MID | −×1 | −×4 |

位置重みより動的評価（mob・stable・石数ペナルティ）を重視する方向。  
GA スクリプト (optimize_weights_rfct100_v2.py) も同値に同期済み。

---

## 人 vs AI 対戦 GUI 作成 (2026-04-29)

`python/play_vs_ai.py` を新規作成。tkinter GUI。

- 先後手選択ダイアログ → 合法手を緑ドット表示 → クリックで着手
- AI は RFCT100 v2 評価関数 + GA_RFCT100 優勝 POS_WEIGHT を使用
- 空き ≥ 20 → depth-2 / 空き < 20 → depth-3 自動切替
- AI 最終手を黄色リングでハイライト、ステータスバーに評価値・深さ表示
- PASS ダイアログ、ゲーム終了後リプレイ対応

---

## RFCT120 POS_WEIGHT ランタイム切替 + depth-3 GA スクリプト作成 (2026-04-29)

### 背景

depth-2 と depth-3 では最適な POS_WEIGHT が異なる（depth-3 ではより先を読めるため
コーナー重みを下げられる）。従来はコンパイル時 EQU エイリアスで固定していたが、
AIset で depth を選択するタイミングにランタイム切替を実装した。

### RFCT120.ASM 変更内容

- `NM_WT_PTR` / `NM_ORD_PTR` 変数を追加（使用中テーブルの先頭アドレスを保持）
- `AIset` の depth 選択分岐で両ポインタをセット
  - depth-3 → `POS_WEIGHT_D3` / `POS_ORDER_D3`
  - depth-2 → `POS_WEIGHT_D2` / `POS_ORDER_D2`
- `EvalLeaf`: `LD IY,POS_WEIGHT` → `LD IY,(NM_WT_PTR)`
- `AS_LOOP` / `NMR_LOOP`×2: `LD HL,POS_ORDER` → `LD HL,(NM_ORD_PTR)`（計3箇所）
- コンパイル時 EQU エイリアス（`POS_WEIGHT EQU POS_WEIGHT_D2` 等）をコメントアウト

### GA スクリプト作成

`python/optimize_weights_d3_v2eval.py` を新規作成。

- depth-3 × v2 評価関数（mob×8/stable×8/16/-stone×8/4）で POS_WEIGHT を最適化
- 初期ベースライン: `GA_D3_PARAMS`（旧 depth-3 最適値）
- 設定: 個体数=12, 世代=20, GA評価=3ゲーム, トーナメント=10ゲーム
- 所要時間: 60〜90 分見込み（実行中）
- 結果は `result_d3_v2eval.txt` に出力

GA 完了後に `POS_WEIGHT_D3` / `POS_ORDER_D3` を新値に更新予定。

---

## RFCT120 POS_WEIGHT_D3 更新 + β-cutoff 実装 (2026-04-30)

### POS_WEIGHT_D3 / POS_ORDER_D3 を GA_RFCT100 値に更新

`result_d3_v2eval.txt`（optimize_weights_d3_v2eval.py, depth-3×v2eval）の結果を反映。

| 順位 | 勝数/280 | テーブル |
|---|---|---|
| **1位** | **49** | `[157,-12,2,5,-49,-16,-4,-19,-15,-24]` **GA_RFCT100** ← 採用 |
| 2位 | 41 | `[114,-5,-16,-7,-54,-16,7,6,2,-12]` GA_D2S |
| 7位 | 22 | `[66,-32,-1,44,-45,22,1,10,23,-29]` GA_D3（旧値） |

変更点:
- `POS_WEIGHT_D3`: 旧 GA_D3 値 → GA_RFCT100 値（corner=157, x_sq=-49, 内陸全負値）
- `POS_ORDER_D3`: 重み降順を新テーブルに合わせて更新（157, 5, 2, -4, -12, -15, -16, -19, -24, -49）

### β-cutoff 実装 (TODO #25)

`NM_RECURSE` に β カットオフを追加。アセンブルOK。

#### 実装方針

negamax の性質: 子ノードのスコアは親の視点から符号反転して使う。

cutoff 条件: `alpha[depth] + alpha_parent >= 0`  
（= `alpha[depth] >= -alpha_parent = beta`）

#### 追加変数

`NM_AIset_ALPHA: DEFW` — AIset ループの現在ベスト（depth=0 の parent alpha）

#### AIset 変更

NegaMax 呼び出し直前に `NM_ROOT_SCORE → NM_AIset_ALPHA` をコピー。

#### NM_RECURSE 変更（alpha 更新成功時のみチェック）

```
alpha 更新後:
  LD A,(NM_CALL_DEPTH)
  depth==0 → BC = NM_AIset_ALPHA
  depth>=1 → BC = NM_ALPHA_TBL[(depth-1)*2]
  ADC HL,BC   ; HL = alpha[depth] + alpha_parent
  JP M, NMR_NO_UPDATE   ; sum < 0 → no cutoff
  RestoreBoard → JP NMR_RETURN  ; β-cutoff 発火
```

#### 効果の見込み

| depth | cutoff 発生条件 | 期待効果 |
|---|---|---|
| depth-2 | alpha[0] + NM_AIset_ALPHA >= 0（HumSide応手が良すぎる） | やや改善 |
| depth-3 | alpha[1] + alpha[0] >= 0（内ループを早期打ち切り） | 主要な速度改善（O(b²)→O(b^1.5)相当） |

実機での処理時間計測が次のステップ（目標: depth-3 で 4 秒以下）。

### 実機確認結果 (2026-04-30, TODO #25)

**先手・後手ともに AI 思考時間 4 秒以内を確認。β-cutoff の効果で RFCT120 は処理時間クリア。**

---

## RFCT120 α-β 完全実装（α下限継承 + エントリー β-cutoff）(2026-04-30)

### 背景

β-cutoff は実装済みだったが、α 下限ウィンドウの伝播が不完全だった。

`NM_RECURSE` で `NM_ALPHA_TBL[depth]` を常に `NM_SCORE_MIN` で初期化していたため、
depth=1 の探索で「すでに beta より大きい alpha」で入っても即時カットされず、
葉評価を 1 回以上行ってから cutoff していた。

### 標準 negamax α-β の α 伝播

```
depth=0 への α: NM_SCORE_MIN  (親=AIset の alpha は -INF)  → 変更なし
depth=1 への α: NM_AIset_ALPHA (= -(-NM_AIset_ALPHA) = -beta[0])  ← 今回の修正
```

### 修正内容

`NM_RECURSE` 初期化部分を変更（`NM_ALPHA_TBL[depth]` の初期化ロジック）:

```asm
; 変更前
NM_ALPHA_TBL[depth] = NM_SCORE_MIN (E000H)  ; 常に固定

; 変更後
if depth == 0: NM_ALPHA_TBL[0] = NM_SCORE_MIN          ; 変更なし
if depth >= 1: NM_ALPHA_TBL[d] = NM_AIset_ALPHA         ; α 下限継承
```

さらに初期化直後にエントリー β-cutoff 確認を追加:

```asm
; alpha[depth] + alpha[depth-1] >= 0 → 初期 alpha が既に beta を超えている
; → SaveBoard も ApplyMove も不要、即 NMR_RETURN
```

### 効果

| 状況 | 変更前 | 変更後 |
|---|---|---|
| NM_AIset_ALPHA=100, alpha[0]=-10 で depth-1 入場時 | 葉1枚評価してから cutoff | 入場直後に即 cutoff |
| 全体 | β-cutoff のみ | 完全 α-β ウィンドウ [α,β] |

アセンブルOK（2026-04-30）。処理時間 4 秒以下を確認。対局テストは後日実施予定。

---

## D3_THRESHOLD 30→25 調整 + play_vs_ai.py RFCT120 同期 (2026-05-01)

### 経緯

実機対局テストで D3_THRESHOLD=30 の状態でも **7 秒かかる手が 1 手確認**された。
α下限継承 + エントリー β-cutoff 後でも worst case が許容範囲を超えるため、閾値を下げる対処を実施。

### 変更内容

| ファイル | 変更 |
|---|---|
| `RFCT120.ASM` | `D3_THRESHOLD EQU 30` → `25` |
| `python/play_vs_ai.py` | `D3_THRESHOLD = 30` → `25` |

`play_vs_ai.py` はこのタイミングで RFCT120.ASM と完全同期:
- `POS_WEIGHT_D2` / `POS_WEIGHT_D3` を別テーブルとして定義
- `ai_move()` 内で depth に応じてランタイム切替
- コメントを RFCT120 参照に更新

### 処理時間の限界考察

| D3_THRESHOLD | 状態 |
|---|---|
| 40 | 10秒超え発生（α下限継承実装後に試行）|
| 30 | 7秒の局面が1手存在 |
| 25 | 実機計測予定（RFCT003 時代の D3_THRESHOLD=20 で 4秒以下実績あり） |
| 20 | 確実に 4秒以下（RFCT003 確認済み）、ただし depth-2 範囲が広がり弱く感じる |

Z80 10MHz・4秒以内という制約のもとでは **depth-2/3 ハイブリッドの閾値チューニングがほぼ限界**。
深さ拡張以外の強化手段（評価関数の質向上）が次の課題。

### 今後の改善方針

純粋な深さ拡張は限界に近いため、同じ depth-2/3 でも**評価関数の精度を上げる**方向を検討:
- フロンティア石ペナルティ（空きマス隣接石は裏返されやすい）
- 奇数偶数理論（終盤の手番有利）
- mob/stable 重みの再 GA 最適化

---

## 対局後バグ分析：「相手有利な手」の原因精査 (2026-05-02)

### 問題1: EMPTY_CACHE バグ（致命的・depth-3 エンドゲーム付近）

`EMPTY_CACHE` は `AIset` 冒頭で1回だけ取得され、再帰中に更新されない。
`EvalLeaf` はこの root 値をフェーズ判定に使うため、leaf の実際の空きマス数と乖離する。

```asm
AIset:
    CALL CountEmpty
    LD   (EMPTY_CACHE),A    ; root値で固定 ← 問題
...
EvalLeaf:
    LD   A,(EMPTY_CACHE)    ; root値のまま使用
    CP   12
    JP   C,EL_LATE
```

影響範囲:

| 探索 | root empty | leaf empty | フェーズ誤認 | 影響度 |
|---|---|---|---|---|
| depth-2 | 25〜43 | 23〜41 | なし | 無影響 |
| depth-2 | 44〜46 | 42〜44 | EARLY→MID | stable_w 8 vs 16 の取り違え（軽微） |
| **depth-3** | **13〜14** | **10〜11** | **MID→LATE** | **stone×100 が適用されず致命的** |

depth-3 で空き13〜14 の局面: 本来 `stone_diff × 100` が支配すべき終盤を `pos_diff + mob×8 + stable×16` で評価 → AI が終盤戦略を完全に誤る。

**修正内容（2026-05-02実施）**: NegaMax の leaf 到達時（`NM_TOTAL_DEPTH==NM_CALL_DEPTH`）と `NMR_END`（合法手なし）の EvalLeaf 呼び出し直前に `CountEmpty` を追加し `EMPTY_CACHE` を更新。`CountEmpty` は BC・HL を PUSH/POP 保護しており D（side）も非破壊のため追加コストは64マスのスキャンのみ。

```asm
; NegaMax leaf (修正後)
        CALL CountEmpty         ; A=実際の空きマス数 (BC,HL保持 D保持)
        LD   (EMPTY_CACHE),A
        CALL EvalLeaf
        RET

; NMR_END PASS (修正後)
        LD   D,(HL)
        CALL CountEmpty         ; A=実際の空きマス数 (BC,HL保持 D保持)
        LD   (EMPTY_CACHE),A
        CALL EvalLeaf
        RET
```

### 問題2: stone_diff ペナルティが depth-2 で過大に効く可能性（設計問題）

`EvalLeaf` の MID フェーズ評価: `pos_diff + mob_diff×8 + stable_diff×16 - stone_diff×4`

石を多く取るほどペナルティが大きくなる設計のため、積極的に石を取るべき局面で消極的な手を選ぶ可能性がある。特に序盤（EARLY: `-stone_diff×8`）は重みが大きい。

| 手 | pos_diff | mob×8 | stable×16 | stone×4 | 合計（例）|
|---|---|---|---|---|---|
| コーナー取り（net +6石） | +90 | −40 | +16 | **−24** | +42 |
| 安全手（net ±0石） | +5 | +24 | 0 | 0 | +29 |

コーナーが勝るが差が縮まり、配置次第では逆転しうる。

### 問題3: PASS 処理の Python vs Z80 不整合（軽微）

Z80 の `NMR_END`（合法手なし）: `EvalLeaf` を呼んで即リターン（相手手番を探索しない）。  
Python の `negamax`: `return -negamax(board, depth, -beta, -alpha, opp)` で depth 消費なく相手手番を継続。  
PASS が絡む局面での評価がズレる。

### 優先対処順

1. **EMPTY_CACHE バグ修正**（depth-3 エンドゲームに直接影響）→ ✓ 完了（2026-05-02）
2. **MID_GAME 閾値引き上げ（12→18）**（depth-3 leaf の MID 式破綻対策）→ ✓ 完了（2026-05-02）
3. **stone_diff 重みの見直し**（対局観察→GA 再調整）
4. **PASS 処理の Python 互換化**（後回し可）

---

## MID_GAME 閾値 12→18 変更（depth-3 leaf 評価破綻対策）(2026-05-02)

### 発端

実機対局ログ（空き=19, depth-3）で AI が G2 を選択し Eval:200 を出力。
Human が H2 で応じると X:39 O:8 に激変。Eval の符号が完全に誤っていた。

### 根本原因

depth-3 のとき leaf_empty = root_empty - 3。root_empty=19 → leaf_empty=16。

leaf_empty=16 は旧 MID_GAME=12 の閾値では MID フェーズ。
MID フェーズ評価式 `pos_diff + mob×8 + stable×16 - stone_diff×4` が leaf で O:10, X:53 の場合:

| 項 | 値 | 問題 |
|---|---|---|
| `pos_diff` | **+550** | X の多数の内側石（負値 POS_WEIGHT）が O 側に加算 |
| `- stone_diff×4` = `-(-43×4)` | **+172** | 石数劣勢（負値 stone_diff）がペナルティ逆転でボーナスに |
| 合計 | **≈+600** | O が圧倒的に負けている局面なのに大正値 |

LATE フェーミュラなら: `-43 × 100 = -4300`（正しく壊滅評価）。

MID 式は 2 つの要因で石数大差局面に対し誤った評価を返す:
1. 負値 POS_WEIGHT テーブル使用時、石数が多い側の内側石が相手の pos_diff をかさ上げする
2. `-stone_diff×w` は石数劣勢（stone_diff < 0）をペナルティでなくボーナスに変換する

### 修正内容

`MID_GAME EQU 12` → `MID_GAME EQU 18`（RFCT120.ASM）  
`CP MID_GAME` を `EvalLeaf` の LATE 判定箇所に適用。  
`play_vs_ai.py` の `if empty < 12:` → `if empty < MID_GAME (=18):` に変更。

| root_empty | leaf_empty | 修正前 | 修正後 |
|---|---|---|---|
| 14〜17 | 11〜14 | MID/LATE混在 | **LATE** |
| 18〜20 | 15〜17 | **MID（誤）** | **LATE（正）** |
| 21〜24 | 18〜21 | MID | MID（境界） |
| 25〜（depth-2） | 23〜 | MID | MID（無影響）|

### EMPTY_CACHE 修正との関係

EMPTY_CACHE 修正（2026-05-02）を先行適用済み。  
leaf で `CountEmpty` を呼ぶため leaf の実際の空きマス数でフェーズ判定される。  
→ MID_GAME=18 と組み合わせることで root_empty=19 の leaf_empty=16 が正しく LATE に判定される。

---

## depth-3 悪手選択の原因調査 (2026-05-02)

### 発端

MID_GAME=18・EMPTY_CACHE 修正後の実機対局で、X:19 O:31（空き=14）の局面で AI が G7（X マス）を選択、評価値 Eval:-1140。その後 O が H8（コーナー）を取得し、次手でも AI が G8 を選択、評価値 -1410。ユーザーから「打つ手がおかしすぎる」との指摘。

### NegaMax α-β コードの精査結果

コード全体を精査した結果、**コードバグは発見されなかった**。

確認した項目:
- `NM_ALPHA_TBL[depth]` 初期値: depth=0 → NM_SCORE_MIN(-8192)、depth>=1 → NM_AIset_ALPHA（α下限継承）。正しい。
- エントリー β-cutoff: `alpha[depth] + alpha[depth-1] >= 0` で発火。数学的に正しい。
- 通常 β-cutoff: `alpha[depth] + alpha_parent >= 0` で発火。正しい。
- NM_CALL_DEPTH のインクリメント/デクリメント: CALL前後で対称。正しい。
- EvalLeaf(D=side) の符号: leaf で HumSide 視点→negamax が negate→AiSide 視点に変換。正しい。
- 比較演算 `SBC HL,DE; JP M`: LATE 評価の最大スコア ≈ ±6640、減算後最大 ±13280 < 32767。オーバーフローなし。
- NM_TOTAL_DEPTH=2（depth-3 の場合）: AIset ply0 + depth=0(OPP ply1) + depth=1(AI ply2) + leaf。正しく3手先探索。

### G7 選択が「正しい」理由

G7 はコーナー H8 に対角に隣接する X マス（POS_ORDER_D3 の末尾）。  
POS_ORDER_D3 ではコーナー(weight=157)が先頭で試される。A1 等のコーナーが G7 より先に探索される。

**G7 が選ばれた = G7 より先に試された全合法手（コーナー含む）が G7 の -1140 より悪かった（-1141 以下）。**

この時点で A1 が合法手だった可能性は低い（ユーザーが A1 を打ったのは AI の G8 の 2 手後であり、その間の着手で挟み込み経路が生まれたと推定）。

### 本質的問題: LATE 式の重み設定

| 評価項目 | 重み | 備考 |
|---|---|---|
| stone_diff | × 100 | 支配的 |
| stable_diff | × 30 | コーナー 1 個 = たったの 30 点 |

G7 で 3 枚フリップすると AI は石数差で +3 → stone_diff が 3 改善 → +300 点。  
その後 O が H8 を取り stable +1 → AI は -30 点。  
**純利益: +300 - 30 = +270 点相当** → G7 は短期石数改善で "得" と判断される。

depth-3 の探索は H8 コーナー奪取を「見て」いる。しかし stone_diff×100 の支配力が stable×30 を圧倒するため、コーナーを明け渡しても石数を取る選択が最善に見える。

### 改善候補

```
現行: stone_diff × 100 + stable × 30
提案: stone_diff × 100 + stable × 60   ← stable重みを2倍に
```

stable 重みを 60 にするとコーナー 1 個 = 60 点 vs 石 3 枚フリップ = 300 点で、依然 stone_diff が勝るが差は縮まる。  
stable ×100 相当（= stone_diff と等価）にすると「コーナー 1 個 = 1 石差」として評価でき、戦略的に妥当な選択に近づく可能性がある。

TODO #28（stone_diff ペナルティ重みの見直し）と組み合わせて play_vs_ai.py で A/B テストし、GA 再調整を検討する。

---

## LATE式 stable 重み A/B テスト結果 (2026-05-03)

`test_stable_weight.py` で 3 パターンを各 40 局比較（先後入れ替え込み）。

| 比較 | stable×30 | 新値 | Draw |
|---|---|---|---|
| stable×30 vs stable×60 | 12勝 | **26勝** | 2 |
| stable×30 vs stable×100 | 14勝 | **26勝** | 0 |
| **stable×60 vs stable×100** | 7勝 | **33勝** | 0 |

**→ stable×100 が最強（40局中33勝、82.5%）。**

### 考察

- stable×100 は「コーナー 1 個 = 1 石差」と等価な評価になり、Xマス選択ペナルティが十分に機能する。
- stable×60 は現行より改善するが、stable×100 には大きく劣る。
- オーバーフロー確認: max stable_diff×100 ≈ 64×100=6400、stone_diff×100 ≈ 6400、合計 ≤ 12800 < 32767 → 符号付き16bit で安全。

### 適用済み変更

同係数（×100）なので先に加算してから1回乗算する形に簡略化。Z80 で乗算1回削減、`EV_POS_DIFF` への一時保存も不要になった。

- `play_vs_ai.py`: `stone_diff * 100 + (my_s - opp_s) * 30` → `(stone_diff + (my_s - opp_s)) * 100`
- `RFCT120.ASM`: EL_LATE を `stone_diff×100` + `stable×30` の2段構成 → `(stone_diff + stable_diff)` を加算後に1回 `×100`（アセンブル・実機確認待ち）

#### ×100を省けない理由（メモ）

PASS（NMR_END）で即 EvalLeaf を返す場合、empty が MID 相当でも LATE 式が呼ばれることがある。  
×100 を省くと MID スコア（±1000 程度）と LATE スコア（±64 程度）の比較が壊れるため維持。

---

## RFCT120 実機確認・大会出場候補確定 (2026-05-03)

### D3_THRESHOLD 25→20 調整

D3_THRESHOLD=25 で実機計測したところ 5 秒超えの局面が発生したため 20 に引き下げ。

| 閾値 | 状態 |
|---|---|
| 25 | 5秒超え発生 |
| **20** | **4秒以下確認 ✓** |

### 実機対局確認

EMPTY_CACHE バグ修正 + MID_GAME=18 + LATE 式 `(stone_diff+stable_diff)×100` の変更を一括で実機対局テスト。明確なバグ・異常手なし。

辺に隣接する手についての考察: depth-2 の negamax が相手を C マス・X マスに誘導しようとする正当な思考であることを確認（常時ではなく局面依存）。

### 段落まとめ

**RFCT120.ASM を大会出場候補バージョンに昇格。**

| 項目 | 内容 |
|---|---|
| 探索 | 再帰 negamax + 完全α-β（α下限継承+エントリーβ-cutoff） |
| POS_WEIGHT | depth-2: GA_D2S / depth-3: GA_RFCT100（ランタイム切替） |
| 評価式 | EARLY: pos+mob×8+stable×8-stone×8 / MID: pos+mob×8+stable×16-stone×4 / LATE: (stone+stable)×100 |
| depth 切替 | 空き < 20 → depth-3 / ≥ 20 → depth-2 |
| 処理時間 | 先手・後手ともに 4 秒以下確認 |
| バグ | なし（NM_RECURSE バグ・EMPTY_CACHE バグ・MID 式破綻すべて修正済み） |

---

## RFCT150.ASM 作成・終盤完全読み有効化 (2026-05-03)

### 概要

RFCT120.ASM をコピーして RFCT150.ASM を作成し、`SearchFull` / `AIset_EG` を有効化。

### 変更内容

| 変更 | 内容 |
|---|---|
| `ENDGAME_THRESHOLD EQU 2` | 空き ≤ 2 で完全読みを発動（まず動作確認用の保守的な値）|
| `EG_GetSaveAddr` 修正 | 8bit `SLA×6` を 16bit `ADD HL,HL×6` に変更。depth≥6 で BOARD_EG_SAVES のアドレスが重複するバグを修正 |
| `SearchFull` 入口 alpha 初期化 | `SF_ALPHA_TBL[EG_DEPTH]=81H` を入口で実施。PASS 経由時に alpha が未初期化のまま β-cutoff が誤発火するバグを修正 |
| `SF_HasMove` ループ置換 | 行・列順スキャン（`SF_ROW/SF_COL`）→ `POS_ORDER_D3` 順ループ（`SF_OLOOP`）に変更。コーナー優先でα-β効率向上 |

### 修正したバグ

**バグ1: EG_GetSaveAddr オーバーフロー**
- depth 6 以降で `(depth-2)*64 > 255` が 8bit に収まらず、depth 6→2、7→3 のバッファが衝突していた
- 16bit 演算 (`LD L,A; LD H,0; ADD HL,HL ×6`) で修正

**バグ2: PASS 時 alpha 未初期化**
- `SF_HasMove` 内でのみ `SF_ALPHA_TBL[depth]=81H` を初期化していたため、PASS で depth が増加した場合に alpha が初期化されないまま β-cutoff が誤発火していた
- `SearchFull` 入口に移動して常に初期化されるよう修正

### 実機確認待ち

アセンブルして動作確認予定。ENDGAME_THRESHOLD は動作確認後に引き上げを検討。

---

## Python 終盤完全読み実装 (2026-05-03)

### 追加関数 (othello_mm3_ab.py)

| 関数 | 説明 |
|---|---|
| `negamax_eg(board, alpha, beta, side)` | 深さ制限なし negamax α-β。石差（side視点）を返す |
| `ai_choose_move_eg(board, side)` | 最善手と最終石差スコアを返す |

### 探索フロー (play_vs_ai.py)

```
空き ≥ 25 → depth-2 + POS_WEIGHT_D2
空き ≥ 12 → depth-3 + POS_WEIGHT_D3
空き <  12 → negamax_eg（終盤完全読み・石差最大化）
```

### 実装ポイント

- スコア範囲: [-64, +64]（石差の実値）
- PASS 処理: 深さを消費せず相手番に移行（標準 negamax と同じ）
- ゲーム終了判定: 両者パスで `count_stones` の石差を返す
- move ordering: `POS_WEIGHT_D3` 降順（コーナー優先の探索順序を維持）
- GUI 表示: `石差: +N (完全読み)` と表示（depth 番号ではなく EG と識別）

### 動作確認

空き 4 手・8 手の局面でテスト済み。`ai_choose_move_eg` と `ai_choose_move(depth=3)` が同じ最善手を選択することを確認。

---

## RFCT150 実機対局・序中盤ウェイト A/B テスト (2026-05-04)

### 実機対局所感

RFCT150.ASM（ENDGAME_THRESHOLD=2）を実機で対局。終盤完全読み時の処理時間は問題なし（AI側が圧倒的不利だったため探索木が小さかった可能性あり）。

depth-2 適用中に B1 などの不利な手を選ぶ挙動を確認。B1 が選ばれた原因の考察:
- depth-2 は「AI→相手応手→EvalLeaf」の2手を見る。A1 が合法手なら depth-2 で検出可能。
- 選ばれた理由は「A1 がその時点では合法手でなかった」か「他の全手よりもマシな最悪手だった」かのいずれか。
- 本質的には序中盤の評価ウェイトが B1 を過剰に評価している可能性。

### 序中盤ウェイト第1回 A/B テスト (test_eval_weights.py)

ベースライン (current=RFCT150現行) と4設定を各40ゲーム比較。

| 設定 | mob_e/m | stb_e/m | stn_e/m | 結果 |
|---|---|---|---|---|
| **current** | ×8/8 | ×8/16 | ×8/4 | ベースライン |
| half_ms | ×4/4 | ×4/8 | ×8/4 | current に負け（42%） |
| low_ms | ×2/2 | ×2/4 | ×8/4 | ほぼ互角（48%） |
| **half_all** | ×4/4 | ×4/8 | **×4/2** | **current に勝利（65%）** ← 新ベースライン |
| pos_only | ×1/1 | ×1/2 | ×2/1 | current にやや勝ち（55%） |

**重要発見: half_ms と half_all の唯一の差は stone ペナルティ（stn×8/4 vs stn×4/2）。**
→ stone ペナルティの削減が最大の改善要因。現行 `-stone_diff×8`（EARLY）が石を取るべき局面でも抑制していた可能性。

### 序中盤ウェイト第2回精密テスト (test_eval_weights2.py) — 完了

`half_all` を新ベースラインに stone/mob/stable を個別に変動させた結果（各40ゲーム）:

| グループ | 挑戦者 | half_all 勝 | 挑戦者 勝 | 判定 |
|---|---|---|---|---|
| stone | stn_0 (×0/0) | 52% | 48% | half_all やや優勢 |
| stone | stn_2_1 (×2/1) | 52% | 45% | half_all やや優勢 |
| stone | stn_6_3 (×6/3) | 60% | 38% | half_all 明確に優勢 |
| stone | **stn_8_4 (×8/4)** | **35%** | **62%** | **stn_8_4 が勝つ** |
| mob | mob_2/6/8 | 52% | 42〜48% | half_all 優勢 → **mob×4 が最適** |
| stable | stb_2_4 (×2/4) | 40% | 55% | stb_2_4 が勝つ |
| stable | stb_6_12 | 55% | 45% | half_all 優勢 |
| stable | stb_8_16 (×8/16) | 45% | 55% | stb_8_16 が勝つ |

**3すくみ発見**: current > half_ms(=stn_8_4) > half_all > current（ジャンケン構造）  
→ ペアワイズ比較では「最強」を決定できない。GA 最適化に移行。

---

## GA 最適化 (optimize_weights_rfct150.py) 完了・反映 (2026-05-04)

### 結果

所要時間: GA 40.7 分 + トーナメント 37.9 分。12個体 660 ゲーム。

| 順位 | 勝数/660 | テーブル |
|---|---|---|
| **1位** | **76** | `[114,-5,-16,-7,-54,-16,7,6,2,-12]` **GA_D2S** ← 採用 |
| 2位 | 68 | `[145,21,43,-21,-69,-24,7,32,-5,-36]`（新個体） |
| 3位 | 66 | `[157,-12,2,5,-49,-16,-4,-19,-15,-24]` GA_RFCT100（旧 D3） |

**結論**: half_all 評価関数では depth-2/3 両方に GA_D2S が最適。D3 専用テーブル不要。

### 反映内容 (2026-05-04)

| ファイル | 変更 |
|---|---|
| `RFCT150.ASM` | EvalLeaf ウェイト: mob×8→×4 / stable EARLY×8→×4・MID×16→×8 / stone EARLY×8→×4・MID×4→×2 |
| `RFCT150.ASM` | POS_WEIGHT_D3: GA_RFCT100 → GA_D2S に変更 |
| `RFCT150.ASM` | POS_ORDER_D3: GA_RFCT100 順 → GA_D2S 順に変更 |
| `play_vs_ai.py` | 評価関数を same に同期（eval_rfct150 に改名） |
| `play_vs_ai.py` | POS_WEIGHT_D3: GA_RFCT100 → GA_D2S |
| `play_vs_ai.py` | D3_THRESHOLD: 25 → 20（RFCT150.ASM と同期） |

### 大会スケジュール

大会まであと5日（2026-05-09 頃）。次ステップ: 実機アセンブル・確認 → ENDGAME_THRESHOLD 引き上げ検討。

---

## RFCT150 PASS処理修正 + ENDGAME_THRESHOLD=4 (2026-05-04)

### Python vs Z80 の差異精査結果

Python（play_vs_ai.py）の方が強く感じる原因を特定:

| 差異 | Python | Z80（修正前） | 影響 |
|---|---|---|---|
| ENDGAME_THRESHOLD | 空き<12 で完全読み | 空き≤2 のみ | 終盤10手分の完全読みが欠如 |
| PASS処理 | depth消費せず相手番を再帰 | EvalLeafで即打ち切り | PASS局面で1ply以上読みが浅い |

### 修正内容

**ENDGAME_THRESHOLD: 2 → 4**
- `RFCT150.ASM`: `ENDGAME_THRESHOLD EQU 4`
- `play_vs_ai.py`: `EG_THRESHOLD = 5`（空き<5 = 空き≤4 で揃える）

**NMR_END PASS処理修正**

修正前: 合法手なし → EvalLeaf を即呼び出し

修正後:
```
合法手なし → 相手に合法手があるか HasAnyLegalMove でチェック
  相手に手あり → depth消費せず相手番で NegaMax 再帰 → 符号反転して返す  (PASS)
  相手も手なし → EvalLeaf でゲーム終了評価  (terminal)
```

これにより depth-2/3 ともに PASS を含む局面で Python と同等の探索深さになる。

### 実機確認待ち

アセンブル・動作確認後に ENDGAME_THRESHOLD をさらに引き上げるかを判断。

---

## RFCT150 フリーズ調査・実機テスト2回 (2026-05-06)

### フリーズ発生経緯

前回セッション末に RFCT150.ASM（ENDGAME_THRESHOLD=4）をアセンブル・実機対局したところ、
完全読み（AIset_EG）が発動した瞬間にフリーズが発生した。

### コード精査結果（フリーズ原因調査）

| 調査箇所 | 結論 |
|---|---|
| `SaveBoard` / `RestoreBoard` | PUSH AF,BC,DE,HL + LDIR + POP 全対称 → 完全安全 |
| `HasAnyLegalMove` | 全64マス B/C ループ + `IsLegalMove` 呼び出し → 正しい |
| `EG_GetSaveAddr` | depth=0→BOARD_SAVE1、1→BOARD_SAVE2、≥2→BOARD_EG_SAVES | 前回修正済で問題なし |
| `SF_ALPHA_TBL` 初期化 | SearchFull 入口で毎回 `81H` を設定 → 問題なし |
| スタックバランス | PUSH/POP 対称確認、α-β cutoff 時の `LD SP,HL` 使用なし → 問題なし |
| `SF_SIDE_TMP` 復元 | `3 - opp` 計算 → `PUSH AF` 保存方式に変更（下記参照） |

**定義的なバグは発見されなかった。**

### SF_SIDE_TMP 復元方式の改善（未コミット）

SF_Pass および SF_OLOOP で `SF_SIDE_TMP` を復元する際、旧来は `3 - 相手番` で計算していたが、
これを `PUSH AF` / `POP AF` による保存・復元方式に変更した。

```asm
; SF_Pass 変更後
    LD   A,(SF_SIDE_TMP)    ; orig_side 保存
    PUSH AF
    ; ... SearchFull 再帰 ...
    POP  AF
    LD   (SF_SIDE_TMP),A    ; orig_side 復元

; SF_OLOOP 変更後（EG_BESTSCORE も同時保存）
    LD   E,A                ; orig_side を E に保存
    PUSH DE                 ; orig_side + EG_BESTSCORE 保存
    ; ... SearchFull 再帰 ...
    POP  DE                 ; 復元
    LD   A,E
    LD   (SF_SIDE_TMP),A
```

計算式が不要になり、確実性が向上。アセンブル OK（エラーなし）。

### 実機テスト2回

| テスト | 結果 | 完全読み発動 |
|---|---|---|
| 1回目 | X:00 O:32（連続パス終了） | 発動せず（石数差でゲーム終了） |
| 2回目 | X:31 O:33（白勝ち） | **空き=2 で AIset_EG 発動 → 正常終了確認** |

2回目でフリーズ再現せず。AIset_EG が正常に動作することを確認。

### 現状まとめ

- フリーズは再現せず（初回のみ）
- どのアセンブルバージョンをテストしたか不明（コミット版 or PUSH AF 修正版）
- 未コミット変更（PUSH AF 方式）はコミット推奨

---

## ROM化計画 (2026-05-06 着手)

### 方針

RFCT150.ASM → RFCT150_ROM.ASM として ROM 起動対応版を作成。

### 構造変更

| セクション | ORG | 内容 |
|---|---|---|
| ROM | 0000H | リセットベクタ (JP START)、InitCTC3、InitSIOA、コード、文字列、テーブル、BOARD_INIT |
| RAM | 8000H | BOARD (64B)、BOARD_SAVE*, BOARD_EG_SAVES、変数 (DEFS) |

### 追加コード（MM2_AB_ROM.ASM から流用）

```asm
        ORG  0000H
        JP   START

InitCTC3:
        LD   A,17H
        OUT  (13H),A        ; CTC3 コントロールワード
        LD   A,04H
        OUT  (13H),A        ; CTC3 時定数 → 9600bps クロック供給
        RET

InitSIOA:
        LD   HL,SIOA_INIT_TBL
        LD   B,9
        LD   C,19H          ; SIOA_CTL
        OTIR
        RET

SIOA_INIT_TBL:
        DEFB 18H,04H,44H,03H,0C1H,05H,6AH,01H,00H
```

### START の変更点

```asm
START:
        LD   SP,0FFF0H
        CALL InitCTC3       ; ← 追加
        CALL InitSIOA       ; ← 追加（DI 削除 or そのまま）
        CALL InitBoard      ; ← 追加（BOARD を RAM に BOARD_INIT でコピー）
        CALL InitPIOB
        ...
```

### 注意点

- `BOARD:` を `DEFB` → `DEFS 64` に変更（RAM セクションへ移動）
- `BOARD_INIT:` は ROM に残す
- `RST 00H` は ROM では JP START（リセット）として動作するため問題なし
- 27C256（32KB EPROM）に書き込むのは 0000H-7FFFH 範囲のみ

---

## ROM 動作確認テスト (2026-05-06)

### PIOA_TEST.ASM — 実機確認 ✓

27C256 EPROM に書き込み、モニタ ROM と差し替えて電源 ON。

`PIOA D7` を約 0.35秒ごとに HIGH/LOW トグル。Pico GPIO15 で受信確認。

**→ EPROM からのコード実行が正常に動作することを確認。**

SIOA を一切使わないテストのため「シリアルが死んでいてもコードは動く」ことの証明。

### SIOA_TEST.ASM — 実機確認 ✓

27C256 EPROM から起動し、SIOA 初期化 + 9600bps シリアル出力を確認。

起動後 約1秒ごとに `CR LF "SIOA OK" CR LF` を繰り返し送信 → TeraTerm で受信確認。

**→ ROM 起動からの InitSIOA + InitCTC3 シーケンスが正常動作することを確認。**

#### 初期化順序（重要）

```asm
CALL InitSIOA   ; 先に SIOA 初期化 (WR4/WR3/WR5/WR1 設定)
CALL InitCTC3   ; 後でボーレートクロック (CTC3) 起動
```

**InitSIOA → InitCTC3 の順が正しい。** 逆にすると SIOA がクロックを受け取る前に設定しようとしてハングする可能性がある。

#### PIOA/PIOB/PPI0/PPI1 初期化も必要

モニタ ROM が通常実行している初期化を ROM 版でも手動で実施:

```asm
LD   A,0CFH
OUT  (1DH),A        ; PIOA CMD: Mode3
LD   A,01H
OUT  (1DH),A        ; PIOA 方向: bit0=入力, 他=出力
LD   A,0CFH
OUT  (1FH),A        ; PIOB CMD: Mode3
LD   A,00H
OUT  (1FH),A        ; PIOB 方向: 全出力
LD   A,80H
OUT  (33H),A        ; PPI0: Mode0, 全出力
OUT  (37H),A        ; PPI1: Mode0, 全出力
```

### ROM化 実機確認まとめ

| 確認項目 | 結果 |
|---|---|
| EPROM (27C256) 0000H 起動 | ✓ |
| PIOA D7 出力 (PIOA_TEST) | ✓ |
| InitSIOA + InitCTC3 (9600bps) | ✓ |
| TeraTerm シリアル受信 | ✓ |

**次ステップ: RFCT150.ASM を ROM 化（RFCT150_ROM.ASM 作成）**

---

## RF150ROM.ASM 作成 (2026-05-07)

### 概要

RFCT150.ASM をコピーして `RF150ROM.ASM` を作成し、ROM（27C256）起動対応版に変換。
アセンブルOK・HEXファイル確認済み。

### Step 1: ORG 変更 + 初期化コード追加

| 変更 | 内容 |
|---|---|
| `ORG 8000H` → `ORG 0000H` | リセットベクタを 0000H に |
| START 冒頭に追加 | PIOA 初期化（Mode3, D0=入力/他=出力）|
| START 冒頭に追加 | PPI0/PPI1 初期化（Mode0, 全出力）|
| START 冒頭に追加 | `CALL InitSIOA` → `CALL InitCTC3` の順で呼び出し |
| 関数追加 | `InitCTC3` / `InitSIOA` / `SIOA_INIT_TBL`（SIOA_TEST.ASM から流用、InitPIOB の直前に配置）|

アセンブルOK。

### Step 2: 変数を RAM セクション（ORG 8000H）に分離

| 変更 | 内容 |
|---|---|
| ROM 側の `BOARD: DEFB` を削除 | RAM 側 `BOARD: DEFS BOARD_BYTES` に移動 |
| `BOARD_INIT: DEFB` は ROM 側に残す | InitBoard が LDIR でコピーするテンプレート |
| `BOARD_SAVE1/2/3`, `BOARD_EG_SAVES` を RAM へ | 元々 DEFS のためそのまま移動 |
| 全変数 (`AiSide` 等 `DEFB 0`) → `DEFS 1` | `END START` 直前に `ORG 8000H` セクションとして追加 |

アセンブルOK。

### HEX ファイル確認

```
先頭: :20000000C317...  → 0000H 開始 ✓
末尾データ: :0A11600083...  → 約 116AH で終了（ROM領域内）✓
8000H 以降のレコード: なし ✓（DEFS は HEX 出力されない）
```

27C256（32KB）の 0000H-7FFFH 範囲に書き込み可能な状態。

### 次ステップ

1. 27C256 EPROM に書き込み・実機動作確認
2. 問題なければ大会出場バージョン確定

---

## RF150ROM.ASM 実機確認・バグ修正・大会版確定 (2026-05-07)

### 初回 EPROM 実機確認結果

| 項目 | 結果 |
|---|---|
| PC との接続・通信 | おおむね正常 |
| depth-3 通常探索 | 正常動作 |
| 終盤完全読み（AIset_EG）| 正常動作 |
| AI 打ち手表示 | **常に「A1」固定（バグ）** |
| Pico 初期表示 | **初手前が不正（バグ）** |

### バグ1: AI 打ち手が常に「A1」

**原因**: `AImovePOS: DEFB 'A','1',0` が ROM 領域（ORG 0000H）に定義されていたため、
`LD (AImovePOS),A` による書き込みが無効で「A1」のまま固定されていた。
ROM 化（BOARD を RAM に移動）の際に同様の変換が必要だったが見落とし。

**修正**: `LD (AImovePOS),A` + `PrintString` を廃止し、`PutChar` で直接出力に変更（AIset・AIset_EG の2箇所）。`AImovePOS: DEFB` 定義を削除。

```asm
; 修正前（ROM書き込みが無効）
LD   (AImovePOS),A
...
LD   DE,AImovePOS
CALL PrintString

; 修正後（PutChar で直接出力）
LD   DE,AImoveMSG
CALL PrintString
LD   A,(NM_ROOT_POS)
AND  07H
ADD  A,'A'
CALL PutChar            ; col letter
LD   A,(NM_ROOT_POS)
RRCA / RRCA / RRCA
AND  07H
ADD  A,'1'
CALL PutChar            ; row digit
```

### バグ2: Pico 初期表示が不正（1手目以降は正常）

**原因が2つ重なっていた:**

1. `START` 内で `InitBoard` を呼んでいない  
   → `BOARD`（RAM 8000H）が電源投入時の不定値のまま `PrintBoard` に渡る

2. `PrintBoard` が `DecideFirstTurn` より前に実行されていた  
   → Pico の MicroPython 起動（2〜3秒）が完了する前に盤面データが SIOA 送信される

**修正**: START の呼び出し順を変更。

```asm
; 修正前
CALL PrintBoard
CALL DecideFirstTurn

; 修正後
CALL InitBoard          ; RAM の BOARD を BOARD_INIT から初期化
CALL DecideFirstTurn    ; "Choose:" 送信 → SW待ち（この間に Pico が起動）
CALL PrintBoard         ; Pico 起動完了後に正しい初期盤面を送信
```

`DecideFirstTurn` の SW 入力待ち（ユーザーが先後手を選ぶ数秒間）を活用し、
追加の待機ループなしで Pico 起動タイミングを自然に吸収。

### 再アセンブル → EPROM 再書き込み → 実機確認結果

| 項目 | 結果 |
|---|---|
| AI 打ち手表示 | **正常（A1 以外の座標が正しく表示）** ✓ |
| Pico 初期盤面表示 | **正常（AKI-80 単独電源でも初手から表示）** ✓ |
| 処理時間計測（Pico GPIO15）| 正常 ✓ |
| depth-3・終盤完全読み | 正常 ✓ |

**→ RF150ROM.ASM を大会出場バージョンとして確定。**

---

## 第7回自作CPU大会 参加報告 (2026-05-09)

### 出場バージョン

RFCT150.ASM（モニタROM経由）で出場。RF150ROM.ASM（EPROM版）は持参したが使用せず。

### 結果

| 対戦 | 結果 | 備考 |
|---|---|---|
| vs FPGAによる自作CPU | 反則負け（時間オーバー） | 局面はほぼ優勢 |
| vs ちぇりーたくあんさん | 反則負け（時間オーバー） | 局面は相手優勢 |

**フリーズ発生**: 終盤完全読み（AIset_EG）が発動した瞬間にフリーズ。消化不良のまま終了。

決勝は上記2名の対戦となり、ちぇりーたくあんさんが優勝（自分が負けた2名が決勝進出という皮肉な展開）。

### 印象に残った展示

| 発表者 | 内容 |
|---|---|
| **ちぇりーたくあんさん** | NANDのみで構成したCPU。300KHz・2手読み。**優勝**。「評価関数が優れている」と講評。 |
| **にちかさん** | フラッシュメモリをCPUとして使用。書き込み特性（0セルに1を2回書くと1）をAND演算として解釈。セクタ単位消去で演算効率化→加算器を16倍高速化。フェイルセル対処として8セル多数決も実装。 |
| **きっちーさん** | -1/0/1の三値論理による三進コンピュータ。CMOSFETで回路を構成（論理ICなし）。3色LEDで状態表示。実動作展示。 |
| — | マインクラフト上で8bitCPUを構成。レッドストーン回路でCPU実装。クロック約1Hz。 |
| — | FPGAでCPUを構成してオセロAI。自分と対戦した相手。 |
| — | TD4基板（アリエクで安価に入手可能）を題材にした教育教材を制作中。 |

### 参加者・雰囲気

約30名。大学教授、高校生、大学院生、組み込みエンジニアなど多彩な顔ぶれ。

- BOOTHで販売中の1bitCPUを作って持参してくれた方がいた
- FPGAに詳しい方から「まずPCでエミュレータを組んで構成を理解してからFPGAに落とす」というアドバイスをもらった
- hayami1さん（教育に携わっている方）からエールをもらった。BASICで図形を描いたワクワクを共有。TD4を題材にした教育教材を制作中とのこと

### 反省・次回への展望

- フリーズ原因（AIset_EG / SearchFull）の特定・修正が最優先
- 評価関数の質が勝敗を分けることを優勝者の講評から再確認
- **次回（秋〜冬予定）に向けて自作4bitCPUの完成を目指す**（設計は完了済み）
- 自作CPUでの参加がモチベーション爆上がり

---

## ★AIset_EG フリーズ原因を特定・修正 (2026-09-03)

### 原因: `SF_OLOOP` の `ADD HL,BC` 用 B クリア漏れ（1文字違い）

`SearchFull` の `SF_OLOOP` 内、POS_ORDER_D3 のインデックス計算2箇所が誤っていた。

```asm
        LD   HL,POS_ORDER_D3
        LD   C,B
        LD   D,0        ; ← 誤り。正しくは LD B,0
        ADD  HL,BC
```

`ADD HL,BC` は B も加算に使うが、B にはループインデックスが残ったまま。
`D` のゼロクリアは無意味（直後に `LD A,(SF_SIDE_TMP) / LD D,A` で上書きされる死んだ代入）。

結果、index i は `POS_ORDER_D3[i]` ではなく **`823BH + i×257`** を読む。

このバグは `SF_HasMove` を POS_ORDER_D3 順ループに変更した際に混入。
RFCT120（完全読み未使用）には存在せず、RFCT150 / RF150ROM のみに存在した。

### HEXイメージによる実挙動の再現

`RFCT150.hex`（収録範囲 8000H-94C8H）から読み出しアドレスを再現した結果:

| 項目 | 結果 |
|---|---|
| 正しく読める index | **i=0 のみ**（偶然 `POS_ORDER_D3[0]=00`=A1） |
| プログラム領域内を読む | 16/64件（コードのバイト列をマス番号として解釈） |
| **プログラム範囲外 954EH〜C17AH** | **48/64件 → 電源投入時の不定RAM** |
| 走査される異なるマス | **11マスのみ**（本来64マス全て）／A1が4回重複 |

row/col は `AND 07H` でマスクされるため盤面外アクセスにはならず、
「異常終了せず固まる」挙動になっていた。

### フリーズのメカニズムと、症状すべての説明

1. **断続性** — 64件中48件が不定RAM読み出しのため、探索内容が電源投入ごとに変化する。
   ラボで再現せず大会本番で発生した理由がこれ。
2. **停止** — 不定RAMに同一の合法手を指す値が多数並ぶと、同じ手を各ノードで何十回も
   重複探索する。分岐数 k に対し k^6（空き4 → 最大6手先）に膨張し、10MHz では事実上停止。
3. **空き=2 のテスト（2026-05-06 2回目）が正常終了した理由** — 深さ2程度では k² にしか
   ならず間に合ってしまう。空き4で初めて破綻する。
4. **「局面はほぼ優勢」だったのに負けた理由** — 探索が破綻しており完全読みのスコアが不正。
   合法手が1件も見つからないと `EG_BESTSCORE` が sentinel `81H`(-127) のまま返り、
   `NEG` されて +127 という無意味な値が伝播する。

2026-05-06 のコード精査で「定義的なバグは発見されず」としたのは、
`SaveBoard`/`HasAnyLegalMove`/スタック均衡/α-β を重点的に見ており、
インデックス計算のレジスタ指定を見落としていたため。

### 修正内容

`RFCT150.ASM`（2326行・2351行）、`RF150ROM.ASM`（2276行・2301行）:

```asm
-        LD   D,0
+        LD   B,0                ; ★修正: ADD HL,BC 用に B をクリア
```

B はこの直後に row で上書きされ、ループ末尾の `POP BC` で復元されるため副作用なし。

### 横展開チェック

`RFCT150.ASM` 内の `ADD HL,BC` 全24箇所について B のクリア漏れを点検。
`NM_GetSaveBuf`・`NM_RECURSE` を含め他はすべて正しく `LD B,0` されており、
同種のバグは SF_OLOOP の2箇所のみだった。

### 実機確認待ち

- アセンブル → 実機で空き4の局面を作り、完全読み発動を確認
- 処理時間（Pico GPIO15）が制限時間内に収まるか計測

---

## 現状整理・再開時の起点 (2026-09-08)

大会後〜フリーズ修正までの作業を棚卸しし、次に着手すべき点を明確化した。

### 完了済み（コミット済み）

- フリーズ原因の特定と修正（`SF_OLOOP` の `LD D,0` → `LD B,0`、RFCT150/RF150ROM 各2箇所、commit 380ee94）
- 修正後の再アセンブル（`RFCT150.hex` / `RF150ROM.hex` 生成済み、Warnings 0 / Errors 0）

### 未完了

| 項目 | 状態 |
|---|---|
| **修正版の実機動作確認** | **未実施（最優先）**。空き4局面で完全読みを発動させ、Pico GPIO15 で処理時間を計測する |
| `python/measure_eg_nodes.py` | commit 1bcbbb0 で追加（作業中）。終盤完全読みの正当なノード数を Z80 と同手順（POS_ORDER_D3 順・alpha[depth] 方式・PASSはdepth消費）で実測するスクリプト |
| `SF_NODE_CAP`（ノード数上限） | Z80 側**未実装**。上記実測を基に値を決めて SearchFull に組み込む |
| `ENDGAME_THRESHOLD` の引き上げ | 現在4。実測ノード数を見て引き上げ可否を判断 |
| 評価関数の質向上 | 未着手。次回大会（2026年秋〜冬予定）の最重要課題 |
| Pico 棋譜記録・盤面ログ | 未着手（CLAUDE.md TODO 20） |

### 恒久メモの整備

セッションをまたいで失われないよう、以下をプロジェクトメモリ
（`~/.claude/projects/F--ClaudeCode-Z80-Othello/memory/`）に保存した。

- `rfct150-freeze-fix-unverified` — 修正済みだが実機未確認（最優先）
- `eg-node-cap-plan` — measure_eg_nodes.py と SF_NODE_CAP の狙い
- `next-contest-goals` — 評価関数の質向上・自作4bit CPU
- `user-z80-cpu-builder` / `devlog-is-source-of-truth` — 前提と履歴の置き場所

### 喫緊の目標（優先順位の確定）

**終盤でフリーズしないオセロであることを実機で確認すること。**
機能追加・性能向上（評価関数の質、`ENDGAME_THRESHOLD` 引き上げ、`SF_NODE_CAP` 実装）は
すべてその後に回す。CLAUDE.md「現在の状況」の冒頭とプロジェクトメモリに明記した。

### フォールバック版の特定

RFCT150 が実機で不安定なときの差し替え先は **`asm/RFCT120.ASM`**。

- DEVLOG 2026-05-03「RFCT120 実機確認・大会出場候補確定」で昇格した版。処理時間4秒以下を実機確認済み
- RFCT150 は RFCT120 のコピーに完全読みを足したものなので、フリーズ箇所 `SF_OLOOP` が存在しない（grep 0件）
- `ENDGAME_THRESHOLD EQU 0` により `CALL AIset_EG` の到達条件が「空き ≤ 0」となり、完全読みは事実上呼ばれない
- **RFCT120 には ROM（27C256）起動版がない**。EPROM 単独起動でフォールバックするなら別途作成が必要。
  モニタ ROM 経由なら `RFCT120.hex`（2026-05-03 ビルド）をそのままロードできる

`asm/RFCT120_CP.ASM` を作業用コピーとして追加（2026-09-08、アセンブル・動作確認とも未実施）。
原本との差分は `LINE_MAX EQU 20` へのコメント追記1行のみ。

### ドキュメント体系の再編

読み込みの入口を一本化し、詳細を分割した。

| ファイル | 役割 |
|---|---|
| `CLAUDE.md`（425行 → 102行） | **入口**。ドキュメント全体構成の表、現在の状況、作業対象、開発フロー、ハード仕様、Git規約 |
| `docs/PITFALLS.md` | 既知の注意事項（アセンブラを書く前に必ず読む） |
| `docs/ARCHITECTURE.md` | 版の系譜・実装済み機能・評価式・POS_WEIGHT・実測値・ROM化構成・フォールバック版 |
| `docs/REFERENCE.md` | 関数リファレンス・RFCT000 命名規則 |
| `docs/TODO.md` | TODO 一覧（消化済み含む） |

分割で文章が欠落していないことは全行照合で検証済み（差分2行はいずれも意図的な更新）。

あわせて公開／非公開の切り分けを決めた。公開リポジトリ（README.md・DEVLOG・CLAUDE.md・docs/）には
対外的に意味のある情報のみを置き、細かい内部メモは `README.local.md`（`.gitignore` の `*.local.md` で
除外）に書く。

### 次回作業の手順

1. `RFCT150.ASM` をアセンブル（`.hex` は 2026-09-03 生成済み・Errors 0 なので流用可）
2. 空きマス4の局面まで対局を進め、完全読み発動でフリーズしないことを確認
3. Pico GPIO15 で処理時間を計測
4. 結果を DEVLOG に追記（フリーズが再発したら `RFCT120` に退避）


---

## RFCT120 フォールバック版の実機再確認 (2026-09-30)

Pico の LCD 表示環境を復旧したうえで（st7789_mpy ファームウェアを再書き込み）、
フォールバック版 `RFCT120.hex`（2026-05-03 ビルド、ORG 8000H、モニタ ROM 経由でロード）で1局対局した。

- **終局まで打ち切れた（フリーズなし）**
- AI の強さの体感: 強い

RFCT120 は `ENDGAME_THRESHOLD EQU 0` で終盤完全読みを呼ばないため、
この結果は「フォールバック版が今も使える」ことの確認であり、
**RFCT150 のフリーズ修正（commit 380ee94）の実機確認は引き続き未実施**。

---

## RFCT120 でも2回パスでループから戻らないバグを発見 (2026-10-30)

ユーザーの実機対局で判明（記録のみ・未調査）。

- **症状**: 終盤で**両者とも打つ手がない（2回連続パス）**状態になると、ループから戻ってこなくなる
- RFCT120（終盤完全読みなし）でも起きる＝完全読み（AIset_EG）とは別の経路の可能性がある（未確認）
- **次の一手**: **棋譜を保存して同じ局面を再現できるようにする** → 再現 → 原因特定・修正
- 修正後に RFCT150 のフリーズ修正（commit 380ee94）の実機確認もあわせて行う
- 11/28 の対戦デモまでに直らなければ、その局面になったら手動で終局させる前提で持っていく（`PLAN_2026Q4.md`）

---

## RFCT150 フリーズ修正後も実機でフリーズしていた（2026-09 上旬、2026-11-09 に報告）

commit 380ee94（`SF_OLOOP` の `LD D,0` → `LD B,0`）の修正後、**2026-09-03 から2〜3日以内**に
ユーザーが実機で確認していた（記録が残っておらず、11/09 にユーザーの記憶として報告）。

- 版: `RFCT150.hex`（モニタ ROM 経由でロード）
- 結果: **フリーズした** → 380ee94 の修正だけでは直っていない
- 処理時間: Pico で計測できる環境だったが、値は記憶になし → 未記録
- フリーズした局面（完全読みの最中か、2回パスの局面か）は不明

### 考察（未検証）

- 380ee94 で直したバグ（POS_ORDER_D3 の不定 RAM 読み出し）自体は実在するが、フリーズの原因は他にもある
- RFCT120 でも「2回パスでループから戻らない」（2026-10-30 の節）ので、同じ原因の可能性がある。
  ただし RFCT150 のフリーズが2回パスの局面だったかどうかは確認できていない
- 2回パスのバグを棋譜から再現して直したら、RFCT150 でも同じ局面と完全読みの局面の両方を確かめる

---

## Pico での棋譜記録と PC ビューアを追加 (2026-11-09)

2回パスのバグ・RFCT150 のフリーズを再現するため、対局を Pico のフラッシュに記録し、PC で1手ずつ見られるようにした。
Z80 側は変更なし。**PC 上の模擬テストのみ済み、実機は未確認**。

### Pico 側（`othelloGUI/kifu.py`、`gameDisplay.py` から呼ぶ）

- 1局1ファイル、`/kifu/K0001.txt` から通し番号（起動時に既存の最大番号＋1）。最新 50 局だけ残す
- Z80 から受けた行を BS 処理してそのまま記録し、Pico が足す情報は `# ` 行にする（ファイルは ASCII のみ）

  | 行 | 意味 |
  |---|---|
  | `# KIFU K0012 session=K0011 game=2` | 棋譜番号・この起動で最初の棋譜番号・起動後何局目か |
  | `# Z80 RFCT120` | 版（`gameDisplay.py` の `Z80_VER`。ROM を替えたら書き換える） |
  | `# MOVE 1 X C4 (YOU)` / `(AI)` | 確定した手。次の盤面が届いた時点で確定、`NG` なら取り消す |
  | `# TIME 687ms` | GPIO15 の High 時間（AI の思考時間） |
  | `# FREEZE? AI thinking >60s` | AI の思考が 60 秒を超えた。LCD の時間欄にも `FREEZE?` を出す |
  | `# IDLE >60s (last: ...)` | AI 思考中以外で受信が 60 秒途切れた（人の長考か、思考外のループ） |
  | `# END ...` | 終局・中断。これがない棋譜は途中で止まった局 |

- 開始は `You go first` / `AI goes first`。Pico が対局の途中で起動したら `(recording started mid-game)` で始める
- **書き込みは受信が 300ms 途切れたときだけ**（フラッシュ書き込み中は割り込みが止まり、32 バイトの UART FIFO があふれるため）。
  毎回 open → 追記 → close なので、フリーズ後に電源を切っても直前の局面まで残る。UART の rxbuf を 2048 に拡大

### PC 側（`python/kifu_viewer.py`）

- `python kifu_viewer.py local/kifu/K0012.txt`：← → で1手ずつ、人の手は赤枠・AI の手はシアン枠、一覧に思考時間
- Z80 の盤面を Python のルールで計算した盤面と照合し、違うマスを橙の × で示す（返し忘れ等の検出）。
  PASS なのに打てる手がある、石数表示が盤面と違う、なども警告する
- `--check` で GUI なしの手順・警告一覧

### 確認したこと（PC 上の模擬）

ランダム対局 11 局を Z80 の出力形式で `kifu.py` に流し、ビューアで読み戻した。
手順の復元（警告 0）、不正手 `NG` の取り消し、盤面破損の検出、AI 思考 60 秒超での `FREEZE?` 記録、
50 局（テストでは 5 局）を超えた分の削除、途中起動＋2回パス終局（replay.txt 後半）を確認。

### 使い方

1. Pico に `kifu.py` を追加し、`gameDisplay.py` を `main.py` として上書き
2. 対局後 Thonny のファイル画面か `mpremote cp :kifu/K0012.txt local/kifu/` で PC へ
3. `python python/kifu_viewer.py local/kifu/K0012.txt`

### 訂正: モジュール名を `kifu.py` → `kifu_rec.py` に変更（同日）

実機で `AttributeError: 'module' object has no attribute 'Kifu'`。
MicroPython の `import kifu` は `kifu.py` より先に同名のディレクトリ `/kifu`（棋譜フォルダ）を見つけ、
空のパッケージとして読み込む。1回目の起動で `/kifu` が作られるので、2回目以降で必ず起きる。
PC の模擬テストでは、モジュールとフォルダが別の場所にあったため再現しなかった。
棋譜フォルダ `/kifu` はそのままにし、モジュール名を `kifu_rec.py` に変えた。
Pico 上の古い `kifu.py` は不要（残っていても読まれない）。

### 実機確認（同日）

Pico に `kifu_rec.py` と `main.py`（gameDisplay.py）を入れ、`RFCT120.hex`（モニタ ROM 経由）で1局対局。
**記録・取り出し（Thonny）・ビューアでの再現とも正常**。

- 棋譜 `K0001.txt`（14KB）：人が先手（黒）、60 手で終局、**黒 51 – 白 13 で人の勝ち**。フリーズなし
- **1回パス（AI PASS）の局面は正常に処理**され、対局が続いた。ビューアの照合も警告 0
- AI の思考時間（GPIO15、29 手）：最大 2372ms、平均 1045ms、終盤は 73〜228ms
- 2回パスの局面は今回は出ていない → 引き続き、出たときの棋譜を待つ

補足: Thonny の「ダウンロード」は、ファイル画面の上半分で開いているフォルダに保存される（保存先は聞かれない）。

---

## 2回パスでループから戻らないバグ：原因候補の特定と修正 (2026-11-09)

### コードを読んでわかったこと（RFCT120.ASM）

- パス判定（`HasAnyLegalMove` → `IsLegalMove` → `TryDirCount`）と、2回パスで `GameOver` に進む流れ
  （`DT_PassCommon` → `DT_EndByPass` → `GameOver` → `GO_WAIT`）には問題が見当たらない
- **`AIset` は、打てる手があるのに何も打たずに戻ることがある**
  1. 最善手の初期スコアは `NM_SCORE_MIN = -8192`（:128）で、候補手は**これを超えたときだけ**採用（:1460-1461）
  2. 終盤（空き<18）の評価値は `(石数差 + 確定石差) × 100`（`EL_LATE`）で **±12800** まで振れる
     （定数のコメントの「max ≈ 9600」は過小）
  3. AI 側から見て (石数差 + 確定石差) ≤ −82 だと全候補手が −8192 以下になり、
     `NM_ROOT_POS = 0FFH` のまま `RET Z`（:1479）。コメントは「DoTurn 側でパス処理」だが、`DoTurn` にその処理はない
  4. AI は打たず `AI PASS` も出さずに手番が人へ移る。人に打つ手がないと
     `YOU PASS`（連続1）→ AI は打てる手があるので連続0に戻る → 打たない → `YOU PASS` … と**2回パスにならず無限ループ**
- 人に打つ手がある場合は、AI が黙って1手飛ばすだけで対局は続く（気づきにくい）
- 裏付け: 11/09 の棋譜 K0001（人 51 – 13 で勝ち）で AI の `Eval` は終盤 **−6200** まで下がっていた（しきい値まで約 2000）
- **RFCT150 / RF150ROM にも同じコードがある**（空き5以上では AIset を使う）→ RFCT150 が修正後もフリーズした原因の可能性

### 修正（案A）: `asm/RFCT120_CP.ASM`

`AIset` で、まだ手が決まっていない（`NM_ROOT_POS = 0FFH`）ときはスコア比較をせずに最初の合法手を採用する（`AS_ACCEPT`）。

```asm
        LD   A,(NM_ROOT_POS)
        CP   0FFH
        JR   Z,AS_ACCEPT        ; 未決定 → スコア比較せず採用
        ...（従来のスコア比較）
AS_ACCEPT:
        LD   (NM_ROOT_SCORE),HL
```

採用後は `NM_ROOT_SCORE` が −8192 未満になりうるが、β-cutoff の加算は ±12800 同士でも ±25600 に収まり、16bit であふれない。
案B（`NM_SCORE_MIN` を `0C000H` に下げ、`NMR_INIT` の `0E0H` 直書きも変更）は今回は見送り。

**アセンブル・実機確認は未実施（ユーザーが行う）。** 仮説の Python での裏付けも未実施。

### 次回作業の手順

1. `RFCT120_CP.ASM` をアセンブル（Errors 0 を確認）→ `RFCT120_CP.hex`
2. Pico の `gameDisplay.py` の `Z80_VER` を `"RFCT120_CP"` にして入れ直す
3. 人が AI を大差で圧倒する終盤まで対局し、棋譜を残す。確認点:
   - AI が毎回手を打つか `AI PASS` を出す（黙って手番を飛ばさない）
   - 人が打てない局面で、ループせずに `Game ended by consecutive passes.` か終局になる
4. （任意）修正前の `RFCT120.hex` でも大差の局面の棋譜を取り、AI が黙って手番を飛ばす跡を確認する（仮説の裏付け）
5. 確認できたら RFCT150 / RF150ROM に同じ修正を入れる
6. （任意）`kifu_viewer.py` に「AI の手番なのに手も PASS もない」の警告を追加する

### 進捗 (2026-11-10〜11)

- `RFCT120_CP.ASM` をアセンブル: **Errors 0 / Warnings 0**。追加箇所は 8BB9〜8BD2（`JR Z,AS_ACCEPT` の飛び先も正しい）。
  `NM_ROOT_POS` は `AIset` 先頭で毎手 FFH に初期化されるので、`AS_ACCEPT` に入るのは各手番の最初の合法手だけ
- 実機で対局を始め、途中までエラーは出ていない。ただし発動条件（AI の `Eval` が約 −8200 以下）まで届いたかは未確認
  → **修正の確認はまだ**。棋譜で `Eval` の最低値と、AI が黙って手番を飛ばしていないかを見る
- 条件まで届かない場合は、人が大勝する局面を意図して作る方法を検討する

---

## RFCT150_CP.ASM を作成：2回パスの修正を RFCT150 に移植 (2026-11-12)

RFCT120_CP の実機対局では、修正が働く局面（AI の `Eval` が約 −8200 以下）まで持っていきにくい
（K0004：60 手で正常終局、`Eval` の最低値は −2600）。テスト用にしきい値をいじる版は作らず、
RFCT150 に同じ修正を入れた `RFCT150_CP.ASM` を作り、手が空いたときに実機で終盤の無限ループが起きないかを見る。

- `RFCT150.ASM` をコピーし、`AIset` に RFCT120_CP と同じ `AS_ACCEPT`（最初の合法手を無条件で採用）を追加。差分はこの1箇所とヘッダの履歴だけ
- 完全読み `AIset_EG` は、もともと最初の合法手を無条件で採用している（`EG_BESTROW=FFH` で `AEGM_UPDATE` へ飛ぶ）ので、打たずに戻る経路はない → 修正不要
- **アセンブル・実機確認は未実施（ユーザーが行う）**。Pico の `gameDisplay.py` の `Z80_VER` を `"RFCT150_CP"` にしてから対局すること
- 確認点: 終盤（空き5以上は AIset、空き4以下は AIset_EG）でフリーズや無限ループが起きないか。止まったら棋譜（`# FREEZE?` / `# IDLE`）で局面を見る
- RF150ROM への移植は、RFCT150_CP の確認が取れてから

---

## 実機対局の結果と RFCT150 フリーズの原因特定 (2026-11-12)

### RFCT120_CP：2回パス修正（AS_ACCEPT）が働いた跡あり（K0008）

K0002〜K0010 は RFCT120_CP。いずれも終局まで進み、フリーズなし。
**K0008 の 59 手目で AI の `Eval:-8500`**（修正前なら打たずに戻るしきい値 −8192 より下）だったが、
AI は B7 に打って 60 手で正常終局（ビューアの `--check` 警告 0）。AS_ACCEPT が働いたと見てよい。
（人が打てない局面での2回パス終局そのものは、まだ見ていない）

### RFCT150_CP：完全読みで停止（K0011）

※ 棋譜の版名は `RFCT120_CP` のままだが、実際は RFCT150_CP で対局（ユーザー確認）。

56 手目 AI G8 → `YOU PASS` → AI 番（空き A7/B7/A8/B8 の 4 → `AIset_EG`）で `# FREEZE? AI thinking >60s`。

### 原因：`EG_GetSaveAddr` が BC を壊す（RFCT150 作成時 2026-05-03 から）

- `SF_HasMove` は B=row, C=col を求めた**後で** `EG_GetSaveAddr` → `SaveBoard` → `ApplyMove` の順に呼ぶ
- `EG_GetSaveAddr` は depth ≥ 2 で `LD BC,BOARD_EG_SAVES` / `ADD HL,BC` を使うので **BC = 8417H** になる
- `ApplyMove` に row=84H, col=17H が渡り、全方向 `InRange` 失敗 → `AM_Fail`（**盤面は変わらない**）
- 深さ 2 以上の着手がすべて空打ち → 盤面が埋まらず終局しない → 再帰が止まらない
- depth 11 の退避先（8417H+9×64）が `EG_DEPTH`(8696H) に重なり、変数・スタックを上書きして暴走。
  上書きで `EG_DEPTH` が偶然小さくなると抜けてくることもある → 「止まったり止まらなかったり」
- depth 0（AIset_EG 自身）と depth 1（BOARD_SAVE2）は BC を壊さないので正しく動く。
  閾値 2 の頃は depth 2 で着手が起きるのは相手パス時だけでまれ、閾値 4 で常態化した
- K0011 は depth 1 で人がパス（SF_Pass）→ depth 2 で AI が着手、という経路で、まさに該当
- 通常探索の `NM_GetSaveBuf` も BC を壊すが、呼んだ直後に BC を使わないので無害

### 修正（`asm/RFCT150_CP.ASM`）

`EG_GetSaveAddr` の depth ≥ 2 の経路で `PUSH BC` / `POP BC`（ヘッダの Destroys も AF, HL に）。
呼び出し元（SaveBoard 前・RestoreBoard 前）は無変更。RF150ROM / RFCT150 にも同じコードがある（未修正）。

**机上確認のみ（エミュレータ実行は未実施）。アセンブル・実機確認はユーザーが行う。**

### 見つけたが今回は直さない（手の質の問題で、フリーズの原因ではない）

- `SF_OUPDATE` の β-cutoff で `SF_RET` へ抜けるとき、A が `best − beta` のまま返る（本来は `best`）
- 符号付き比較を `SUB` + `JP M/P` で行っておりオーバーフローを見ていない。
  例: 親の alpha が 81H（beta = 7FH）のとき best ≤ −2 で誤って β-cutoff する
- → 完全読みの手が最善でないことがある。12 月以降に Python（measure_eg_nodes.py）と照合して直す

### 次回の手順

1. `RFCT150_CP.ASM` をアセンブル（Errors 0）→ Pico の `Z80_VER` を `"RFCT150_CP"` にして対局
2. 終盤（空き 4 以下）で止まらないか、特に相手パス直後の完全読みを確認。K0011 と同じ局面が出れば理想
3. 確認できたら RF150ROM に同じ修正（AS_ACCEPT と EG_GetSaveAddr）を入れる

### 実機確認（同日）：修正後の RFCT150_CP で2局、フリーズなし

`RFCT150_CP.ASM` をアセンブル（**Errors 0 / Warnings 0**）、モニタ ROM 経由で2局。

- K0012：60 手で終局（白 AI 43–21）。完全読みは 57 手目 H7（空き4）・59 手目 H5、いずれも数百 ms 以内。中盤に `YOU PASS` 1回
- K0013：60 手で終局（白 人 41–23）。完全読みは 57 手目 B7（空き4）など。空き2で `AI PASS` → 人 → AI が最後の1マス
- ビューア `--check` は2局とも警告 0

空き4の完全読みでは探索内の depth 2 着手がほぼ必ず起きるので、修正前なら止まっていたはずの局面を通過した。
**K0011 と同じ「人のパス直後に AI が完全読み」の流れはまだ出ていない**（原因は同じ depth≥2 着手なので直っているはず）。

### RF150ROM へ移植（同日）

`asm/RF150ROM.ASM` に RFCT150_CP の修正2件（`AIset` の `AS_ACCEPT`、`EG_GetSaveAddr` の BC 保護）を入れた。
コメントを除いた命令の差分が RFCT150 → RFCT150_CP と完全に一致することを確認（追加 6 命令）。
ROM 版でも `AIset` 先頭で `NM_ROOT_POS` を毎手 FFH に初期化している。
（あわせて RFCT150_CP のヘッダ履歴の行順を修正、コードは無変更）

**アセンブル・EPROM 書き込み・実機確認は未実施（ユーザーが行う）。** Pico の `Z80_VER` は `"RF150ROM"` にして対局すること。

---

## RF150ROM の実機確認：ROM 単独起動で4局、フリーズ・無限ループなし (2026-11-13)

RFCT150_CP（モニタ ROM 経由）で終局まで止まらないことを確認したので、修正2件（`AS_ACCEPT`・`EG_GetSaveAddr` の BC 保護）入りの
`RF150ROM.ASM` をアセンブル（**Errors 0 / Warnings 0**）→ EPROM（27C256）に書き込み、**PC につながず ROM 単独で**対局した。

- 人の先手2局・後手2局の計4局、**すべてエラーなく終局**（フリーズ・無限ループなし）
- うち1局は**連続パス（2回パス）による終局**。引き分けではなく、石数で人の勝ちと正しく判定された
  → 2026-10-30 に判明した「2回パスでループから戻らない」局面を、修正版で正しく抜けられることを実機で確認

### 棋譜（Pico から取り出し・同日チェック）

ROM の4局は**おそらく K0018・K0019・K0023・K0024**（ユーザーの記憶による）。版名は Pico の `Z80_VER` を
書き換え忘れて全局 `RFCT150_CP`。人の先手が3局・後手が1局で「先手後手2局ずつ」とは合わないため、断定はしない。

| 棋譜 | 手番（人） | 手数 | 結果 | AI 最長思考 |
|---|---|---|---|---|
| K0018 | 先手 | 59 | **2回パスで終局**（57–6、空き1）、人の勝ち | 2304ms |
| K0019 | 後手 | 60 | 14–50 で人の勝ち | 2222ms |
| K0023 | 先手 | 60 | 31–33 で AI の勝ち | 4231ms |
| K0024 | 先手 | 60 | 47–17 で人の勝ち | 2585ms |

- K0018 の終局: 59 手目 人 A3 → `AI PASS` → `YOU PASS` → `Game ended by consecutive passes.`。53・56 手目にも `AI PASS` があり、どちらも対局が続いた
- `# FREEZE?` は全局 0。`kifu_viewer.py --check` の警告は K0024 の `IDLE`（人の入力待ちが 60 秒を超えた）1件だけ
- 同時に取り出した K0014〜K0017（4局とも終局、`IDLE` 計5件、FREEZE 0）は版不明。K0020〜K0022・K0025 は序盤でやり直した記録

**結論: RF150ROM を 11/28「第8回 自作CPUを語る会」に持っていく版とする。** 以降はバグ修正以外の改造をしない（閾値調整・TODO 36 は 12 月以降）。

---

## 棋譜分析：AI が隅の隣の斜めマス（X打ち）に打って隅を渡している (2026-11-13)

`local/kifu/` の終局した 19 局（K0001〜K0024、版は RFCT120_CP / RFCT150_CP / RF150ROM が混在）を集計した。

- **隅が空いているのに AI が X打ち（B2/G2/B7/G7）した回数: 47 回**（1局あたり約 2.5 回）
- そのうち **25 回は、人が 3 手以内にその隅を取った**
- 人（作者）の成績は 13 勝 5 敗（K0006 以降は 12 勝 2 敗）。隅を 3〜4 個取る局が多い

**原因の見当:** Z80 の `POS_WEIGHT` は符号なし 8bit なので、X打ちに負の点を付けられない（POS_WEIGHT_V2 は移植不可）。
X打ちの重みが低くても、ひっくり返す石の数などで点が上回ると打ってしまう。

**対策（12 月以降・11/28 版には入れない）:** 隅が空いている間は X打ちを大きく減点する（または他の手に下駄をはかせる）。
Python（`othello_mm3_ab.py`）で A/B テストしてから移植する。上の集計方法（AI の X打ち回数・直後に隅を取られた回数）を改善の指標に使う。

---

## 展示用に組み直し・電源の確認、凍結日を 11/26 に延期 (2026-11-21)

ユーザー報告（11/21）。コードの変更はなし。

- ブレッドボードから、**基板＋スイッチを載せた台（3D プリンターで製作）に組み直し、動作を確認**。Z80（Super AKI-80）・Pico・液晶だけで単体で動く
- **18650 バッテリー駆動・USB 電源での駆動を確認**
- 改造の凍結日を 11/21 から **11/26 に延期**（11/28 の準備として作業を続けるため）。持参版は引き続き `RF150ROM`
- 11/26 までに余裕があれば、Pico の表示を磨く（例: ボタン入力に合わせて石を置く位置を赤い点で表示）。Z80 側にも影響が出る可能性がある。**未着手**
- 同日、11/28 の卓上の立札向けに、2つのバグ（2回パスの無限ループ・完全読みの BC 破壊）の原因と対策を短くまとめた文面を作成（`local/tatefuda_bugfix.txt`、非公開）
- 同日、今後さらに強くする手法を検討し、`docs/TODO.md` に TODO 37 として推奨順つきで記録（X/C打ち減点 → 開放度・モビリティ・段階別重み → 手の並べ替え → 定石 → 辺パターン等。12 月以降）

---

## 第8回 自作CPUを語る会：本戦に急きょ参加し 2勝0敗、Z80 での参戦はこれで最後 (2026-11-28)

ユーザー報告（11/29）。コードの変更はなし。

- 持参版は **`RF150ROM`**（修正2件入り・11/13 に ROM 単独で4局終局を確認した版）
- 展示（対戦デモ）のつもりだったが、**急きょ本戦に参加**。対戦は4人
- **総当たりで 2勝0敗**。ただし2勝とも**相手側のフリーズ・エラーによるもの**で、盤上の内容で勝ったわけではない
- **RF150ROM はフリーズしなかった**（ユーザー報告・11/29）。ただし相手のフリーズ等で、**どの対局も最後まで戦えなかった**
  （第7回の2敗はどちらも自分のフリーズによる時間切れ負けだったので、自分が落ちないことは本番で確かめられた。終局まで指した対局はない）

### 決定：Z80 での参戦はこれで最後

不完全ではあるが（TODO 36 の完全読みの手の質、TODO 33/37 の評価関数の弱さ、SF_NODE_CAP 未実装が残る）、
**Z80（Super AKI-80）での大会参戦は今回で終わりにする**とユーザーが決定した。
これに伴い、改造の凍結（11/26〜）は役目を終えた。`RF150ROM` が Z80 版の最終参戦版となる。
TODO 33・36・37・SF_NODE_CAP は大会向けの期限がなくなった（手を付けるかは未定）。

---

## 今後の予定：2027 年の語る会に自作4bit CPU（TB-04 ver3）のオセロで参加予定 (2026-11-29 ユーザー発言・12-21 記録)

ルート（`F:\ClaudeCode`）のセッションでのユーザー発言（ルートの `PLAN_2027.md`）。コードの変更はなし。

- 2027 年の「自作CPUを語る会」に参加するつもり
- TB-04 ver3 は 2027 年 11 月の完成でよい。オセロもそのころ ver3 用ができていればよい
- Z80 版（RF150ROM）は引き続き最終参戦版のまま。TODO 33/36/37・SF_NODE_CAP は期限なし

---

## Z80-Othello の作業はひと区切り (2026-12-21)

コードの変更はなし。

- 履歴・メモリを読み込み、残っている作業を整理した（TODO 33/36/37・SF_NODE_CAP・`RFCT150.ASM` への修正の未移植・Pico の赤い点の表示。いずれも期限なし）
- TB-04 ver3 用のオセロは、TB-04 ver3 のディレクトリか新しいディレクトリで進めるかもしれない（ユーザー発言・未定）。
  流用候補は `python/othello_mm3_ab.py`・`kifu_viewer.py`・`othelloGUI/`・`docs/ARCHITECTURE.md`・`docs/PITFALLS.md`・棋譜分析の結果
- このリポジトリには、必要になったら戻ってくる（ユーザー発言）

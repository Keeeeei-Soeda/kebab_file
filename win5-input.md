# WIN5 入力導線（netkeiba fetch）

fetch をメイン、手入力をバックアップとして、WIN5 対象5レースの
出走馬・頭数・単勝オッズを取り込み、見送り判定（`judge`）に流す。

**判断軸はオッズの種類で自動分岐する**（訂正版 v2）。

| モード | 条件 | 判断軸 |
|---|---|---|
| **暫定（ability）** | 1レースでも `odds_status=yoso` | **能力値**（F1〜F6、F7オフ） |
| **本番（market）** | すべて `result` / `manual` | **確定オッズ**（市場） |
| **no_odds** | 単勝が取れないレースあり | 判定保留 |

---

## 使い方

```bash
# 当日（または指定日）の WIN5 対象を自動特定して取得 → 判定
npm run win5 -- --date 2026-08-29 --fetch

# キャッシュ再計算（モード分岐・能力スコア込み）
npm run win5 -- --date 2026-08-29 --recalc --json output/win5/2026-08-29.json

# race_id を手動指定（12桁×5）
npm run win5 -- --ids 202607030306,202604030307,202601020311,202607030307,202604030308 --fetch

# 失敗/直前微調整レースだけ手入力で上書き → 再計算
npm run win5 -- --date 2026-08-29 --fetch --race "中京7R,2.7,16"
npm run win5 -- --recalc --race "中京7R,2.7,16"

# 手入力のみ（本番モード扱い）
npm run win5 -- --race "中京6R,1.6,16" --race "新潟7R,4.1,18" ...
```

`--race` 形式: `ラベル,1番人気オッズ,頭数[,人気2〜4のオッズ...]`

直近の fetch 結果は `output/win5/last-fetch.json` に保存（`--recalc` 用）。
UI 用は `output/win5/ui-latest.json`。

過去日の答え合わせ（2手法比較）は `--with-results` で着順を付けて `review` を保存する。

```bash
npm run win5 -- --date YYYY-MM-DD --fetch --with-results --json output/win5/YYYY-MM-DD.json
```

### 定期更新（本番）

VPS cron で週次ライフサイクル（仮ページ→本ページ化→オッズ→結果）。詳細は **`docs/ops/win5-cron.md`**。

```bash
npm run win5:lifecycle              # JST スロットから dispatch
npm run win5:lifecycle -- placeholder
npm run win5:lifecycle -- upgrade
./scripts/win5-lifecycle.sh --force odds
```

旧 `win5:refresh` / `win5-refresh.sh` は互換用。本番 crontab は lifecycle を使う。
---

## 取得元

| データ | 方法 | URL |
|---|---|---|
| WIN5対象5R | 静的HTML | `https://race.netkeiba.com/top/win5.html?kaisai_date=YYYYMMDD` |
| 出馬表 | 静的HTML | `https://race.netkeiba.com/race/shutuba.html?race_id={12桁}` |
| 単勝オッズ | AJAX JSON | `https://race.netkeiba.com/api/api_get_jra_odds.html?race_id=...&type=1&action=init` |

- Playwright は不要（`type=1` で JSON 取得可）
- レース間は既定 **1秒** 間隔（`--gap`）
- 自分用・週1・5レース程度の軽負荷前提。本格公開時は JRA-VAN 再検討

---

## モード詳細

### 暫定モード（能力値）

- 本命: `win_score` 上位（リーク防止は `StartStore` / `snapshotBefore`）
- 荒れ度: 頭数 + 予想オッズの割れ + **能力拮抗（A3）**＝ `computeArasa`
- 週タイプ・買い目: 上記 firmness から既存 `decideWin5` / UI 配分
- 明示: 「確定オッズ前の能力値ベース予想」「勝てるとは言わない」

### 本番モード（確定オッズ）

- 本命: 人気／オッズ順
- 荒れ度: 頭数 + 確定オッズのみ（A3 なし＝既存 `judgeArasa`）
- 能力値は並び・判定に使わない

オッズ時点は API の `official_datetime` を **JST 壁時計**として保存・表示する（`（JST）` 明示）。  
`Date` のローカル／UTC 解釈には乗せない（`src/netkeiba/jstTime.ts` / `web/src/lib/jstTime.ts`）。

---

## 実装

```
src/netkeiba/
  mode.ts         yoso/result → ability/market
  abilityScore.ts 暫定モードの能力スコアリング
  types.ts
  http.ts / shutuba.ts / odds.ts / win5Targets.ts / fetchRace.ts
  toJudge.ts      本番モード用 judge 入力
  report.ts
src/cli-win5.ts
```

---

## 合格条件

- [x] WIN5対象5レースを自動特定 or `--ids` 手動指定
- [x] 頭数・オッズを取得し judge 入力形に整形
- [x] `decideWin5` に接続し総合判定
- [x] 手入力で任意レースを上書き → 再計算
- [x] status=yoso → 暫定（能力値で本命・週タイプ・買い目）
- [x] status=result → 本番（確定オッズ）
- [x] 8/29 現データで暫定モード＝能力値判断を確認

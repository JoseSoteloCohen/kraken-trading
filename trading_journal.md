# Paper Trading Journal

Tracks Claude's market recommendations/decisions vs. actual outcomes, to assess accuracy over time.

Setup:
- Kraken CLI v0.3.2, installed via WSL Ubuntu (`wsl -d Ubuntu -- kraken ...`)
- Spot paper account initialized: $10,000 USD, 0.26% taker fee, 0% slippage
- Reset anytime with `kraken paper reset`

## How entries work

Each entry below is added when Claude makes a recommendation/trade. Later, the "Outcome" section is filled in by re-checking `kraken ticker` and `kraken paper status`.

Entry template:

```
### YYYY-MM-DD HH:MM — PAIR
- Market snapshot: price, relevant context/indicators discussed
- Recommendation/reasoning: what Claude suggested and why
- Action taken: paper order placed (order_id, side, volume, price, fee) or "no action"
- Prediction: expected direction/target and timeframe to review by
- Review (filled in later): actual price at review time, outcome vs. prediction, was the reasoning correct?
```

---

## Entries

### 2026-06-15 — BTCEUR
- Market snapshot: price ~€56,412 (last close €56,166 on 2026-06-14). Regime BEAR (200d MA €66,446).
  Donchian: 20d-high €66,417 (entry trigger +0.5% = ~€66,750) -> hold/flat, far below. EMA bear
  (21=€57,751 < 55=€61,191). Two-stage exit channels (Run 19): tight 8d-low €52,923 / wide 10d-low
  €52,923 (n/a, no open position). levels_watch.md triggers: downside €51,000 / upside €57,500 —
  neither broken (price is between them, chopping).
- Recommendation/reasoning: FLAT. No confirmed break of either watch level, no Donchian entry
  trigger, EMA and regime both bearish, no both-systems-agree LONG signal. Per the skill, no
  confirmed break = no trade.
- Action taken: no action.
- Prediction: stay FLAT; watch daily for a confirmed close beyond €51,000 (down) or €57,500 (up)
  with >=0.5-1% margin. Re-check at next weekly review (~2026-06-22) or sooner on a confirmed break.
- Review: BTC 06-15 closed €57,189 — stayed below the €57,500 upside trigger; no break. FLAT correct. 06-16 drifted back toward ~€56,600.

### 2026-06-15 — ETHEUR
- Market snapshot: price ~€1,478.72 (last close €1,481 on 2026-06-14). Regime BEAR (200d MA €2,060).
  Donchian: 20d-high €1,815 (entry trigger +0.5% = ~€1,824) -> hold/flat, far below. EMA bear
  (21=€1,556 < 55=€1,713). Two-stage exit channels (Run 19): tight 8d-low €1,364 / wide 10d-low
  €1,364 (n/a, no open position). levels_watch.md triggers: downside €1,400 / upside €1,550 —
  neither broken (price consolidating near support).
- Recommendation/reasoning: FLAT. No confirmed break of either watch level, no Donchian entry
  trigger, EMA and regime both bearish, no both-systems-agree LONG signal. Per the skill, no
  confirmed break = no trade.
- Action taken: no action.
- Prediction: stay FLAT; watch daily for a confirmed close beyond €1,400 (down) or €1,550 (up)
  with >=0.5-1% margin. Re-check at next weekly review (~2026-06-22) or sooner on a confirmed break.
- Review: ETH 06-15 closed €1,549 — just under the €1,550 trigger and well below the €1,558 confirm level; the intraday relief-rally spike (high €1,594) faded by the close. FLAT correct.

### 2026-06-15 21:36 — ETHEUR
- Market snapshot: intraday re-check (US–Iran peace-deal relief rally lifted both pairs). ETH price ~€1,567, today's in-progress daily candle high €1,594, poking ~1.2% ABOVE the €1,550 upside trigger — but this is the IN-PROGRESS candle, NOT a confirmed daily close. Regime BEAR (200d MA €2,055), EMA bear (21=€1,557 < 55=€1,708), still far below the Donchian 20d-high €1,780. BTC similar lift to ~€57,300, still ~0.3% BELOW its €57,500 trigger.
- Recommendation/reasoning: FLAT — do not chase. The break is unconfirmed (intraday poke, not a daily close; Run 5 showed these whipsaw), the catalyst is macro relief not ETH-specific, and the structure is still bearish. No both-systems agreement.
- Action taken: no action.
- Prediction: decision is the 00:00 UTC daily close. Confirm = a daily CLOSE ≥ ~€1,558 (ETH) or ~€57,790 (BTC) → CAUTIOUS reduced-size LONG candidate to review (never auto-trade). A fade back under = stay FLAT. The GitHub Actions watcher (watch.py --confirmed) catches the confirmed close at 00:10 UTC.
- Review: Confirmed NO break — ETH 06-15 closed €1,549, below the €1,558 confirm level. The intraday poke faded exactly as flagged; waiting for the daily close avoided a whipsaw (validates the Run 5 break-quality discipline).

### 2026-06-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,527. Regime BEAR (200d MA €66,231). EMA 21/55 bear (57,630/60,903). Donchian 20d-high €63,991. Two-stage exit tight8 €53,294/wide10 €52,923. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,543. Regime BEAR (200d MA €2,050). EMA 21/55 bear (1,555/1,702). Donchian 20d-high €1,741. Two-stage exit tight8 €1,405/wide10 €1,364. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,014. Regime BEAR (200d MA €66,119). EMA 21/55 bear (57,483/60,729). Donchian 20d-high €63,275. Two-stage exit tight8 €53,294/wide10 €53,294. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,520. Regime BEAR (200d MA €2,044). EMA 21/55 bear (1,552/1,695). Donchian 20d-high €1,732. Two-stage exit tight8 €1,405/wide10 €1,405. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,889. Regime BEAR (200d MA €66,004). EMA 21/55 bear (57,247/60,520). Donchian 20d-high €63,275. Two-stage exit tight8 €53,294/wide10 €53,294. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,492. Regime BEAR (200d MA €2,039). EMA 21/55 bear (1,546/1,688). Donchian 20d-high €1,732. Two-stage exit tight8 €1,405/wide10 €1,405. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,369. Regime BEAR (200d MA €65,909). EMA 21/55 bear (57,077/60,336). Donchian 20d-high €63,275. Two-stage exit tight8 €54,889/wide10 €53,294. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,491. Regime BEAR (200d MA €2,034). EMA 21/55 bear (1,541/1,681). Donchian 20d-high €1,732. Two-stage exit tight8 €1,440/wide10 €1,405. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,020. Regime BEAR (200d MA €65,796). EMA 21/55 bear (56,981/60,182). Donchian 20d-high €63,167. Two-stage exit tight8 €54,889/wide10 €53,294. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,517. Regime BEAR (200d MA €2,029). EMA 21/55 bear (1,539/1,675). Donchian 20d-high €1,722. Two-stage exit tight8 €1,440/wide10 €1,405. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,170. Regime BEAR (200d MA €65,672). EMA 21/55 bear (56,816/60,003). Donchian 20d-high €61,319. Two-stage exit tight8 €54,889/wide10 €54,889. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,488. Regime BEAR (200d MA €2,023). EMA 21/55 bear (1,534/1,668). Donchian 20d-high €1,722. Two-stage exit tight8 €1,453/wide10 €1,440. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,979. Regime BEAR (200d MA €65,556). EMA 21/55 bear (56,740/59,859). Donchian 20d-high €57,385. Two-stage exit tight8 €54,889/wide10 €54,889. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,511. Regime BEAR (200d MA €2,017). EMA 21/55 bear (1,532/1,663). Donchian 20d-high €1,599. Two-stage exit tight8 €1,487/wide10 €1,440. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,061. Regime BEAR (200d MA €65,447). EMA 21/55 bear (56,587/59,688). Donchian 20d-high €57,189. Two-stage exit tight8 €54,889/wide10 €54,889. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,463. Regime BEAR (200d MA €2,011). EMA 21/55 bear (1,526/1,656). Donchian 20d-high €1,560. Two-stage exit tight8 €1,488/wide10 €1,453. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€53,720. Regime BEAR (200d MA €65,332). EMA 21/55 bear (56,327/59,475). Donchian 20d-high €57,189. Two-stage exit tight8 €54,889/wide10 €54,889. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,426. Regime BEAR (200d MA €2,005). EMA 21/55 bear (1,517/1,647). Donchian 20d-high €1,549. Two-stage exit tight8 €1,463/wide10 €1,463. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,554. Regime BEAR (200d MA €65,206). EMA 21/55 bear (55,984/59,228). Donchian 20d-high €57,189. Two-stage exit tight8 €53,720/wide10 €53,720. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,377. Regime BEAR (200d MA €1,999). EMA 21/55 bear (1,504/1,638). Donchian 20d-high €1,549. Two-stage exit tight8 €1,426/wide10 €1,426. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,726. Regime BEAR (200d MA €65,080). EMA 21/55 bear (55,688/58,996). Donchian 20d-high €57,189. Two-stage exit tight8 €52,554/wide10 €52,554. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,385. Regime BEAR (200d MA €1,993). EMA 21/55 bear (1,493/1,629). Donchian 20d-high €1,549. Two-stage exit tight8 €1,377/wide10 €1,377. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,658. Regime BEAR (200d MA €64,945). EMA 21/55 bear (55,412/58,769). Donchian 20d-high €57,189. Two-stage exit tight8 €52,554/wide10 €52,554. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,381. Regime BEAR (200d MA €1,985). EMA 21/55 bear (1,483/1,620). Donchian 20d-high €1,549. Two-stage exit tight8 €1,377/wide10 €1,377. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,248. Regime BEAR (200d MA €64,813). EMA 21/55 bear (55,124/58,536). Donchian 20d-high €57,189. Two-stage exit tight8 €52,554/wide10 €52,554. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,379. Regime BEAR (200d MA €1,978). EMA 21/55 bear (1,474/1,611). Donchian 20d-high €1,549. Two-stage exit tight8 €1,377/wide10 €1,377. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,694. Regime BEAR (200d MA €64,683). EMA 21/55 bear (54,903/58,328). Donchian 20d-high €57,189. Two-stage exit tight8 €52,248/wide10 €52,248. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,410. Regime BEAR (200d MA €1,971). EMA 21/55 bear (1,468/1,604). Donchian 20d-high €1,549. Two-stage exit tight8 €1,377/wide10 €1,377. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€51,298. Regime BEAR (200d MA €64,554). EMA 21/55 bear (54,576/58,077). Donchian 20d-high €57,189. Two-stage exit tight8 €52,248/wide10 €52,248. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-06-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,376. Regime BEAR (200d MA €1,965). EMA 21/55 bear (1,459/1,596). Donchian 20d-high €1,549. Two-stage exit tight8 €1,377/wide10 €1,377. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€52,702. Regime BEAR (200d MA €64,433). EMA 21/55 bear (54,405/57,885). Donchian 20d-high €57,189. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,413. Regime BEAR (200d MA €1,959). EMA 21/55 bear (1,455/1,589). Donchian 20d-high €1,549. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-02 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€53,832. Regime BEAR (200d MA €64,327). EMA 21/55 bear (54,353/57,740). Donchian 20d-high €57,189. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-02 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,487. Regime BEAR (200d MA €1,953). EMA 21/55 bear (1,458/1,586). Donchian 20d-high €1,549. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,713. Regime BEAR (200d MA €64,232). EMA 21/55 bear (54,386/57,632). Donchian 20d-high €57,189. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,537. Regime BEAR (200d MA €1,948). EMA 21/55 bear (1,465/1,584). Donchian 20d-high €1,549. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,206. Regime BEAR (200d MA €64,135). EMA 21/55 bear (54,460/57,545). Donchian 20d-high €57,189. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,557. Regime BEAR (200d MA €1,943). EMA 21/55 bear (1,474/1,583). Donchian 20d-high €1,549. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,603. Regime BEAR (200d MA €64,046). EMA 21/55 bear (54,564/57,476). Donchian 20d-high €57,189. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,560. Regime BEAR (200d MA €1,939). EMA 21/55 bear (1,482/1,582). Donchian 20d-high €1,557. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,946. Regime BEAR (200d MA €63,961). EMA 21/55 bear (54,690/57,421). Donchian 20d-high €56,527. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,571. Regime BEAR (200d MA €1,935). EMA 21/55 bear (1,490/1,582). Donchian 20d-high €1,560. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,519. Regime BEAR (200d MA €63,862). EMA 21/55 bear (54,765/57,353). Donchian 20d-high €56,020. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,552. Regime BEAR (200d MA €1,930). EMA 21/55 bear (1,495/1,581). Donchian 20d-high €1,571. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,524. Regime BEAR (200d MA €63,758). EMA 21/55 bear (54,743/57,252). Donchian 20d-high €56,020. Two-stage exit tight8 €51,298/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,526. Regime BEAR (200d MA €1,925). EMA 21/55 bear (1,498/1,579). Donchian 20d-high €1,571. Two-stage exit tight8 €1,376/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,295. Regime BEAR (200d MA €63,656). EMA 21/55 bear (54,794/57,182). Donchian 20d-high €56,020. Two-stage exit tight8 €52,702/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,526. Regime BEAR (200d MA €1,920). EMA 21/55 bear (1,501/1,577). Donchian 20d-high €1,571. Two-stage exit tight8 €1,413/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,198. Regime BEAR (200d MA €63,560). EMA 21/55 bear (54,921/57,147). Donchian 20d-high €56,020. Two-stage exit tight8 €53,832/wide10 €51,298. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,574. Regime BEAR (200d MA €1,915). EMA 21/55 bear (1,507/1,577). Donchian 20d-high €1,571. Two-stage exit tight8 €1,487/wide10 €1,376. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,900. Regime BEAR (200d MA €63,469). EMA 21/55 bear (55,010/57,103). Donchian 20d-high €56,198. Two-stage exit tight8 €54,524/wide10 €52,702. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,566. Regime BEAR (200d MA €1,910). EMA 21/55 bear (1,513/1,576). Donchian 20d-high €1,574. Two-stage exit tight8 €1,526/wide10 €1,413. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,902. Regime BEAR (200d MA €63,377). EMA 21/55 bear (55,091/57,060). Donchian 20d-high €56,198. Two-stage exit tight8 €54,524/wide10 €53,832. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,584. Regime BEAR (200d MA €1,905). EMA 21/55 bear (1,519/1,577). Donchian 20d-high €1,574. Two-stage exit tight8 €1,526/wide10 €1,487. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,708. Regime BEAR (200d MA €63,280). EMA 21/55 bear (55,056/56,976). Donchian 20d-high €56,198. Two-stage exit tight8 €54,524/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,559. Regime BEAR (200d MA €1,901). EMA 21/55 bear (1,523/1,576). Donchian 20d-high €1,584. Two-stage exit tight8 €1,526/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,885. Regime BEAR (200d MA €63,194). EMA 21/55 bear (55,223/56,972). Donchian 20d-high €56,198. Two-stage exit tight8 €54,524/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,655. Regime BEAR (200d MA €1,897). EMA 21/55 bear (1,535/1,579). Donchian 20d-high €1,584. Two-stage exit tight8 €1,526/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,438. Regime BEAR (200d MA €63,103). EMA 21/55 bear (55,333/56,953). Donchian 20d-high €56,885. Two-stage exit tight8 €54,524/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,672. Regime BEAR (200d MA €1,893). EMA 21/55 bear (1,547/1,582). Donchian 20d-high €1,655. Two-stage exit tight8 €1,526/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,748. Regime BEAR (200d MA €63,009). EMA 21/55 bear (55,371/56,910). Donchian 20d-high €56,885. Two-stage exit tight8 €54,524/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,628. Regime BEAR (200d MA €1,888). EMA 21/55 bear (1,555/1,584). Donchian 20d-high €1,672. Two-stage exit tight8 €1,526/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,881. Regime BEAR (200d MA €62,919). EMA 21/55 bear (55,417/56,874). Donchian 20d-high €56,885. Two-stage exit tight8 €54,708/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,610. Regime BEAR (200d MA €1,884). EMA 21/55 bear (1,560/1,585). Donchian 20d-high €1,672. Two-stage exit tight8 €1,526/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,671. Regime BEAR (200d MA €62,826). EMA 21/55 bear (55,531/56,866). Donchian 20d-high €56,885. Two-stage exit tight8 €54,708/wide10 €54,524. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,628. Regime BEAR (200d MA €1,879). EMA 21/55 bear (1,566/1,586). Donchian 20d-high €1,672. Two-stage exit tight8 €1,559/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,615. Regime BEAR (200d MA €62,736). EMA 21/55 bear (55,630/56,857). Donchian 20d-high €56,885. Two-stage exit tight8 €54,708/wide10 €54,708. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,638. Regime BEAR (200d MA €1,875). EMA 21/55 bear (1,572/1,588). Donchian 20d-high €1,672. Two-stage exit tight8 €1,559/wide10 €1,526. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€57,129. Regime BEAR (200d MA €62,644). EMA 21/55 bear (55,766/56,867). Donchian 20d-high €56,885. Two-stage exit tight8 €54,708/wide10 €54,708. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,667. Regime BEAR (200d MA €1,870). EMA 21/55 bear (1,581/1,591). Donchian 20d-high €1,672. Two-stage exit tight8 €1,559/wide10 €1,559. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€58,333. Regime BEAR (200d MA €62,552). EMA 21/55 bear (55,999/56,919). Donchian 20d-high €57,129. Two-stage exit tight8 €54,708/wide10 €54,708. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,691. Regime BEAR (200d MA €1,866). EMA 21/55 bear (1,591/1,595). Donchian 20d-high €1,672. Two-stage exit tight8 €1,559/wide10 €1,559. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€57,924. Regime BEAR (200d MA €62,455). EMA 21/55 bear (56,174/56,955). Donchian 20d-high €58,333. Two-stage exit tight8 €55,748/wide10 €54,708. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,694. Regime BEAR (200d MA €1,861). EMA 21/55 bull (1,600/1,598). Donchian 20d-high €1,691. Two-stage exit tight8 €1,610/wide10 €1,559. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€57,186. Regime BEAR (200d MA €62,350). EMA 21/55 bear (56,266/56,964). Donchian 20d-high €58,333. Two-stage exit tight8 €55,748/wide10 €54,708. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,650. Regime BEAR (200d MA €1,855). EMA 21/55 bull (1,605/1,600). Donchian 20d-high €1,694. Two-stage exit tight8 €1,610/wide10 €1,559. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,389. Regime BEAR (200d MA €62,231). EMA 21/55 bear (56,277/56,943). Donchian 20d-high €58,333. Two-stage exit tight8 €55,748/wide10 €55,748. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,637. Regime BEAR (200d MA €1,850). EMA 21/55 bull (1,608/1,601). Donchian 20d-high €1,694. Two-stage exit tight8 €1,610/wide10 €1,610. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,586. Regime BEAR (200d MA €62,113). EMA 21/55 bear (56,306/56,930). Donchian 20d-high €58,333. Two-stage exit tight8 €55,881/wide10 €55,748. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,648. Regime BEAR (200d MA €1,844). EMA 21/55 bull (1,611/1,603). Donchian 20d-high €1,694. Two-stage exit tight8 €1,610/wide10 €1,610. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€57,350. Regime BEAR (200d MA €62,009). EMA 21/55 bear (56,400/56,945). Donchian 20d-high €58,333. Two-stage exit tight8 €56,389/wide10 €55,748. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,714. Regime BEAR (200d MA €1,839). EMA 21/55 bull (1,621/1,607). Donchian 20d-high €1,694. Two-stage exit tight8 €1,628/wide10 €1,610. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,055. Regime BEAR (200d MA €61,899). EMA 21/55 bear (56,369/56,913). Donchian 20d-high €58,333. Two-stage exit tight8 €56,389/wide10 €55,881. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,663. Regime BEAR (200d MA €1,834). EMA 21/55 bull (1,625/1,609). Donchian 20d-high €1,714. Two-stage exit tight8 €1,637/wide10 €1,610. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,095. Regime BEAR (200d MA €61,790). EMA 21/55 bear (56,344/56,884). Donchian 20d-high €58,333. Two-stage exit tight8 €56,055/wide10 €56,055. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,687. Regime BEAR (200d MA €1,829). EMA 21/55 bull (1,630/1,612). Donchian 20d-high €1,714. Two-stage exit tight8 €1,637/wide10 €1,628. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,743. Regime BEAR (200d MA €61,680). EMA 21/55 bear (56,289/56,843). Donchian 20d-high €58,333. Two-stage exit tight8 €56,055/wide10 €56,055. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,665. Regime BEAR (200d MA €1,824). EMA 21/55 bull (1,633/1,614). Donchian 20d-high €1,714. Two-stage exit tight8 €1,637/wide10 €1,637. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,176. Regime BEAR (200d MA €61,570). EMA 21/55 bear (56,279/56,820). Donchian 20d-high €58,333. Two-stage exit tight8 €55,743/wide10 €55,743. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,664. Regime BEAR (200d MA €1,819). EMA 21/55 bull (1,636/1,615). Donchian 20d-high €1,714. Two-stage exit tight8 €1,637/wide10 €1,637. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-31 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,500. Regime BEAR (200d MA €61,452). EMA 21/55 bear (56,117/56,737). Donchian 20d-high €58,333. Two-stage exit tight8 €55,743/wide10 €55,743. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-07-31 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,614. Regime BEAR (200d MA €1,814). EMA 21/55 bull (1,634/1,615). Donchian 20d-high €1,714. Two-stage exit tight8 €1,637/wide10 €1,637. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,487. Regime BEAR (200d MA €61,314). EMA 21/55 bear (55,969/56,656). Donchian 20d-high €58,333. Two-stage exit tight8 €54,500/wide10 €54,500. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,601. Regime BEAR (200d MA €1,808). EMA 21/55 bull (1,631/1,615). Donchian 20d-high €1,714. Two-stage exit tight8 €1,614/wide10 €1,614. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-02 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,022. Regime BEAR (200d MA €61,173). EMA 21/55 bear (55,883/56,598). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-02 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,632. Regime BEAR (200d MA €1,802). EMA 21/55 bull (1,631/1,615). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,154. Regime BEAR (200d MA €61,037). EMA 21/55 bear (55,817/56,547). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,615. Regime BEAR (200d MA €1,795). EMA 21/55 bull (1,630/1,615). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,556. Regime BEAR (200d MA €60,903). EMA 21/55 bear (55,793/56,511). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,621. Regime BEAR (200d MA €1,789). EMA 21/55 bull (1,629/1,616). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,901. Regime BEAR (200d MA €60,773). EMA 21/55 bear (55,803/56,489). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,650. Regime BEAR (200d MA €1,783). EMA 21/55 bull (1,631/1,617). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,769. Regime BEAR (200d MA €60,648). EMA 21/55 bear (55,800/56,464). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,651. Regime BEAR (200d MA €1,777). EMA 21/55 bull (1,633/1,618). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,158. Regime BEAR (200d MA €60,532). EMA 21/55 bear (55,833/56,453). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,656. Regime BEAR (200d MA €1,772). EMA 21/55 bull (1,635/1,619). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,198. Regime BEAR (200d MA €60,436). EMA 21/55 bear (55,866/56,444). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,658. Regime BEAR (200d MA €1,768). EMA 21/55 bull (1,637/1,621). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,138. Regime BEAR (200d MA €60,334). EMA 21/55 bear (55,891/56,433). Donchian 20d-high €58,333. Two-stage exit tight8 €54,487/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,652. Regime BEAR (200d MA €1,763). EMA 21/55 bull (1,638/1,622). Donchian 20d-high €1,714. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,364. Regime BEAR (200d MA €60,230). EMA 21/55 bear (55,843/56,395). Donchian 20d-high €58,333. Two-stage exit tight8 €55,022/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,621. Regime BEAR (200d MA €1,759). EMA 21/55 bull (1,637/1,622). Donchian 20d-high €1,714. Two-stage exit tight8 €1,615/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,059. Regime BEAR (200d MA €60,127). EMA 21/55 bear (55,771/56,347). Donchian 20d-high €57,924. Two-stage exit tight8 €55,154/wide10 €54,487. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,630. Regime BEAR (200d MA €1,754). EMA 21/55 bull (1,636/1,622). Donchian 20d-high €1,714. Two-stage exit tight8 €1,615/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,020. Regime BEAR (200d MA €60,025). EMA 21/55 bear (55,703/56,299). Donchian 20d-high €57,350. Two-stage exit tight8 €55,059/wide10 €55,022. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,630. Regime BEAR (200d MA €1,750). EMA 21/55 bull (1,635/1,622). Donchian 20d-high €1,714. Two-stage exit tight8 €1,621/wide10 €1,615. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,006. Regime BEAR (200d MA €59,935). EMA 21/55 bear (55,640/56,253). Donchian 20d-high €57,350. Two-stage exit tight8 €55,020/wide10 €55,020. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,634. Regime BEAR (200d MA €1,746). EMA 21/55 bull (1,635/1,623). Donchian 20d-high €1,714. Two-stage exit tight8 €1,621/wide10 €1,615. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,461. Regime BEAR (200d MA €59,836). EMA 21/55 bear (55,533/56,189). Donchian 20d-high €57,350. Two-stage exit tight8 €55,006/wide10 €55,006. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,626. Regime BEAR (200d MA €1,742). EMA 21/55 bull (1,635/1,623). Donchian 20d-high €1,714. Two-stage exit tight8 €1,621/wide10 €1,621. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,525. Regime BEAR (200d MA €59,738). EMA 21/55 bear (55,441/56,130). Donchian 20d-high €57,350. Two-stage exit tight8 €54,461/wide10 €54,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,627. Regime BEAR (200d MA €1,738). EMA 21/55 bull (1,634/1,623). Donchian 20d-high €1,714. Two-stage exit tight8 €1,621/wide10 €1,621. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,300. Regime BEAR (200d MA €59,637). EMA 21/55 bear (55,337/56,064). Donchian 20d-high €56,198. Two-stage exit tight8 €54,461/wide10 €54,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,620. Regime BEAR (200d MA €1,733). EMA 21/55 bull (1,633/1,623). Donchian 20d-high €1,687. Two-stage exit tight8 €1,621/wide10 €1,621. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,663. Regime BEAR (200d MA €59,562). EMA 21/55 bear (55,367/56,050). Donchian 20d-high €56,198. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,651. Regime BEAR (200d MA €1,730). EMA 21/55 bull (1,634/1,624). Donchian 20d-high €1,687. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,881. Regime BEAR (200d MA €59,486). EMA 21/55 bear (55,414/56,044). Donchian 20d-high €56,198. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,655. Regime BEAR (200d MA €1,727). EMA 21/55 bull (1,636/1,625). Donchian 20d-high €1,665. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€59,347. Regime BEAR (200d MA €59,450). EMA 21/55 bear (55,771/56,162). Donchian 20d-high €56,198. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,928. Regime BULL (200d MA €1,726). EMA 21/55 bull (1,663/1,636). Donchian 20d-high €1,664. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€62,486. Regime BULL (200d MA €59,438). EMA 21/55 bear (56,382/56,388). Donchian 20d-high €59,347. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,991. Regime BULL (200d MA €1,726). EMA 21/55 bull (1,693/1,649). Donchian 20d-high €1,928. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,000. Regime BULL (200d MA €59,440). EMA 21/55 bull (57,347/56,767). Donchian 20d-high €62,486. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,151. Regime BULL (200d MA €1,727). EMA 21/55 bull (1,734/1,667). Donchian 20d-high €1,991. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€65,826. Regime BULL (200d MA €59,449). EMA 21/55 bull (58,118/57,090). Donchian 20d-high €67,000. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,068. Regime BULL (200d MA €1,728). EMA 21/55 bull (1,765/1,681). Donchian 20d-high €2,151. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,493. Regime BULL (200d MA €59,472). EMA 21/55 bull (58,879/57,426). Donchian 20d-high €67,000. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,107. Regime BULL (200d MA €1,729). EMA 21/55 bull (1,796/1,696). Donchian 20d-high €2,151. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,700. Regime BULL (200d MA €59,544). EMA 21/55 bull (59,681/57,793). Donchian 20d-high €67,000. Two-stage exit tight8 €54,300/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,127. Regime BULL (200d MA €1,732). EMA 21/55 bull (1,826/1,712). Donchian 20d-high €2,151. Two-stage exit tight8 €1,620/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,229. Regime BULL (200d MA €59,581). EMA 21/55 bull (60,367/58,130). Donchian 20d-high €67,700. Two-stage exit tight8 €55,663/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,092. Regime BULL (200d MA €1,734). EMA 21/55 bull (1,850/1,725). Donchian 20d-high €2,151. Two-stage exit tight8 €1,651/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,788. Regime BULL (200d MA €59,626). EMA 21/55 bull (61,042/58,475). Donchian 20d-high €67,700. Two-stage exit tight8 €55,881/wide10 €54,300. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,151. Regime BULL (200d MA €1,736). EMA 21/55 bull (1,877/1,740). Donchian 20d-high €2,151. Two-stage exit tight8 €1,655/wide10 €1,620. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,904. Regime BULL (200d MA €59,673). EMA 21/55 bull (61,756/58,848). Donchian 20d-high €67,788. Two-stage exit tight8 €59,347/wide10 €55,663. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,155. Regime BULL (200d MA €1,738). EMA 21/55 bull (1,903/1,755). Donchian 20d-high €2,151. Two-stage exit tight8 €1,928/wide10 €1,651. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,180. Regime BULL (200d MA €59,714). EMA 21/55 bull (62,250/59,145). Donchian 20d-high €68,904. Two-stage exit tight8 €62,486/wide10 €55,881. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,108. Regime BULL (200d MA €1,740). EMA 21/55 bull (1,921/1,768). Donchian 20d-high €2,155. Two-stage exit tight8 €1,991/wide10 €1,655. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,597. Regime BULL (200d MA €59,763). EMA 21/55 bull (62,736/59,447). Donchian 20d-high €68,904. Two-stage exit tight8 €65,826/wide10 €59,347. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,123. Regime BULL (200d MA €1,742). EMA 21/55 bull (1,940/1,780). Donchian 20d-high €2,155. Two-stage exit tight8 €2,068/wide10 €1,928. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,047. Regime BULL (200d MA €59,816). EMA 21/55 bull (63,128/59,718). Donchian 20d-high €68,904. Two-stage exit tight8 €65,826/wide10 €62,486. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,087. Regime BULL (200d MA €1,744). EMA 21/55 bull (1,953/1,791). Donchian 20d-high €2,155. Two-stage exit tight8 €2,068/wide10 €1,991. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-31 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,613. Regime BULL (200d MA €59,875). EMA 21/55 bull (63,535/60,000). Donchian 20d-high €68,904. Two-stage exit tight8 €66,493/wide10 €65,826. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-08-31 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,124. Regime BULL (200d MA €1,746). EMA 21/55 bull (1,969/1,803). Donchian 20d-high €2,155. Two-stage exit tight8 €2,087/wide10 €2,068. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,782. Regime BULL (200d MA €59,919). EMA 21/55 bull (63,831/60,243). Donchian 20d-high €68,904. Two-stage exit tight8 €67,047/wide10 €65,826. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,086. Regime BULL (200d MA €1,748). EMA 21/55 bull (1,979/1,813). Donchian 20d-high €2,155. Two-stage exit tight8 €2,087/wide10 €2,068. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-02 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,749. Regime BULL (200d MA €59,958). EMA 21/55 bull (64,096/60,475). Donchian 20d-high €68,904. Two-stage exit tight8 €66,782/wide10 €66,493. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-02 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,065. Regime BULL (200d MA €1,750). EMA 21/55 bull (1,987/1,822). Donchian 20d-high €2,155. Two-stage exit tight8 €2,086/wide10 €2,086. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,878. Regime BULL (200d MA €60,017). EMA 21/55 bull (64,621/60,811). Donchian 20d-high €68,904. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,156. Regime BULL (200d MA €1,752). EMA 21/55 bull (2,002/1,834). Donchian 20d-high €2,155. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,636. Regime BULL (200d MA €60,070). EMA 21/55 bull (64,986/61,090). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,116. Regime BULL (200d MA €1,754). EMA 21/55 bull (2,013/1,844). Donchian 20d-high €2,156. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,753. Regime BULL (200d MA €60,129). EMA 21/55 bull (65,329/61,364). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,138. Regime BULL (200d MA €1,757). EMA 21/55 bull (2,024/1,855). Donchian 20d-high €2,156. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,196. Regime BULL (200d MA €60,193). EMA 21/55 bull (65,680/61,644). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,166. Regime BULL (200d MA €1,759). EMA 21/55 bull (2,037/1,866). Donchian 20d-high €2,156. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,046. Regime BULL (200d MA €60,249). EMA 21/55 bull (65,895/61,872). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,142. Regime BULL (200d MA €1,762). EMA 21/55 bull (2,047/1,876). Donchian 20d-high €2,166. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,484. Regime BULL (200d MA €60,298). EMA 21/55 bull (66,040/62,073). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,136. Regime BULL (200d MA €1,764). EMA 21/55 bull (2,055/1,885). Donchian 20d-high €2,166. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,321. Regime BULL (200d MA €60,346). EMA 21/55 bull (66,156/62,260). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,122. Regime BULL (200d MA €1,766). EMA 21/55 bull (2,061/1,894). Donchian 20d-high €2,166. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€65,930. Regime BULL (200d MA €60,390). EMA 21/55 bull (66,136/62,391). Donchian 20d-high €69,878. Two-stage exit tight8 €66,749/wide10 €66,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,100. Regime BULL (200d MA €1,768). EMA 21/55 bull (2,064/1,901). Donchian 20d-high €2,166. Two-stage exit tight8 €2,065/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,586. Regime BULL (200d MA €60,449). EMA 21/55 bull (66,177/62,541). Donchian 20d-high €69,878. Two-stage exit tight8 €65,930/wide10 €65,930. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,169. Regime BULL (200d MA €1,771). EMA 21/55 bull (2,074/1,910). Donchian 20d-high €2,166. Two-stage exit tight8 €2,100/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,672. Regime BULL (200d MA €60,510). EMA 21/55 bull (66,222/62,689). Donchian 20d-high €69,878. Two-stage exit tight8 €65,930/wide10 €65,930. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,179. Regime BULL (200d MA €1,774). EMA 21/55 bull (2,083/1,920). Donchian 20d-high €2,169. Two-stage exit tight8 €2,100/wide10 €2,065. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,266. Regime BULL (200d MA €60,554). EMA 21/55 bull (66,226/62,816). Donchian 20d-high €69,878. Two-stage exit tight8 €65,930/wide10 €65,930. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,137. Regime BULL (200d MA €1,776). EMA 21/55 bull (2,088/1,928). Donchian 20d-high €2,179. Two-stage exit tight8 €2,100/wide10 €2,100. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,690. Regime BULL (200d MA €60,606). EMA 21/55 bull (66,359/62,990). Donchian 20d-high €69,878. Two-stage exit tight8 €65,930/wide10 €65,930. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,177. Regime BULL (200d MA €1,779). EMA 21/55 bull (2,096/1,937). Donchian 20d-high €2,179. Two-stage exit tight8 €2,100/wide10 €2,100. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€65,529. Regime BULL (200d MA €60,655). EMA 21/55 bull (66,283/63,081). Donchian 20d-high €69,878. Two-stage exit tight8 €65,930/wide10 €65,930. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,078. Regime BULL (200d MA €1,781). EMA 21/55 bull (2,095/1,942). Donchian 20d-high €2,179. Two-stage exit tight8 €2,100/wide10 €2,100. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,406. Regime BULL (200d MA €60,703). EMA 21/55 bull (66,295/63,200). Donchian 20d-high €69,878. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,107. Regime BULL (200d MA €1,783). EMA 21/55 bull (2,096/1,948). Donchian 20d-high €2,179. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,550. Regime BULL (200d MA €60,756). EMA 21/55 bull (66,318/63,319). Donchian 20d-high €69,878. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,131. Regime BULL (200d MA €1,786). EMA 21/55 bull (2,099/1,954). Donchian 20d-high €2,179. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€70,324. Regime BULL (200d MA €60,813). EMA 21/55 bull (66,682/63,570). Donchian 20d-high €69,878. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,271. Regime BULL (200d MA €1,788). EMA 21/55 bull (2,115/1,966). Donchian 20d-high €2,179. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€70,655. Regime BULL (200d MA €60,872). EMA 21/55 bull (67,043/63,823). Donchian 20d-high €70,324. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,289. Regime BULL (200d MA €1,791). EMA 21/55 bull (2,130/1,977). Donchian 20d-high €2,271. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€70,662. Regime BULL (200d MA €60,913). EMA 21/55 bull (67,372/64,067). Donchian 20d-high €70,655. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,303. Regime BULL (200d MA €1,793). EMA 21/55 bull (2,146/1,989). Donchian 20d-high €2,289. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€75,553. Regime BULL (200d MA €60,985). EMA 21/55 bull (68,116/64,477). Donchian 20d-high €70,662. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,421. Regime BULL (200d MA €1,797). EMA 21/55 bull (2,171/2,004). Donchian 20d-high €2,303. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€75,290. Regime BULL (200d MA €61,069). EMA 21/55 bull (68,768/64,863). Donchian 20d-high €75,553. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,405. Regime BULL (200d MA €1,800). EMA 21/55 bull (2,192/2,018). Donchian 20d-high €2,421. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,153. Regime BULL (200d MA €61,149). EMA 21/55 bull (69,258/65,195). Donchian 20d-high €75,553. Two-stage exit tight8 €65,529/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,359. Regime BULL (200d MA €1,803). EMA 21/55 bull (2,208/2,031). Donchian 20d-high €2,421. Two-stage exit tight8 €2,078/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,194. Regime BULL (200d MA €61,234). EMA 21/55 bull (69,706/65,516). Donchian 20d-high €75,553. Two-stage exit tight8 €66,406/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,363. Regime BULL (200d MA €1,807). EMA 21/55 bull (2,222/2,042). Donchian 20d-high €2,421. Two-stage exit tight8 €2,107/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,839. Regime BULL (200d MA €61,308). EMA 21/55 bull (70,082/65,814). Donchian 20d-high €75,553. Two-stage exit tight8 €66,550/wide10 €65,529. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,363. Regime BULL (200d MA €1,810). EMA 21/55 bull (2,235/2,054). Donchian 20d-high €2,421. Two-stage exit tight8 €2,131/wide10 €2,078. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,165. Regime BULL (200d MA €61,378). EMA 21/55 bull (70,453/66,112). Donchian 20d-high €75,553. Two-stage exit tight8 €70,324/wide10 €66,406. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,368. Regime BULL (200d MA €1,813). EMA 21/55 bull (2,247/2,065). Donchian 20d-high €2,421. Two-stage exit tight8 €2,271/wide10 €2,107. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,220. Regime BULL (200d MA €61,445). EMA 21/55 bull (70,796/66,401). Donchian 20d-high €75,553. Two-stage exit tight8 €70,655/wide10 €66,550. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,362. Regime BULL (200d MA €1,816). EMA 21/55 bull (2,257/2,076). Donchian 20d-high €2,421. Two-stage exit tight8 €2,289/wide10 €2,131. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,416. Regime BULL (200d MA €61,506). EMA 21/55 bull (71,034/66,652). Donchian 20d-high €75,553. Two-stage exit tight8 €70,662/wide10 €70,324. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,364. Regime BULL (200d MA €1,819). EMA 21/55 bull (2,267/2,086). Donchian 20d-high €2,421. Two-stage exit tight8 €2,303/wide10 €2,271. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,754. Regime BULL (200d MA €61,564). EMA 21/55 bull (71,281/66,906). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €70,655. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,361. Regime BULL (200d MA €1,822). EMA 21/55 bull (2,275/2,096). Donchian 20d-high €2,421. Two-stage exit tight8 €2,359/wide10 €2,289. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,781. Regime BULL (200d MA €61,621). EMA 21/55 bull (71,508/67,151). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €70,662. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-09-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,370. Regime BULL (200d MA €1,824). EMA 21/55 bull (2,284/2,106). Donchian 20d-high €2,421. Two-stage exit tight8 €2,359/wide10 €2,303. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€75,429. Regime BULL (200d MA €61,679). EMA 21/55 bull (71,865/67,447). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,405. Regime BULL (200d MA €1,827). EMA 21/55 bull (2,295/2,116). Donchian 20d-high €2,421. Two-stage exit tight8 €2,359/wide10 €2,359. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-02 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€75,140. Regime BULL (200d MA €61,729). EMA 21/55 bull (72,163/67,722). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-02 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,373. Regime BULL (200d MA €1,828). EMA 21/55 bull (2,302/2,126). Donchian 20d-high €2,421. Two-stage exit tight8 €2,361/wide10 €2,359. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€75,348. Regime BULL (200d MA €61,786). EMA 21/55 bull (72,452/67,994). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,389. Regime BULL (200d MA €1,830). EMA 21/55 bull (2,310/2,135). Donchian 20d-high €2,421. Two-stage exit tight8 €2,361/wide10 €2,359. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€76,888. Regime BULL (200d MA €61,859). EMA 21/55 bull (72,855/68,312). Donchian 20d-high €75,553. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,423. Regime BULL (200d MA €1,833). EMA 21/55 bull (2,320/2,145). Donchian 20d-high €2,421. Two-stage exit tight8 €2,361/wide10 €2,361. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€76,462. Regime BULL (200d MA €61,940). EMA 21/55 bull (73,183/68,603). Donchian 20d-high €76,888. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,416. Regime BULL (200d MA €1,836). EMA 21/55 bull (2,329/2,155). Donchian 20d-high €2,423. Two-stage exit tight8 €2,361/wide10 €2,361. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€76,026. Regime BULL (200d MA €62,015). EMA 21/55 bull (73,442/68,868). Donchian 20d-high €76,888. Two-stage exit tight8 €73,416/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,397. Regime BULL (200d MA €1,838). EMA 21/55 bull (2,335/2,164). Donchian 20d-high €2,423. Two-stage exit tight8 €2,361/wide10 €2,361. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,367. Regime BULL (200d MA €62,089). EMA 21/55 bull (73,526/69,064). Donchian 20d-high €76,888. Two-stage exit tight8 €73,754/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,298. Regime BULL (200d MA €1,841). EMA 21/55 bull (2,332/2,168). Donchian 20d-high €2,423. Two-stage exit tight8 €2,361/wide10 €2,361. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,873. Regime BULL (200d MA €62,160). EMA 21/55 bull (73,466/69,200). Donchian 20d-high €76,888. Two-stage exit tight8 €73,781/wide10 €73,416. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,205. Regime BULL (200d MA €1,843). EMA 21/55 bull (2,320/2,170). Donchian 20d-high €2,423. Two-stage exit tight8 €2,298/wide10 €2,298. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,745. Regime BULL (200d MA €62,223). EMA 21/55 bull (73,492/69,363). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,220. Regime BULL (200d MA €1,845). EMA 21/55 bull (2,311/2,171). Donchian 20d-high €2,423. Two-stage exit tight8 €2,205/wide10 €2,205. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,059. Regime BULL (200d MA €62,290). EMA 21/55 bull (73,543/69,530). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,237. Regime BULL (200d MA €1,847). EMA 21/55 bull (2,304/2,174). Donchian 20d-high €2,423. Two-stage exit tight8 €2,205/wide10 €2,205. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,700. Regime BULL (200d MA €62,355). EMA 21/55 bull (73,648/69,715). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,262. Regime BULL (200d MA €1,849). EMA 21/55 bull (2,301/2,177). Donchian 20d-high €2,423. Two-stage exit tight8 €2,205/wide10 €2,205. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,284. Regime BULL (200d MA €62,423). EMA 21/55 bull (73,615/69,842). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,190. Regime BULL (200d MA €1,851). EMA 21/55 bull (2,291/2,177). Donchian 20d-high €2,423. Two-stage exit tight8 €2,205/wide10 €2,205. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,193. Regime BULL (200d MA €62,505). EMA 21/55 bull (73,668/69,998). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,229. Regime BULL (200d MA €1,853). EMA 21/55 bull (2,285/2,179). Donchian 20d-high €2,423. Two-stage exit tight8 €2,190/wide10 €2,190. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,888. Regime BULL (200d MA €62,581). EMA 21/55 bull (73,597/70,101). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,161. Regime BULL (200d MA €1,855). EMA 21/55 bull (2,274/2,179). Donchian 20d-high €2,423. Two-stage exit tight8 €2,190/wide10 €2,190. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,262. Regime BULL (200d MA €62,660). EMA 21/55 bull (73,567/70,214). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,176. Regime BULL (200d MA €1,857). EMA 21/55 bull (2,265/2,179). Donchian 20d-high €2,423. Two-stage exit tight8 €2,161/wide10 €2,161. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,537. Regime BULL (200d MA €62,732). EMA 21/55 bull (73,473/70,297). Donchian 20d-high €76,888. Two-stage exit tight8 €72,873/wide10 €72,873. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,154. Regime BULL (200d MA €1,859). EMA 21/55 bull (2,255/2,178). Donchian 20d-high €2,423. Two-stage exit tight8 €2,161/wide10 €2,161. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,461. Regime BULL (200d MA €62,799). EMA 21/55 bull (73,381/70,374). Donchian 20d-high €76,888. Two-stage exit tight8 €72,537/wide10 €72,537. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,137. Regime BULL (200d MA €1,861). EMA 21/55 bull (2,244/2,176). Donchian 20d-high €2,423. Two-stage exit tight8 €2,154/wide10 €2,154. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,069. Regime BULL (200d MA €62,871). EMA 21/55 bull (73,353/70,470). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,146. Regime BULL (200d MA €1,862). EMA 21/55 bull (2,235/2,175). Donchian 20d-high €2,423. Two-stage exit tight8 €2,137/wide10 €2,137. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,994. Regime BULL (200d MA €62,946). EMA 21/55 bull (73,320/70,561). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,144. Regime BULL (200d MA €1,864). EMA 21/55 bull (2,227/2,174). Donchian 20d-high €2,423. Two-stage exit tight8 €2,137/wide10 €2,137. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€73,884. Regime BULL (200d MA €63,025). EMA 21/55 bull (73,371/70,679). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,180. Regime BULL (200d MA €1,866). EMA 21/55 bull (2,223/2,174). Donchian 20d-high €2,423. Two-stage exit tight8 €2,137/wide10 €2,137. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€74,785. Regime BULL (200d MA €63,106). EMA 21/55 bull (73,500/70,826). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,200. Regime BULL (200d MA €1,868). EMA 21/55 bull (2,220/2,175). Donchian 20d-high €2,423. Two-stage exit tight8 €2,137/wide10 €2,137. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,479. Regime BULL (200d MA €63,169). EMA 21/55 bull (73,407/70,885). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,127. Regime BULL (200d MA €1,870). EMA 21/55 bull (2,212/2,173). Donchian 20d-high €2,423. Two-stage exit tight8 €2,137/wide10 €2,137. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,430. Regime BULL (200d MA €63,233). EMA 21/55 bull (73,318/70,940). Donchian 20d-high €76,888. Two-stage exit tight8 €72,461/wide10 €72,461. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,130. Regime BULL (200d MA €1,871). EMA 21/55 bull (2,204/2,172). Donchian 20d-high €2,423. Two-stage exit tight8 €2,127/wide10 €2,127. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,166. Regime BULL (200d MA €63,286). EMA 21/55 bull (73,214/70,984). Donchian 20d-high €76,888. Two-stage exit tight8 €72,430/wide10 €72,430. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,105. Regime BULL (200d MA €1,872). EMA 21/55 bull (2,195/2,169). Donchian 20d-high €2,423. Two-stage exit tight8 €2,127/wide10 €2,127. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€71,355. Regime BULL (200d MA €63,338). EMA 21/55 bull (73,045/70,997). Donchian 20d-high €76,462. Two-stage exit tight8 €72,166/wide10 €72,166. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,074. Regime BULL (200d MA €1,873). EMA 21/55 bull (2,184/2,166). Donchian 20d-high €2,416. Two-stage exit tight8 €2,105/wide10 €2,105. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€71,599. Regime BULL (200d MA €63,389). EMA 21/55 bull (72,913/71,019). Donchian 20d-high €76,026. Two-stage exit tight8 €71,355/wide10 €71,355. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,076. Regime BULL (200d MA €1,874). EMA 21/55 bull (2,175/2,163). Donchian 20d-high €2,397. Two-stage exit tight8 €2,074/wide10 €2,074. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,601. Regime BULL (200d MA €63,440). EMA 21/55 bull (72,885/71,075). Donchian 20d-high €74,785. Two-stage exit tight8 €71,355/wide10 €71,355. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,109. Regime BULL (200d MA €1,875). EMA 21/55 bull (2,169/2,161). Donchian 20d-high €2,298. Two-stage exit tight8 €2,074/wide10 €2,074. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€72,872. Regime BULL (200d MA €63,493). EMA 21/55 bull (72,884/71,139). Donchian 20d-high €74,785. Two-stage exit tight8 €71,355/wide10 €71,355. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,114. Regime BULL (200d MA €1,876). EMA 21/55 bull (2,164/2,159). Donchian 20d-high €2,262. Two-stage exit tight8 €2,074/wide10 €2,074. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,588. Regime BULL (200d MA €63,538). EMA 21/55 bull (72,584/71,084). Donchian 20d-high €74,785. Two-stage exit tight8 €71,355/wide10 €71,355. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,011. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,150/2,154). Donchian 20d-high €2,262. Two-stage exit tight8 €2,074/wide10 €2,074. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,225. Regime BULL (200d MA €63,568). EMA 21/55 bull (72,279/71,018). Donchian 20d-high €74,785. Two-stage exit tight8 €69,588/wide10 €69,588. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,010. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,137/2,149). Donchian 20d-high €2,262. Two-stage exit tight8 €2,011/wide10 €2,011. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-31 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,435. Regime BULL (200d MA €63,600). EMA 21/55 bull (72,020/70,961). Donchian 20d-high €74,785. Two-stage exit tight8 €69,225/wide10 €69,225. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-10-31 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,020. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,126/2,144). Donchian 20d-high €2,262. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€70,186. Regime BULL (200d MA €63,634). EMA 21/55 bull (71,853/70,933). Donchian 20d-high €74,785. Two-stage exit tight8 €69,225/wide10 €69,225. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,038. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,118/2,140). Donchian 20d-high €2,229. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-02 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,532. Regime BULL (200d MA €63,658). EMA 21/55 bull (71,552/70,848). Donchian 20d-high €74,785. Two-stage exit tight8 €69,225/wide10 €69,225. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-02 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,010. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,109/2,136). Donchian 20d-high €2,229. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€69,013. Regime BULL (200d MA €63,675). EMA 21/55 bull (71,321/70,782). Donchian 20d-high €74,785. Two-stage exit tight8 €68,532/wide10 €68,532. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,027. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,101/2,132). Donchian 20d-high €2,200. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€71,584. Regime BULL (200d MA €63,711). EMA 21/55 bull (71,345/70,811). Donchian 20d-high €74,785. Two-stage exit tight8 €68,532/wide10 €68,532. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,157. Regime BULL (200d MA €1,878). EMA 21/55 bear (2,106/2,133). Donchian 20d-high €2,200. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,712. Regime BULL (200d MA €63,735). EMA 21/55 bull (71,015/70,700). Donchian 20d-high €74,785. Two-stage exit tight8 €68,532/wide10 €68,532. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,992. Regime BULL (200d MA €1,878). EMA 21/55 bear (2,096/2,128). Donchian 20d-high €2,200. Two-stage exit tight8 €2,010/wide10 €2,010. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,989. Regime BULL (200d MA €63,753). EMA 21/55 bull (70,739/70,603). Donchian 20d-high €74,785. Two-stage exit tight8 €67,712/wide10 €67,712. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,007. Regime BULL (200d MA €1,878). EMA 21/55 bear (2,088/2,123). Donchian 20d-high €2,200. Two-stage exit tight8 €1,992/wide10 €1,992. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€68,031. Regime BULL (200d MA €63,768). EMA 21/55 bear (70,493/70,511). Donchian 20d-high €74,785. Two-stage exit tight8 €67,712/wide10 €67,712. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€2,009. Regime BULL (200d MA €1,878). EMA 21/55 bear (2,081/2,119). Donchian 20d-high €2,200. Two-stage exit tight8 €1,992/wide10 €1,992. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,064. Regime BULL (200d MA €63,769). EMA 21/55 bear (70,182/70,388). Donchian 20d-high €74,785. Two-stage exit tight8 €67,712/wide10 €67,712. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,906. Regime BULL (200d MA €1,878). EMA 21/55 bear (2,065/2,112). Donchian 20d-high €2,200. Two-stage exit tight8 €1,992/wide10 €1,992. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€67,082. Regime BULL (200d MA €63,770). EMA 21/55 bear (69,900/70,270). Donchian 20d-high €74,785. Two-stage exit tight8 €67,064/wide10 €67,064. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,901. Regime BULL (200d MA €1,877). EMA 21/55 bear (2,050/2,104). Donchian 20d-high €2,200. Two-stage exit tight8 €1,906/wide10 €1,906. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,005. Regime BULL (200d MA €63,769). EMA 21/55 bear (69,546/70,118). Donchian 20d-high €74,785. Two-stage exit tight8 €67,064/wide10 €67,064. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,835. Regime BEAR (200d MA €1,877). EMA 21/55 bear (2,030/2,095). Donchian 20d-high €2,200. Two-stage exit tight8 €1,901/wide10 €1,901. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€66,654. Regime BULL (200d MA €63,771). EMA 21/55 bear (69,283/69,994). Donchian 20d-high €72,872. Two-stage exit tight8 €66,005/wide10 €66,005. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,851. Regime BEAR (200d MA €1,876). EMA 21/55 bear (2,014/2,086). Donchian 20d-high €2,157. Two-stage exit tight8 €1,835/wide10 €1,835. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€64,611. Regime BULL (200d MA €63,758). EMA 21/55 bear (68,858/69,802). Donchian 20d-high €72,872. Two-stage exit tight8 €66,005/wide10 €66,005. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,826. Regime BEAR (200d MA €1,875). EMA 21/55 bear (1,997/2,077). Donchian 20d-high €2,157. Two-stage exit tight8 €1,835/wide10 €1,835. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€61,955. Regime BEAR (200d MA €63,738). EMA 21/55 bear (68,231/69,522). Donchian 20d-high €72,872. Two-stage exit tight8 €64,611/wide10 €64,611. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,750. Regime BEAR (200d MA €1,874). EMA 21/55 bear (1,974/2,065). Donchian 20d-high €2,157. Two-stage exit tight8 €1,826/wide10 €1,826. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€58,293. Regime BEAR (200d MA €63,704). EMA 21/55 bear (67,327/69,121). Donchian 20d-high €72,872. Two-stage exit tight8 €61,955/wide10 €61,955. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,608. Regime BEAR (200d MA €1,872). EMA 21/55 bear (1,941/2,049). Donchian 20d-high €2,157. Two-stage exit tight8 €1,750/wide10 €1,750. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€59,268. Regime BEAR (200d MA €63,676). EMA 21/55 bear (66,594/68,769). Donchian 20d-high €72,872. Two-stage exit tight8 €58,293/wide10 €58,293. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,666. Regime BEAR (200d MA €1,871). EMA 21/55 bear (1,916/2,035). Donchian 20d-high €2,157. Two-stage exit tight8 €1,608/wide10 €1,608. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€58,976. Regime BEAR (200d MA €63,645). EMA 21/55 bear (65,902/68,419). Donchian 20d-high €72,872. Two-stage exit tight8 €58,293/wide10 €58,293. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,655. Regime BEAR (200d MA €1,870). EMA 21/55 bear (1,892/2,021). Donchian 20d-high €2,157. Two-stage exit tight8 €1,608/wide10 €1,608. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€59,026. Regime BEAR (200d MA €63,607). EMA 21/55 bear (65,277/68,084). Donchian 20d-high €72,872. Two-stage exit tight8 €58,293/wide10 €58,293. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,659. Regime BEAR (200d MA €1,868). EMA 21/55 bear (1,871/2,008). Donchian 20d-high €2,157. Two-stage exit tight8 €1,608/wide10 €1,608. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€57,422. Regime BEAR (200d MA €63,558). EMA 21/55 bear (64,563/67,703). Donchian 20d-high €71,584. Two-stage exit tight8 €58,293/wide10 €58,293. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,618. Regime BEAR (200d MA €1,866). EMA 21/55 bear (1,848/1,994). Donchian 20d-high €2,157. Two-stage exit tight8 €1,608/wide10 €1,608. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,468. Regime BEAR (200d MA €63,506). EMA 21/55 bear (63,827/67,302). Donchian 20d-high €71,584. Two-stage exit tight8 €57,422/wide10 €57,422. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,601. Regime BEAR (200d MA €1,864). EMA 21/55 bear (1,826/1,980). Donchian 20d-high €2,157. Two-stage exit tight8 €1,608/wide10 €1,608. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€53,688. Regime BEAR (200d MA €63,433). EMA 21/55 bear (62,905/66,815). Donchian 20d-high €71,584. Two-stage exit tight8 €56,468/wide10 €56,468. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,479. Regime BEAR (200d MA €1,862). EMA 21/55 bear (1,794/1,963). Donchian 20d-high €2,157. Two-stage exit tight8 €1,601/wide10 €1,601. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,887. Regime BEAR (200d MA €63,362). EMA 21/55 bear (62,176/66,389). Donchian 20d-high €71,584. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,536. Regime BEAR (200d MA €1,859). EMA 21/55 bear (1,771/1,947). Donchian 20d-high €2,157. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,803. Regime BEAR (200d MA €63,294). EMA 21/55 bear (61,597/66,011). Donchian 20d-high €71,584. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,569. Regime BEAR (200d MA €1,857). EMA 21/55 bear (1,752/1,934). Donchian 20d-high €2,157. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€56,125. Regime BEAR (200d MA €63,234). EMA 21/55 bear (61,099/65,658). Donchian 20d-high €71,584. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,567. Regime BEAR (200d MA €1,855). EMA 21/55 bear (1,736/1,921). Donchian 20d-high €2,157. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: LONG candidate — confirmed upside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,510. Regime BEAR (200d MA €63,166). EMA 21/55 bear (60,500/65,260). Donchian 20d-high €71,584. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,531. Regime BEAR (200d MA €1,853). EMA 21/55 bear (1,717/1,907). Donchian 20d-high €2,157. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,042. Regime BEAR (200d MA €63,099). EMA 21/55 bear (60,004/64,895). Donchian 20d-high €68,031. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,541. Regime BEAR (200d MA €1,851). EMA 21/55 bear (1,701/1,894). Donchian 20d-high €2,009. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€55,164. Regime BEAR (200d MA €63,026). EMA 21/55 bear (59,564/64,548). Donchian 20d-high €68,031. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,539. Regime BEAR (200d MA €1,849). EMA 21/55 bear (1,686/1,881). Donchian 20d-high €2,009. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,721. Regime BEAR (200d MA €62,952). EMA 21/55 bear (59,124/64,197). Donchian 20d-high €68,031. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,518. Regime BEAR (200d MA €1,846). EMA 21/55 bear (1,671/1,868). Donchian 20d-high €2,009. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,271. Regime BEAR (200d MA €62,881). EMA 21/55 bear (58,683/63,842). Donchian 20d-high €67,082. Two-stage exit tight8 €53,688/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,505. Regime BEAR (200d MA €1,844). EMA 21/55 bear (1,656/1,855). Donchian 20d-high €1,906. Two-stage exit tight8 €1,479/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,839. Regime BEAR (200d MA €62,816). EMA 21/55 bear (58,333/63,521). Donchian 20d-high €67,082. Two-stage exit tight8 €54,271/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,514. Regime BEAR (200d MA €1,842). EMA 21/55 bear (1,643/1,843). Donchian 20d-high €1,901. Two-stage exit tight8 €1,505/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,702. Regime BEAR (200d MA €62,742). EMA 21/55 bear (58,003/63,206). Donchian 20d-high €66,654. Two-stage exit tight8 €54,271/wide10 €53,688. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-11-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,528. Regime BEAR (200d MA €1,840). EMA 21/55 bear (1,633/1,832). Donchian 20d-high €1,851. Two-stage exit tight8 €1,505/wide10 €1,479. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€54,910. Regime BEAR (200d MA €62,677). EMA 21/55 bear (57,722/62,909). Donchian 20d-high €66,654. Two-stage exit tight8 €54,271/wide10 €54,271. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,531. Regime BEAR (200d MA €1,838). EMA 21/55 bear (1,623/1,821). Donchian 20d-high €1,851. Two-stage exit tight8 €1,505/wide10 €1,505. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-03 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€48,821. Regime BEAR (200d MA €62,523). EMA 21/55 bear (56,629/62,109). Donchian 20d-high €61,955. Two-stage exit tight8 €54,271/wide10 €54,271. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-03 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,490. Regime BEAR (200d MA €1,834). EMA 21/55 bear (1,602/1,799). Donchian 20d-high €1,750. Two-stage exit tight8 €1,505/wide10 €1,505. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-04 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€42,064. Regime BEAR (200d MA €62,403). EMA 21/55 bear (55,305/61,393). Donchian 20d-high €59,268. Two-stage exit tight8 €48,821/wide10 €48,821. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-04 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,306. Regime BEAR (200d MA €1,832). EMA 21/55 bear (1,576/1,781). Donchian 20d-high €1,666. Two-stage exit tight8 €1,490/wide10 €1,490. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-05 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€39,888. Regime BEAR (200d MA €62,271). EMA 21/55 bear (53,903/60,625). Donchian 20d-high €59,268. Two-stage exit tight8 €42,064/wide10 €42,064. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-05 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,231. Regime BEAR (200d MA €1,829). EMA 21/55 bear (1,544/1,761). Donchian 20d-high €1,666. Two-stage exit tight8 €1,306/wide10 €1,306. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-06 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€42,905. Regime BEAR (200d MA €62,153). EMA 21/55 bear (52,904/59,992). Donchian 20d-high €59,026. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-06 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,324. Regime BEAR (200d MA €1,826). EMA 21/55 bear (1,524/1,746). Donchian 20d-high €1,659. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-07 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€43,610. Regime BEAR (200d MA €62,037). EMA 21/55 bear (52,059/59,407). Donchian 20d-high €59,026. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-07 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,328. Regime BEAR (200d MA €1,824). EMA 21/55 bear (1,506/1,731). Donchian 20d-high €1,659. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-08 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€43,549. Regime BEAR (200d MA €61,929). EMA 21/55 bear (51,285/58,841). Donchian 20d-high €57,422. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-08 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,316. Regime BEAR (200d MA €1,821). EMA 21/55 bear (1,489/1,716). Donchian 20d-high €1,618. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-09 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€46,308. Regime BEAR (200d MA €61,830). EMA 21/55 bear (50,833/58,393). Donchian 20d-high €56,468. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-09 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,386. Regime BEAR (200d MA €1,819). EMA 21/55 bear (1,480/1,704). Donchian 20d-high €1,601. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-10 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€43,582. Regime BEAR (200d MA €61,718). EMA 21/55 bear (50,173/57,864). Donchian 20d-high €56,125. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-10 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,346. Regime BEAR (200d MA €1,817). EMA 21/55 bear (1,468/1,692). Donchian 20d-high €1,569. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-11 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€43,550. Regime BEAR (200d MA €61,603). EMA 21/55 bear (49,571/57,353). Donchian 20d-high €56,125. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-11 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,344. Regime BEAR (200d MA €1,815). EMA 21/55 bear (1,456/1,679). Donchian 20d-high €1,569. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-12 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,186. Regime BEAR (200d MA €61,498). EMA 21/55 bear (49,082/56,883). Donchian 20d-high €56,125. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-12 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,353. Regime BEAR (200d MA €1,812). EMA 21/55 bear (1,447/1,667). Donchian 20d-high €1,569. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-13 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,135. Regime BEAR (200d MA €61,399). EMA 21/55 bear (48,632/56,428). Donchian 20d-high €56,125. Two-stage exit tight8 €39,888/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-13 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,363. Regime BEAR (200d MA €1,811). EMA 21/55 bear (1,439/1,657). Donchian 20d-high €1,567. Two-stage exit tight8 €1,231/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-14 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€42,557. Regime BEAR (200d MA €61,296). EMA 21/55 bear (48,080/55,932). Donchian 20d-high €55,164. Two-stage exit tight8 €42,905/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-14 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,288. Regime BEAR (200d MA €1,808). EMA 21/55 bear (1,426/1,643). Donchian 20d-high €1,541. Two-stage exit tight8 €1,316/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-15 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€41,114. Regime BEAR (200d MA €61,187). EMA 21/55 bear (47,446/55,403). Donchian 20d-high €55,164. Two-stage exit tight8 €42,557/wide10 €39,888. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-15 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,283. Regime BEAR (200d MA €1,806). EMA 21/55 bear (1,413/1,631). Donchian 20d-high €1,541. Two-stage exit tight8 €1,288/wide10 €1,231. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-16 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€41,225. Regime BEAR (200d MA €61,077). EMA 21/55 bear (46,881/54,897). Donchian 20d-high €55,164. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-16 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,273. Regime BEAR (200d MA €1,804). EMA 21/55 bear (1,400/1,618). Donchian 20d-high €1,539. Two-stage exit tight8 €1,283/wide10 €1,283. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-17 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€41,749. Regime BEAR (200d MA €60,970). EMA 21/55 bear (46,414/54,427). Donchian 20d-high €54,910. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-17 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,338. Regime BEAR (200d MA €1,802). EMA 21/55 bear (1,394/1,608). Donchian 20d-high €1,531. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-18 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€42,846. Regime BEAR (200d MA €60,878). EMA 21/55 bear (46,090/54,014). Donchian 20d-high €54,910. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-18 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,420. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,397/1,601). Donchian 20d-high €1,531. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-19 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,113. Regime BEAR (200d MA €60,811). EMA 21/55 bear (45,910/53,660). Donchian 20d-high €54,910. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-19 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,466. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,403/1,596). Donchian 20d-high €1,531. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-20 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€43,457. Regime BEAR (200d MA €60,753). EMA 21/55 bear (45,687/53,296). Donchian 20d-high €54,910. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-20 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,442. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,406/1,591). Donchian 20d-high €1,531. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-21 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€42,026. Regime BEAR (200d MA €60,688). EMA 21/55 bear (45,354/52,893). Donchian 20d-high €54,910. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-21 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,388. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,405/1,584). Donchian 20d-high €1,531. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-22 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,833. Regime BEAR (200d MA €60,647). EMA 21/55 bear (45,307/52,605). Donchian 20d-high €54,287. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-22 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,443. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,408/1,579). Donchian 20d-high €1,517. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-23 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,046. Regime BEAR (200d MA €60,602). EMA 21/55 bear (45,192/52,300). Donchian 20d-high €48,821. Two-stage exit tight8 €41,114/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-23 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,428. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,410/1,573). Donchian 20d-high €1,490. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-24 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€45,971. Regime BEAR (200d MA €60,557). EMA 21/55 bear (45,263/52,073). Donchian 20d-high €46,308. Two-stage exit tight8 €41,225/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-24 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,459. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,415/1,569). Donchian 20d-high €1,466. Two-stage exit tight8 €1,273/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-25 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€46,614. Regime BEAR (200d MA €60,517). EMA 21/55 bear (45,386/51,878). Donchian 20d-high €46,308. Two-stage exit tight8 €41,749/wide10 €41,114. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-25 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,485. Regime BEAR (200d MA €1,799). EMA 21/55 bear (1,421/1,566). Donchian 20d-high €1,466. Two-stage exit tight8 €1,338/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-26 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€46,083. Regime BEAR (200d MA €60,480). EMA 21/55 bear (45,449/51,672). Donchian 20d-high €46,614. Two-stage exit tight8 €42,026/wide10 €41,225. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-26 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,475. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,426/1,563). Donchian 20d-high €1,485. Two-stage exit tight8 €1,388/wide10 €1,273. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-27 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€46,050. Regime BEAR (200d MA €60,444). EMA 21/55 bear (45,504/51,471). Donchian 20d-high €46,614. Two-stage exit tight8 €42,026/wide10 €41,749. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-27 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,475. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,430/1,560). Donchian 20d-high €1,485. Two-stage exit tight8 €1,388/wide10 €1,338. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-28 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€45,895. Regime BEAR (200d MA €60,399). EMA 21/55 bear (45,539/51,272). Donchian 20d-high €46,614. Two-stage exit tight8 €42,026/wide10 €42,026. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-28 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,474. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,434/1,557). Donchian 20d-high €1,485. Two-stage exit tight8 €1,388/wide10 €1,388. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-29 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€45,201. Regime BEAR (200d MA €60,350). EMA 21/55 bear (45,509/51,055). Donchian 20d-high €46,614. Two-stage exit tight8 €42,026/wide10 €42,026. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-29 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,446. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,435/1,553). Donchian 20d-high €1,485. Two-stage exit tight8 €1,388/wide10 €1,388. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-30 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€47,145. Regime BEAR (200d MA €60,307). EMA 21/55 bear (45,657/50,915). Donchian 20d-high €46,614. Two-stage exit tight8 €44,046/wide10 €42,026. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-30 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,505. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,442/1,551). Donchian 20d-high €1,485. Two-stage exit tight8 €1,428/wide10 €1,388. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-31 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€46,866. Regime BEAR (200d MA €60,258). EMA 21/55 bear (45,767/50,771). Donchian 20d-high €47,145. Two-stage exit tight8 €44,046/wide10 €42,026. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2026-12-31 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,517. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,449/1,550). Donchian 20d-high €1,505. Two-stage exit tight8 €1,428/wide10 €1,388. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2027-01-01 — BTCEUR
- Market snapshot: automated daily watch (confirmed close). price ~€44,956. Regime BEAR (200d MA €60,197). EMA 21/55 bear (45,693/50,563). Donchian 20d-high €47,145. Two-stage exit tight8 €45,201/wide10 €44,046. Triggers: down €51,000, up €57,500.
- Recommendation/reasoning: SHORT candidate — confirmed downside break (review, never auto-trade). Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

### 2027-01-01 — ETHEUR
- Market snapshot: automated daily watch (confirmed close). price ~€1,471. Regime BEAR (200d MA €1,800). EMA 21/55 bear (1,451/1,547). Donchian 20d-high €1,517. Two-stage exit tight8 €1,446/wide10 €1,428. Triggers: down €1,400, up €1,550.
- Recommendation/reasoning: FLAT — no confirmed break. Mechanical daily watch (GitHub Actions); the human/Claude layer makes the actual call on a confirmed break.
- Action taken: no action (mechanical watch — never trades).
- Prediction: re-checked daily; a confirmed break = daily close beyond a trigger by >=0.5%.
- Review (filled in later): _pending_.

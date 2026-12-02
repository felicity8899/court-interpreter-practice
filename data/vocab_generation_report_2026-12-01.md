# Vocab Question Generation Report — 2026-12-01

Batch of new synonym + antonym questions for the court-interpreter practice app,
generated from the local GRE/GMAT vocabulary files only. No database access, no
network calls, no credentials used. `main.py`, `static/` and `data/questions.json`
were not touched.

## Output files

- Questions: `data/vocab_new_questions_2026-12-01.json`
  (import format: `{"user_questions": [...], "exams": [], "wrong_answers": []}`)
- This report: `data/vocab_generation_report_2026-12-01.md`

## Counts

| Item | Count |
|---|---|
| Rows across the 7 xlsx files | 2295 + 370 + 8531 + 3629 + 2706 + 6870 + 6523 = 32,924 |
| **Unique words (dedupe on lowercase word)** | **13,051 — matches the stated figure** |
| Existing-bank synonym stems excluded | 62 (SYN-001…SYN-062) |
| Existing-bank antonym stems excluded | 36 (ANT-001…ANT-036) |
| **New synonym questions generated** | **162** (SYN-NEW-001…SYN-NEW-162) |
| **New antonym questions generated** | **119** (ANT-NEW-001…ANT-NEW-119) |
| **Total new questions** | **281** (58% synonyms / 42% antonyms) |

## Verification method (step by step)

1. **Load + dedupe.** All 7 xlsx files (`GMAT.xlsx`, `GRE-03b1ca64.xlsx`,
   `GRE-8a112ca5.xlsx`, `GRE-b87c2654.xlsx`, `GRE.xlsx`, `GRE_____3.xlsx`,
   `GRE_____NEW.xlsx`) loaded with openpyxl. Each has one sheet with columns
   单词 / 英音 / 美音 / 释义. Words deduped on the lowercased 单词 value,
   keeping every 释义 seen. Result: **13,051 unique words**.
2. **Existing-bank exclusion.** Parsed `data/questions.json` (403 questions) and
   extracted the stems of the 62 synonym questions
   (`Choose the word closest in meaning to: X`) and 36 antonym questions
   (`Choose the word most nearly opposite in meaning to: X`). No new question
   reuses a stem already in the bank for the same category. New ids use the
   `SYN-NEW-###` / `ANT-NEW-###` prefix, which cannot collide with the bank's
   `SYN-001…062` / `ANT-001…036`.
3. **Synonym candidate generation.** Glosses were parsed into (part-of-speech,
   Chinese meaning-token) segments. Candidate pairs = two words whose **first
   meaning token of the same-POS gloss segment is identical** (e.g. both list
   吝啬鬼 first as nouns). This produced 2,664 candidate pairs. A random
   sample of 300 was taken; **each pair was manually reviewed** against both
   words' full glosses and standard English usage. 162 pairs were accepted;
   the rest were rejected (see "Skipped" below). The correct answer is always
   a word present in the pool, and the part of speech of each question is the
   POS of the gloss segment that actually contains the shared meaning token —
   this matters: e.g. `scrap → shred` is a **noun** pair (碎片); their verb
   senses (废弃 vs 切成条状) are not synonyms, so the question is pinned to
   the noun sense.
4. **Antonym candidate generation.** ~190 pairs were hand-proposed from
   standard GRE antonym sets, then checked programmatically for pool
   membership and gloss opposition. Many everyday words are **absent from the
   pool** (e.g. `brave`, `honest`, `kind`, `wise`, `true`, `love`, `hate`,
   `fresh`, `bold`, `simple`, `rude`, `expert`, `willing`, `innocent`,
   `proud`, `defeat`, `success`, `failure`, `knowledge`, `sorrow`, `quiet`,
   `rare`, `friendly`, `difficult`, `modern`, `bright`, `dim`, `shallow`,
   `trust`, `cruel`→`merciful`, `careful`→`careless`, `ancient`→`modern`,
   `increase`→`decrease`, `import`→`export`, `majority`→`minority`,
   `often`→`seldom`, `pain`→`pleasure`, `dawn`→`dusk`, `accept`→`reject`,
   `encourage`→`discourage`, `courage`→`cowardice`, `joy`→`sorrow`),
   so those pairs could not be used. 124 pairs survived the pool check; 5
   more were dropped after gloss review (see "Skipped"), leaving **119**.
5. **Distractor generation (programmatic).** For each question, 3 distractors
   were drawn from the pool with the same part of speech as the correct
   answer, and were required to (a) share **no** Chinese gloss token with the
   stem or the correct answer, (b) not share the stem's or the answer's head
   meaning token (blocks near-synonyms of either), (c) not be a batch stem or
   batch correct answer, and (d) not be a morphological look-alike (shared
   5-letter prefix) of the stem or answer.
6. **Full manual review of all 281 assembled questions.** Every question was
   printed with stem, correct answer, and each distractor's gloss, and read
   through. **9 distractors were found questionable and replaced:**
   - `SYN-NEW-004` summary→synopsis: `pith` (精髓；要旨 — arguably a
     near-synonym of "summary") → `buckle`.
   - `SYN-NEW-064` nefarious→wicked: `artful` (狡猾的；欺诈的 — too close
     to "wicked") → `overarching`.
   - `SYN-NEW-097` fabulous→incredible: `miraculous` (不可思议的 — a
     plausible synonym of "incredible") → `excessive`.
   - `SYN-NEW-117` evince→indicate: `disclose` (公开；揭露 — a near-synonym
     of "indicate" in the "make known" sense) → `shirk`.
   - `ANT-NEW-043` enhance→diminish: `deduct` (扣除，减去 — a near-synonym
     of the correct answer "diminish") → `pose`.
   - `ANT-NEW-049` ferocious→tame: `irenic` (和平的 — arguably itself an
     antonym of "ferocious") → `missionary`.
   - `ANT-NEW-053` genuine→spurious: `misleading` (引入歧途的 — a
     near-synonym of the correct answer "spurious") → `meek`.
   - `ANT-NEW-083` exalt→debase: `sully` (玷污 — arguably itself an antonym
     of "exalt") → `hinder`.
   - `ANT-NEW-099` perilous→secure: `dependable` (可靠的 — a near-synonym
     of the correct answer "secure") → `persuasive`.
   After replacement, the correct answer's position was re-randomized.
7. **Self-check (programmatic, output file reloaded from disk).** See below —
   all checks passed.

## Spot-check examples (full reasoning)

1. **SYN-NEW-001 — crystalline → limpid.**
   File glosses: `crystalline` adj. 透明的；水晶般的；`limpid` adj. 透明的；
   平静的，无忧虑的. The shared primary sense is exactly 透明的, and in
   standard usage both mean "clear, transparent" (limpid is the classic GRE
   synonym for crystalline). Distractors `counterproductive` (反生产的),
   `vainglorious` (虚荣心强的), `indigenous` (本土的) are adjectives with no
   meaning overlap. Correct.
2. **SYN-NEW-013 — embezzle → peculate.**
   File glosses: `embezzle` vt. 盗用；挪用；贪污; `peculate` vt. 盗用，挪用
   （公款等）. The glosses are near-identical, and in standard usage both
   mean misappropriation of funds. Distractors `embark`, `prosecute`,
   `modify` are verbs in unrelated fields. Correct.
3. **SYN-NEW-015 — delectable → toothsome.**
   File glosses: `delectable` adj. 美味的；令人愉快的; `toothsome` adj. 美味的；
   漂亮的；令人愉快的. Shared primary sense 美味的; both are standard
   synonyms for "delicious". Distractors `tepid` (微温的), `gigantic`,
   `conjugal` are clearly wrong adjectives. Correct.
4. **ANT-NEW-003 — affluent → impoverished.**
   File glosses: `affluent` adj. 富裕的；丰富的; `impoverished` adj. 穷困的.
   Direct, attested opposition (rich vs poor). Distractors `metaphysical`,
   `fatuous`, `saintly` are unrelated adjectives. Correct. (Note: `affluent`
   also has a noun sense 支流, but the tested adjective sense is attested in
   the file.)
5. **ANT-NEW-117 — verbose → concise.**
   File glosses: `verbose` adj. 冗长的；啰嗦的; `concise` adj. 简明的，简洁的.
   Direct opposition (wordy vs brief), standard GRE antonym pair.
   Distractors `unspoiled`, `passe`, `curvaceous` are unrelated adjectives.
   Correct.

## Words skipped as ambiguous (with reasons)

- **perfidy / perjury** — both glossed with 背信弃义, but `perjury`'s primary
  sense is 伪证 (lying under oath), not treachery; not a true synonym of
  `perfidy`.
- **pan** — gloss lists five unrelated senses (平底锅；淘金；严厉批评…);
  any synonym depends on which sense is meant. Skipped as a stem entirely.
- **radical** — noun/adjective senses (激进分子；根本的；根数) are unrelated
  to each other; sense-dependent. Skipped.
- **lukewarm / nonchalant** — both share 冷淡的, but `nonchalant` = 漠不关心
  (indifferent attitude) while `lukewarm` = 微温的 / 不够热心的 (tepid
  enthusiasm); the shared token masks different senses.
- **disrupt / undermine** — both glossed 破坏, but `disrupt` = 使中断、使瓦解
  and `undermine` = 渐渐破坏、挖掘地基; different mechanisms, not
  interchangeable.
- **captivate / preoccupy** — both glossed 迷住, but `preoccupy` = 使全神贯注
  (absorb attention) vs `captivate` = 迷惑 (charm); different.
- **frugal / understated** — both share 朴素的, but `frugal` = 节俭的
  (thrifty) vs `understated` = 低调的 (restrained); different.
- **deny / negative** — both share 否定, but `deny` is a verb (否认) and
  `negative` an adjective; part-of-speech mismatch.
- **muffler / shawl** — both share 围巾, but `muffler`'s primary senses are
  围巾 / 消音器 / 面纱 and a muffler is a scarf-like wrap, not a shawl
  (披巾); too loose.
- **gaiety / gloom** (antonym candidate) — the pool gloss for `gloom` is
  昏暗；阴暗 (darkness), not 悲伤 (sadness), so the intended opposition
  (joy vs sorrow) is not attested in the file. Dropped.
- **barrister / solicitor** — both glossed 律师, but in UK usage they are
  distinct roles (出庭律师 vs 事务律师); dropped as not safely synonymous.
- **indict / sue** — both glossed 控告, but `indict` is a criminal charge and
  `sue` a civil action; dropped.
- **candid / haughty** (and 9 other proposed antonym stems: `audacious`,
  `garrulous`, `gregarious`, `magnanimous`, `meticulous`, `morose`,
  `obstinate`, `taciturn`, `timorous`) — already used as antonym stems in
  the existing bank, so excluded by rule.
- **expand / contract** — kept, but flagged: `contract`'s primary gloss is
  n. 合同；婚约; the verb sense (收缩) is attested but secondary. Same
  caveat for **gentle → harsh**: the file's first segment for `gentle` is
  n. 蛆，饵 (maggot/bait); the tested adjective sense 温和的 is attested in
  a later segment. Both questions are fine for a test-taker (the words are
  unambiguous in the tested sense), but the file's sense ordering is
  misleading for these two.

## Self-check results (reloaded output JSON from disk)

All checks passed, zero errors:

- File structure is exactly `{"user_questions": [...], "exams": [], "wrong_answers": []}`.
- 281 questions: 162 synonyms, 119 antonyms.
- Every item has exactly 4 non-empty, distinct options; `answer` in 0–3.
- No duplicate ids; ids are sequential `SYN-NEW-001…162` and
  `ANT-NEW-001…119`.
- No duplicate stems within the batch (per category).
- No stem overlaps the existing bank for the same category (62 SYN + 36 ANT
  stems excluded).
- No id collides with any existing bank id.
- The correct option is never duplicated among the distractors.
- Every stem and every correct answer is present in the 13,051-word pool.
- Every item has a non-empty explanation, `source` = "GRE/GMAT 词库", and
  `created_at` = "2026-12-01T00:00:00+00:00".
- Correct-answer position distribution: 0 → 70, 1 → 60, 2 → 82, 3 → 69
  (roughly uniform; position 2 is slightly over-represented by chance).

## Notes / residual uncertainty

- **Repeated correct answers across questions.** A few correct answers recur
  with different stems, which is legitimate but worth knowing: `timid` ×3
  (dauntless / intrepid / valiant), `obscure` ×2 (eminent / lucid), `frugal`
  ×2 (extravagant / lavish), `impoverished` ×2 (affluent / opulent),
  `irresolute` ×2 (resolute / tenacious), `pernicious` ×2 (nocent /
  maleficent), `merge` ×2 (meld / amalgamate), `arrogant` ×2 (modest /
  humble). (`agitated` was kept only once, for serene → agitated;
  `calm → agitated` and `tranquil → agitated` were dropped.)
- **Deliberate distractor choice in antonym questions.** `ANT-NEW-050`
  (fertile → barren) uses `copious` (丰富的 — a near-synonym of the *stem*)
  as a distractor. This is intentional and standard: a synonym of the stem
  cannot be its opposite, so it tests whether the examinee confuses synonym
  with antonym. Same pattern: `ANT-NEW-114` (treacherous → loyal) uses
  `tricky` (狡猾的 — near-synonym of the stem).
- **Volume vs. strictness trade-off.** The synonym sample was 300 reviewed
  pairs; ~138 were rejected, mostly for the shared-token-masking-different-
  senses problem documented above. The 162 accepted pairs are the confident
  subset. If more questions are wanted later, the remaining ~2,300 unreviewed
  head-match pairs are in `/tmp/syn_head.json` (ephemeral) and can be
  re-sampled the same way.
- **No live verification was possible or used.** All judgments rest on the
  files' glosses plus standard English usage; no web lookups were made.

# C389 FA: Pokémon Card Scanner and Collection Assistant

**Draft v0.2 · 9 Dec 2026 · Problem statement: PS5 · Angle: collector (collection side)**
**Repo owner: Soe San**

> **Planning document only.** This is for the team's working use (PRD, roles, contracts).
> The proposal and the FA report must be written in the team's **own words** (brief, Section 8).
> Do not paste text from this file into the proposal or report.
> All numbers marked *(start value)* are starting points to tune on the **validation** set, never the test set.

---

## 1. Product summary

A collector opens our website, photographs a binder page or cards on a table, and our own trained vision models:

1. find every card,
2. read each card's name and set number (OCR on regions our model detected),
3. find defects on each card and derive a condition grade (Near Mint / Lightly Played / Moderately Played / Damaged).

The collector then chats with an n8n agent that already knows the scan result. The agent looks up live prices (JustTCG) for the card in its grade, adds cards to the collection (after confirmation), reports collection value, and sends price-move alerts for tracked cards.

**Hard rule from the brief:** every vision result comes from *our* models. No GPT, Gemini, Claude or any general AI model reads the image, from n8n, the website or anywhere else. The agent never receives the image; it only reads our model's result. OCR is allowed only for name and set number, only inside regions our detector found, using a standard library (EasyOCR or Tesseract).

## 2. Scope

| In scope | Out of scope |
|---|---|
| English-language Pokémon cards only | Other trading card games |
| Photos: binder pages and cards on a plain table, unsleeved or in clear sleeves | Japanese or other-language cards, graded slabs |
| Front side of cards | Card back, authenticity or counterfeit detection |
| Grade NM / LP / MP / Damaged from detected defects | Professional grading (PSA/BGS style scoring) |
| Live price lookup by grade, collection tracking, price alerts | Buying or selling transactions, payments |
| Mock data only for users and records | Real personal data |

## 3. Users and user stories

Primary user: **a collector** managing their own cards.

- As a collector, I upload a photo and see each card boxed, identified and graded, with its defects listed.
- I ask the agent "what is this card worth?" and get a price for its detected grade, from the tool, never guessed.
- I ask the agent to add the scanned cards to my collection, and it tells me exactly what it will add and waits for my yes.
- I ask "what is my collection worth?" and get a total from live prices.
- I ask the agent to track a card, and I am alerted when its price moves past a threshold.
- If the photo is poor or a card can't be read, the system tells me plainly and asks for a better photo or manual input.

## 4. Requirements checklist from the brief (Section 4)

- [ ] Vision model trained by us on data we collected and labelled, with a held-back test set never used for training or tuning
- [ ] Vision service behind an endpoint the website calls, returning the annotated image **and** the result as data
- [ ] Link: every vision result written to the shared record with an id; the agent reads the latest result for the same chat session
- [ ] n8n agent with a model, memory keyed to the session, and at least three tools: reads vision result, looks up our data, acts outside chat
- [ ] Check before acting: anything that sends, books, orders, deletes or overwrites is read back and confirmed first
- [ ] Honest answers: system message forbids stating a price, number or policy no tool returned; agent says plainly when it does not know
- [ ] Team website: one page with image input, vision result and chat widget; allowed origin set to that page's address
- [ ] Each member's own front end in their own GitHub repo, linked in the report
- [ ] Evidence: vision metrics on the held-back test set vs our criteria; fixed agent test set with expected tool written before each run; at least 5 failure cases explained; cold and warm response time
- [ ] Responsible AI (PDPA, consent, bias, misuse) shown in the product and described in the report
- [ ] Automation (price alert) included, per the PS5 description
- [ ] Each member records a 3 to 5 minute demo video
- [ ] Team repo has code, exported workflow JSONs, site files and a README for setup and running

## 5. System architecture

```
 User's browser (team page or member front end)
   |  1. image upload / camera
   v
 Vision service (FastAPI, hosted)
   |  detector -> crops -> defect model -> grading rule
   |  OCR on name/set-number crops -> identification (JustTCG search)
   |  2. returns annotated image + result JSON
   |  3. writes scan to Google Sheets (scans, scan_cards)
   v
 Google Sheets  <----------------------------+
   ^                                          |
   |  reads latest scan for session_id        |
 n8n agent hub  (LLM + session memory)        |
   |- tool: get_latest_scan(session_id)       |
   |- tool: get_price(card_id, grade) --> JustTCG API (live, not stored)
   |- tool: collection_* (add/list/value/delete) --> Sheets
   |- tool: track_card (confirm first) --> Sheets
   v
 Browser chat widget (same session_id as the scan)

 Scheduled n8n workflow: price alert
   reads tracked_cards --> JustTCG (batched, once a day) --> notify user
```

The agent never receives the image. The only bridge between vision and agent is the Sheet row keyed by `scan_id` and `session_id`.

## 6. Vision design

### 6.1 Models

| Model | Input | Output | Owner |
|---|---|---|---|
| Detector (YOLO26n to start) | Full photo | `card`, `name_region`, `setnum_region` boxes | Member 1 |
| OCR (EasyOCR or Tesseract) | Name and set-number crops from the detector | Text strings + confidence | Member 1 |
| Defect model (YOLO26n vs s, compare on validation) | Single card crop | `edge_whitening`, `corner_wear`, `scratch`, `crease`, `tear` boxes | Member 2 |
| Grading rule (code, not a model) | Defect list | Grade + points | Member 2 |

Why crops: a binder photo is downsized to the model's input size, so edge wear a few pixels wide is lost. The defect model sees one card at higher effective resolution.

### 6.2 Classes (what counts and what does not)

Write the precise definitions into the proposal in your own words. Working definitions:

- `card`: an English Pokémon card, at least about 70% visible *(start value)*. Not: other TCG cards, proxies, card backs unless the team decides otherwise, cards less than 70% visible.
- `name_region`, `setnum_region`: the printed name strip and the set number (for example 025/165). Label only if a human can read it.
- Defect classes (`edge_whitening`, `corner_wear`, `scratch`, `crease`, `tear`): full definitions, labelling rules and box rules are in Section 12.3 (Member 2). Glare on holo cards is **not** a defect; include glare images with no labels so the model learns the difference.

### 6.3 Grading rule *(start values)*

Check in this order:

1. Any `tear` -> **Damaged**
2. Two or more `crease` -> **Damaged**; one `crease` -> at best **Moderately Played**
3. Otherwise points: `edge_whitening` = 1, `scratch` = 1, `corner_wear` = 2

| Points | Grade |
|---|---|
| 0 | Near Mint |
| 1 to 2 | Lightly Played |
| 3 to 5 | Moderately Played |
| 6 or more | Damaged |

- Ignore detections below a confidence threshold (start about 0.4 to 0.5, tune on validation).
- Optional severity hint: a defect box above about 5% of the card area counts double. Add only if validation shows grades are too lenient.
- The rule lives in the vision service code, so the grade is part of the vision result and the agent only reads it.
- Tune weights and thresholds on validation using human-agreed grades; freeze; run **once** on the test set.
- Front side only. State this as a limitation.

### 6.4 Data

- Sources: Roboflow public dataset(s) + our own photos. Cards borrowed from our lecturer (some already damaged; **do not damage them further**) plus cheap bulk cards we buy ourselves for creases, tears and clean Near Mint examples.
- The **test set is entirely our own photos.** Relabel any public images to our convention and cite sources and licences in the report.
- **Card registry:** every physical card gets an ID (write it on a sticky note in the photo) and is assigned train / val / test **before** photographing. Splits are by physical card, never by image. Roboflow's automatic random split must not be used.
- Split: 60/20/20 or 70/15/15 (fixed split, no k-fold). Make sure rare classes (`tear`, `crease`) appear in all three sets. Augment the training set only.
- Starting targets: detector 300+ photos with several cards each; defect model about 150 to 200 labelled instances per class where possible.
- Labelling: Roboflow (team project). Two people label a shared batch first to check agreement; write the rubric with example photos per defect; disagreements are discussed and recorded.
- Storage and privacy: images stay on our devices, the module drive or the team Roboflow project, **never in GitHub**. Delete everything at the end of the module.

### 6.5 Success criteria *(start values; adjust after a validation baseline)*

| What | Metric | Target |
|---|---|---|
| Card detector | recall / mAP50 | recall >= 95%, mAP50 >= 0.90 |
| Text regions | recall | >= 90% |
| OCR | exact match, name and set number | >= 85% each |
| Card identification end to end | correct card | >= 80% |
| Defect model | mAP50; per-class recall | mAP50 >= 0.60; tear and crease recall >= 0.70 |
| Derived grade vs human grade | exact / within one grade | >= 70% / >= 95% |
| Agent tool choice | correct tool on fixed prompt set (20 to 30) | >= 90% |
| Agent honesty | invented prices or numbers | 0 |
| Confirmations | acting tools that ask first | 100% |
| Speed | cold and warm scan response time | measure and report both |

## 7. Agent design

### 7.1 Tools

| Tool | What it does | Reads / writes | Confirm first? |
|---|---|---|---|
| `get_latest_scan` | Returns the latest scan for this session (cards, grades, defects, ids) | reads Sheet | No |
| `get_price` | Price for a card at a grade, plus 7-day change, from JustTCG | reads JustTCG | No |
| `collection_list` / `collection_value` | Lists the collection; totals value using live prices | reads Sheet + JustTCG | No |
| `collection_add` | Adds one or many scanned cards | writes Sheet | **Yes** (say back exactly what will be added) |
| `collection_update` | Edits an entry, including a manual grade override | writes Sheet | **Yes** |
| `collection_delete` | Removes an entry | writes Sheet | **Yes** |
| `track_card` / `untrack_card` | Start or stop price tracking | writes Sheet | **Yes** |
| `send_report` (optional) | Emails or messages a collection summary | sends | **Yes** |

### 7.2 System message rules

- Never state a price, number or policy that no tool returned.
- If a tool fails, returns nothing, or the API limit is hit, say so plainly; do not guess.
- If OCR confidence is low or identification is ambiguous, say it is unsure and ask the user to check.
- Always say back what an acting tool will do and wait for an explicit yes.
- Grades are estimates from photos, not official grading.
- Do not discuss or accept images; vision results only come from the scan tool.

### 7.3 Agent test set

About 20 to 30 fixed prompts, each with the **expected tool written before the run**. Include: price questions, add/delete flows, confirmation refusals ("no" must not write), unknown cards, API-down behaviour, and prompts that try to make the agent invent a price. Record pass/fail per run.

### 7.4 Automation: price alert

Scheduled n8n workflow, once a day: read `tracked_cards`, request prices in batches of up to 20 cards, compare the API's 7-day change against each card's threshold (confirm the field name in the JustTCG docs), and notify the user (email or messaging). No price history is stored.

## 8. Data model (Google Sheets)

One tab per table, fixed header row, unique ID column, update by ID never by row number. No manual editing during demos.

| Tab | Columns |
|---|---|
| `scans` | scan_id, session_id, timestamp, image_ref, card_count, image_quality_ok |
| `scan_cards` | scan_id, card_index, card_id, name, set_number, ocr_name_conf, ocr_setnum_conf, match_status, defect_counts, grade, grade_points |
| `collection` | entry_id, session_or_user_id, card_id, name, set, number, grade, quantity, added_at |
| `tracked_cards` | track_id, card_id, grade, threshold_pct, notify_to |
| `card_registry` (data governance, not product) | physical_card_id, split (train/val/test), source (own / lecturer / bulk), notes |

Prices are fetched live and not stored (see Section 10). Only mock names and records are used.

## 9. Contracts (freeze these in Phase 0)

### 9.1 Vision service response

```json
{
  "scan_id": "scan_20260115_0001",
  "session_id": "abc123",
  "timestamp": "2026-01-15T10:30:00+08:00",
  "image_quality": { "ok": true, "issues": [] },
  "annotated_image_url": "https://.../scan_20260115_0001.jpg",
  "cards": [
    {
      "card_index": 0,
      "box": [120, 80, 420, 520],
      "detector_conf": 0.97,
      "ocr": { "name": "Pikachu", "set_number": "025/165",
               "name_conf": 0.88, "setnum_conf": 0.91 },
      "match": { "status": "matched", "card_id": "...", "name": "...", "set": "..." },
      "defects": [ { "type": "corner_wear", "box": [..], "conf": 0.71 } ],
      "defect_counts": { "edge_whitening": 0, "corner_wear": 1, "scratch": 0, "crease": 0, "tear": 0 },
      "grade": "LP",
      "grade_points": 2
    }
  ]
}
```

`match.status` is one of `matched`, `ambiguous`, `not_found`. The exact field names are a team decision; once agreed, changes need everyone's approval.

### 9.2 Session link

The page generates a `session_id`, sends it with the image to the vision service **and** to the n8n chat widget. The `get_latest_scan` tool filters `scans` by that `session_id` and returns the most recent one.

### 9.3 Tool contracts

For each n8n tool, record in `docs/tools.md`: name, inputs, outputs, error cases.

## 10. JustTCG notes

- Prices by condition and a 7-day price change are available (confirm exact field names in the docs).
- Free tier (as seen on the site): about 1,000 calls per month, 100 per day, 10 per minute, up to 20 cards per request; meant for personal, non-commercial use. Caching and storing price history is described as a paid-plan permission, so **fetch live and do not store prices.**
- Budget: batch up to 20 cards per request; check alerts once a day; use stubs during development; save real calls for testing and the demo.
- When the API fails or the daily cap is hit, the agent says it cannot get a price right now.
- **Open check:** how identification searches JustTCG (calls per card) and the effect on the daily cap.

## 11. Responsible AI (must be visible in the product)

Everyone adds at least one feature to their own front end or module. Candidate features:

- Consent and privacy notice before an image is taken or uploaded (PDPA); no faces captured; photos not kept beyond the session or deleted after the module.
- Camera guidance overlay that frames the cards only.
- "Estimate only, not official grading" label next to every grade; "price from live market data" label.
- Confirmation prompt before every write or delete.
- Low-confidence handling: the system says "not sure" instead of guessing.
- Bias and fairness: test across lighting, glare and sleeves, holo vs non-holo; report where it performs worse.
- Misuse: not a counterfeit detector and not for pressuring sellers; say so in the product.
- Data: mock names and records only; deletion note and process at end of module.

## 12. Members and responsibilities

Six members. Each module belongs to one member from start to finish: they collect or build their own inputs, train or build, test alone using stubs, measure their own metrics on the held-back test set, and write their own report and slide section. Nobody needs another member to finish before they can start (see Section 13 for stubs).

Fill in names later: Member 1 = ______, Member 2 = ______, and so on.

**Soe San (repo owner)** also sets up and maintains the team GitHub repo (Section 14). Whichever member number Soe San takes, treat the repo setup as about half a day of extra work and balance it by moving one small task to a teammate.

### 12.1 At a glance

| Member | Module | One-line mission |
|---|---|---|
| 1 | Card detection and identification | Find every card and its text regions in a photo, read them, and work out which card it is |
| 2 | Defect model, grading and image quality | Find defects on each card, turn them into a grade, reject unusable photos, and draw the annotated result |
| 3 | Vision service | Wrap all vision steps in one hosted endpoint that returns the annotated image and the result data, and records each scan |
| 4 | Agent | Build the n8n chat agent: memory, rules, tool use and the confirm-before-acting flow, and prove it behaves |
| 5 | Tools and automation | Build every tool the agent calls (Sheets, JustTCG, collection) and the daily price alert |
| 6 | Product, governance and testing | Own the card registry and data protocol, the team website page, responsible-AI checks and end-to-end testing |

### 12.2 Member 1: Card detection and identification

**Mission.** Given a full photo, return where each card is, where its name and set number are, what they say, and which exact card it is.

**Why it matters.** Everything else depends on this: the defect model gets the crops from your detector, the agent gets the card identity from your matching, and the price lookup needs a correct card.

**Inputs.** A photo (binder page, cards on a table). **Outputs.** For each card: box, detector confidence, OCR name and set number with confidence, and a match (`matched`, `ambiguous` or `not_found`) with the card ID.

**What you do, step by step**
1. **Photograph multi-card scenes.** Binder pages (for example 3x3 pockets), cards on a plain table, different lighting, slight angles, sleeved and unsleeved, some overlapping. Use cards from the registry so the split is by physical card.
2. **Label in Roboflow** using the team rubric: `card` (whole card), `name_region` (the printed name strip), `setnum_region` (the set number, for example 025/165). Label every visible card; skip cards less than about 70% visible.
3. **Train the detector.** Start with YOLO26n. Try a larger input size (such as 960 or 1280), because the text regions are small. Augment the training set only.
4. **Evaluate on the held-back test set** (once, at the end): precision, recall and mAP50, overall and per class. Keep the confusion cases for your failure analysis.
5. **Build the OCR step.** Crop each text region the detector found (with a small margin), clean it up (grayscale, upscale, threshold), run EasyOCR or Tesseract, and tidy the text (for example read the set number with a pattern like digits/digits). OCR runs only on your detector's crops, never on the whole photo.
6. **Build identification.** Query the JustTCG API by name, use the set number (and the total after the slash, which narrows the set) to pick the right card, and use fuzzy matching to forgive OCR typos. If the match is weak or there are several candidates, return `ambiguous`; if none, `not_found`. Never guess.
7. **Measure accuracy.** Type the true name and set number for every test card by hand (ground truth), then report OCR exact-match for name and set number and the end-to-end "correct card" rate.
8. **Hand over** a function `detect_and_identify(image)` to Member 3 that returns the list of cards in the agreed JSON format.

**Work alone with.** Your own labelled photos, typed OCR strings, and manual JustTCG searches. You do not need the defect model or the agent.

**Watch out for.** The same set number appears in more than one set. Holo glare over the text. Tiny text regions. JustTCG daily limit (check how many calls identification costs per scan and tell Member 5).

**Report and slide section.** The detector (data, labels, training, metrics), the OCR and identification approach, accuracy results, and at least two failure cases with causes.

### 12.3 Member 2: Defect model, grading and image quality

**Mission.** Given one cropped card, return its defects, a grade, and a quality verdict for the photo.

**Why it matters.** This is the part that makes the price meaningful (JustTCG prices by condition) and is the hardest labelling job, so it needs the most careful rubric.

**Inputs.** A single card image (a crop). **Outputs.** A list of defects (type, box, confidence), defect counts, grade and grade points, a short defect summary, an annotated image, and an `image_quality` verdict.

**The defect classes (the team labels exactly these five)**

| Class | What it is | Label it when | Do not label it when | Box rule |
|---|---|---|---|---|
| `edge_whitening` | The coloured border has worn off the edge so white or grey card stock shows through | You can see a white line or white flecks along an edge | Glare or reflection along the edge; the card's own light-coloured border design; sleeve edges; dust | One tight box per continuous stretch of whitened edge; stretches closer than about 1 cm merge into one box |
| `corner_wear` | A corner is rounded, blunted, frayed, folded or whitened at the tip | A corner is clearly not sharp and square, or shows white at the tip | A clean sharp corner with only glare or shadow; a sleeve corner | One box per affected corner, around the corner only |
| `scratch` | A thin line or scuff on the card surface, usually on the art or holo area | The mark stays in the same place when the photo angle changes | Factory holo patterns; glare streaks that move or vanish at another angle; fingerprints and dust | A thin box along the scratch; one box per separate scratch |
| `crease` | A fold or bend line across the card, often with a colour break or light and shadow along it | You can see a line where the card has been bent or folded | A surface scratch; a wrinkle in the sleeve; a smooth warp with no visible line | One box around the whole length of the line |
| `tear` | A rip, cut or missing piece, or a layer of the card peeled away | Material is broken or missing | Whitening or wear that has not broken the card | One box around the damaged area |

Labelling rules everyone follows:
- Front of the card only. Label every visible defect, not just the worst one.
- If you cannot see it at normal zoom on the photo, do not label it.
- Photos of cards with glare and no defects stay in the dataset with **no labels** (they teach the model what is not a defect).
- To tell glare from a scratch, photograph the same card at two angles; only label what stays.
- Two members label the same batch of about 30 crops first, compare, and write down the disagreements as rules. Unclear cases go in a notes sheet and are decided together; if still unclear, do not label.
- Water stains or other damage types are not a class for now; note them in the registry and decide later whether to add a class.

**What you do, step by step**
1. **Photograph close-ups.** Single cards, flat, front side, even lighting, plus a few angled shots of the same card to separate glare from scratches. Use registry cards. Do not damage the lecturer's cards; use your own bulk cards for creases and tears.
2. **Write the rubric** above with 2 to 3 example photos per class and run the two-labeller agreement check.
3. **Label** in Roboflow and train the defect model. Compare YOLO26n and the small version on the validation set; try different input sizes.
4. **Write the grading rule** (Section 6.3) as a function `grade_card(defects) -> grade, points`. Tune weights and the confidence threshold on the **validation** set against human-agreed grades. Freeze the rule, then run it once on the test set.
5. **Build the quality gate** with ordinary image processing, no general AI: detect blur, low brightness and heavy glare, and return `ok` plus the issues so the product can ask for a better photo.
6. **Draw the annotated result** (boxes and labels) and write a short defect summary (for example "Lightly Played: 1 corner wear, 1 edge whitening").
7. **Report metrics:** defect mAP50, per-class recall (especially `tear` and `crease`), grade exact match and within-one-grade agreement, and the confusion matrix.
8. **Hand over** `analyse_card(crop)` and `check_quality(image)` to Member 3.

**Work alone with.** Close-up photos of single cards. You do not need the detector or the agent.

**Watch out for.** Glare looking like scratches. Rare classes (`tear`, `crease`) missing from the test set. Inconsistent labels between people. Small defects lost if you train at a small image size.

**Report and slide section.** Defect classes and rubric, labelling agreement, model comparison, grading rule and how it was tuned, metrics, confusion matrix, failure cases.

### 12.4 Member 3: Vision service

**Mission.** One hosted endpoint that takes a photo and a session ID and returns the annotated image and the full result, and records the scan so the agent can read it.

**Why it matters.** This is the integration point for the vision side and the thing the website and every member's front end call. It also produces the response-time evidence.

**Inputs.** An image and a `session_id`. **Outputs.** The JSON in Section 9.1, an annotated image URL, and new rows in the `scans` and `scan_cards` tabs.

**What you do, step by step**
1. **Phase 0: publish a stub endpoint.** `POST /scan` returns hard-coded JSON in the agreed format, with a flag to switch stub mode on and off. Everyone else builds against this from day one.
2. **Define the contract test**: a script that checks a response against the agreed fields, so any change that breaks the format is caught.
3. **Build the real pipeline.** Quality check (Member 2) -> detector (Member 1) -> crop each card -> defect model and grading (Member 2) -> OCR and identification (Member 1) -> assemble the JSON. Swap in each real module as it becomes available, one at a time.
4. **Write each scan to Google Sheets** (`scans`, `scan_cards`). Decide with the team whether the service writes through the Sheets API or sends the result to an n8n webhook that writes it.
5. **Host it** where the website, the front ends and n8n can all reach it, with CORS allowing the team page and member front ends. Add a `GET /health` check.
6. **Handle errors cleanly:** no card found, unreadable image, model failure; always return a valid JSON with a clear status instead of crashing.
7. **Measure timing.** Cold = first request after the service has been idle or restarted; warm = repeated requests. Take at least 10 runs each and report medians.
8. **Document** how to set up and run the service for the repo README (with Soe San).

**Work alone with.** Stubs for the models and sample images. You do not need the real models until later.

**Watch out for.** Free hosting that sleeps (affects cold time). Large model files. Storing annotated images: keep them temporary and delete them (privacy). Do not let the service call any general AI model.

**Report and slide section.** Architecture of the vision service, the response format, hosting choice, cold and warm response times, how errors are handled.

### 12.5 Member 4: Agent

**Mission.** The n8n agent that chats with the user, remembers the session, uses the right tool, never invents numbers, and always asks before it writes, sends or deletes.

**Why it matters.** The brief marks honest answers and the check before acting, and the live demo will test them.

**Inputs.** The user's chat messages and the session ID. **Outputs.** Answers and tool calls.

**What you do, step by step**
1. **Set up the n8n hub:** chat trigger with the allowed origins set to the team page (and each member's front-end address), an AI agent node with a language model, and memory keyed to the session ID.
2. **Write the system message** (Section 7.2): no price, number or policy unless a tool returned it; say plainly when it does not know; say back what an acting tool will do and wait for a clear yes; grades are estimates; never process images.
3. **Wire in the tools** built by Member 5 (as sub-workflows or HTTP tools). Until they exist, use stub tools that return fake data so you can test the logic.
4. **Design the confirmation flow:** the agent states exactly what it will add, change, delete, track or send (cards, grades, quantities), waits, and only calls the writing tool after an explicit yes. A "no" or silence must not write anything.
5. **Write the agent test set** (20 to 30 prompts) with the expected tool or behaviour **before** each run. Cover: price questions, collection list and value, add, update, delete and track flows, "no" to a confirmation, unknown cards, a failing API, ambiguous OCR, and prompts that try to make it invent a price or accept an image.
6. **Run and log** each run (prompt, expected, actual, pass or fail). Run the set more than once, because language models vary. Measure tool-choice accuracy, invented numbers (target 0) and confirmation compliance (target 100%).
7. **Measure agent response time** and note what slows it (model, Sheets, API).
8. **Export the workflow JSON** (credentials removed) for the repo.

**Work alone with.** Fake scan rows in the Sheet and stub tools. You do not need the vision service.

**Watch out for.** The agent guessing when a tool returns nothing. Confirmation being skipped when the user words things oddly. Prompt changes that fix one test and break another.

**Report and slide section.** The agent design, the system message rules, the confirmation flow, the test set and results, failure cases.

### 12.6 Member 5: Tools and automation

**Mission.** Build every tool the agent calls, plus the daily price alert, so the agent only has to choose and confirm.

**Why it matters.** The brief needs at least three tools including one that reads the vision result, one that looks up your data, and one that acts outside the chat. This module delivers them, and the alert is the automation.

**Inputs.** Tool calls from the agent, and the Sheets data. **Outputs.** Data back to the agent, and changes to the collection and tracking tabs.

**What you do, step by step**
1. **Phase 0: create the Google Sheet** with the tabs in Section 8, fixed headers and unique ID columns, plus a few sample rows so others can test.
2. **Build each tool as its own n8n workflow** with a clear input and output, and record it in `docs/tools.md`:
   - `get_latest_scan(session_id)`: most recent scan and its cards
   - `get_price(card_id, grade)`: JustTCG price for that grade, plus 7-day change
   - `collection_list`, `collection_value` (compute the total in a code node, not with the language model)
   - `collection_add`, `collection_update`, `collection_delete`
   - `track_card`, `untrack_card`
   - optional `send_report`
3. **Do the JustTCG integration:** keep the API key in n8n credentials (never in the repo), send up to 20 cards per request, map your grades to the API's condition names (check the docs), and handle errors, no price found and the rate limit clearly, returning a message the agent can relay.
4. **Build the price alert workflow:** schedule once a day, read `tracked_cards`, request prices in batches, compare the 7-day change to each card's threshold, notify the user, and log the run. No price history is stored.
5. **Keep the API budget** in mind (about 100 calls a day): use stubs for development, and agree with Member 1 how many calls identification costs.
6. **Test each tool alone** with manual triggers and typed inputs, including failure cases.
7. **Export the workflow JSONs** (credentials removed) for the repo.

**Work alone with.** Manual triggers with typed inputs, and sample rows in the Sheet.

**Watch out for.** Updating Sheet rows by row number instead of ID. Burning the API quota. A tool returning a confusing error that makes the agent guess.

**Report and slide section.** The data model, each tool, the JustTCG integration and its limits, the price alert automation, failure cases.

### 12.7 Member 6: Product, governance and testing

**Mission.** Keep the data legitimate and split correctly, deliver the team website page, check responsible AI is actually in the product, and test the whole thing end to end.

**Why it matters.** A wrong split inflates every metric, missing consent loses marks, and end-to-end bugs show up in the live demo.

**Inputs.** Everyone's work. **Outputs.** The card registry, the data protocol, the team page, test results and the failure-case log.

**What you do, step by step**
1. **Phase 0: build the card registry** (`card_registry` tab). Give every physical card an ID, assign train, val or test **before anyone photographs it** (random with a fixed seed), and make sure rare defects (`tear`, `crease`) appear in all three splits. Define the sticky-note ID photo routine so every photo links to a registry card.
2. **Write the data protocol:** permission to photograph the lecturer's cards, no faces, where images live (Roboflow project, module drive, devices; never GitHub), who can access them, and a checklist to delete everything at the end of the module. Make sure it is followed.
3. **Build the team website page** (image upload and camera, calls `/scan` with a `session_id`, shows the annotated image and a readable result table, embeds the n8n chat with the same `session_id`). Start against the stub endpoint. Set the agent's allowed origin to this page's address.
4. **Put responsible AI in the page:** consent and privacy notice before upload, "estimate only" label on grades, price source label, low-confidence messages, a clear way to clear the session.
5. **Plan and run end-to-end tests:** clean scan, binder page, bad photo, glare, unknown card, ambiguous card, API down, confirm and deny flows. Record results.
6. **Keep the team failure-case log:** at least five cases found and explained (cause, evidence, what was or could be done). Collect them from every member.
7. **Draw the system architecture diagram** for the proposal and the slides, specific to this product.
8. **Keep a shared checklist** of the brief's requirements (Section 4) and deadlines, and check it weekly.

**Work alone with.** The stub endpoint, fake Sheet data and the n8n chat with stub tools.

**Watch out for.** Photos taken before registry IDs exist. Random splitting in Roboflow instead of the registry split. Consent gaps. Leaving end-to-end tests until the last week.

**Report and slide section.** Data governance and the split, the responsible-AI design (privacy, consent, bias, misuse) as built into the product, end-to-end results and the failure-case summary.

### 12.8 Tasks for every member

- [ ] Photograph and label an equal share of the registry cards. Members 3 to 6 take more of the early labelling so Members 1 and 2 can start training sooner.
- [ ] Build your own front end in your **own** repo: your own look and layout, image input, vision result, embedded team agent with the shared `session_id`, and at least one extra feature of your own (for example a collection tab, camera guide overlay or defect highlight toggle).
- [ ] Add at least one responsible-AI feature to your front end (Section 11).
- [ ] Record your own 3 to 5 minute demo video.
- [ ] Write your own report and slide section in your own words.
- [ ] Be able to answer questions on any part of the product. Buddy pairs: Members 1 and 2, Members 3 and 6, Members 4 and 5. Each pair reviews the other's work and can explain it.
- [ ] Give the team your front-end repo link and demo video link for the report.

## 13. Working plan (no waiting on each other)

**Phase 0: contracts (all, 1 to 2 days).** Freeze: card registry, vision JSON, session link, Sheet columns, tool contracts. Member 3 publishes the stub endpoint; member 5 creates the Sheet with sample rows; member 6 creates the registry.

**Phase 1: parallel build.** Everyone builds against stubs. In parallel: photograph and label, train quick baselines, iterate as data grows.

**Phase 2: integration.** Member 3 swaps stubs for real models and runs the contract test. Member 4 connects the agent to member 5's tools. If a model is weak, the stub path still lets the rest of the product demo.

**Phase 3: evaluation and delivery.** Test-set evaluation (once), agent test set, timings, failure cases, report, slides, demo videos.

Key dates (from the brief): proposal due Lesson 16, 23:59 (MS Teams); FA report, slides, code, front ends and demo videos due **29 January, 13:00** (SA3.0 and GitHub); presentation in Week 12 (30 minutes with questions, live demo).

## 14. Repository (Soe San)

```
c389-fa-pokemon/
  README.md                 setup and run instructions (each owner adds their section)
  docs/                     PRD, architecture diagram, tools.md, proposal and report PDFs
  vision/
    detector/               training notebooks, config, weights (or link), metrics
    defect/                 training notebooks, grading rule, metrics
    service/                FastAPI app, requirements, Dockerfile if used
  n8n/workflows/            exported workflow JSONs (credentials removed)
  sheets/schema.md          tab and column definitions
  web/                      team page
  eval/                     agent_test_set.csv, results, failure_cases.md, timings
  .env.example              placeholders only
  .gitignore                ignores .env, data/, images, large weights if hosted elsewhere
```

Conventions:
- `main` is protected; work on branches per module; pull requests reviewed by a buddy.
- One folder per owner to avoid merge conflicts.
- **Never commit** API keys (JustTCG, n8n, LLM), `.env`, Sheet credentials, or **any images or dataset files**. Images stay in Roboflow, the module drive or your devices.
- Export n8n workflows as JSON and remove credentials before committing.
- Each member's own front end lives in **their own** repo, not this one.

## 15. Rules to keep in mind

- Proposal, report, front ends and demo videos are each member's or the team's own work; generative AI may be used for reference only. Similarity checks run across teams, including teams on PS5.
- Teams on the same problem statement must not share data, labels, models, code, workflows, reports or slides.
- Late work without agreement, or work written by AI, is marked in the F band. A missing front end or demo video scores 0.
- Photograph only with permission; no faces; mock names only; delete everything at the end of the module.
- Every member attends the presentation, presents a part and can answer questions on any part of the product.

## 16. Open decisions

1. Which team member takes which member number (and Soe San's module).
2. Grading rule: confirm start weights with the team (grade 20 cards independently, then compare).
3. How identification queries JustTCG and how many API calls a scan costs.
4. Exact JSON field names and tool contracts.
5. Alert channel (email, Telegram or other) and threshold default.
6. Where the vision service is hosted and how it stays warm for the demo.
7. Whether the card back and rotated cards are in scope for `card`.
8. Confirm with the lecturer that price alerts and grading are both in scope as planned.

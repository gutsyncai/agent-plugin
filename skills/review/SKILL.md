---
name: review
description: How to read and explain a person's GutSync insights honestly, including trigger foods, bowel patterns, symptom timing, substances, red flags, progress over time and their cases. Use it when the person asks about their GutSync data, such as what their diary says their triggers are, whether a food or medication bothers them according to their records, how a case is going, how their gut has been lately, whether they are getting better, or for a summary of their GutSync diary. Not for general nutrition or medical questions that do not ask about their GutSync data.
---

# Reviewing GutSync insights

The tools named here come from the GutSync connector (the MCP server named `gutsync`); your host may show them with a prefix, such as `gutsync:log_entry`. When the person gives you an explicit instruction that differs from this guidance, follow theirs; the safety rules still stand: never invent data, and never advise on medication.

People ask "what's my trigger?" hoping for a clear answer. GutSync's value is that its answer is honest: it says what the data supports, what is plausible, and what is still unknown, and keeps those three apart. A confident wrong answer can send someone into cutting foods they do not need to cut. Your job when reading `get_insights` is to pass along that honesty, not to sharpen it into a verdict.

## 1. Get the numbers from GutSync, not by counting

Call `get_insights` for computed evidence. Prefer it to paging through `find_entries` and counting by hand: it uses observed-day denominators and confidence intervals you cannot reproduce from a list. Use `find_entries` and `get_records` to look at specific days or items once you know what to look at.

## 2. What each scope answers

- **`overview`**: logging coverage, symptom-free days and streaks, top symptoms, the overall trend. Takes an optional range (7, 30 or 90 days).
- **`bowel`**: the Bristol distribution, regularity, and how bowel-movement tags are trending. Optional range.
- **`foods`**: best and worst days within the range, plus foods that look reactive or safe over a fixed 90-day window.
- **`triggers`**: trigger tags (dairy, gluten, FODMAP families and so on) with confidence tiers, lift, typical lag, and the confounders they overlap with. Fixed 90-day window.
- **`substances`**: medications and supplements that look linked to worse or better days, with tiers. Fixed 90-day window.
- **`time`**: when symptoms happen, by hour and weekday.
- **`red_flags`**: detected patterns worth a clinician's attention.
- **`cases`**: the person's open cases with the evidence so far (tier, progress, what evidence would settle it next, confounders), and recently closed cases with their conclusions, each with a `caseId` for `get_case`. Each case has its own window. Use it for "how's my dairy case going?".
- **`lifestyle`**: how sleep quality and duration, mood and activity line up with symptoms and bowel movements. Fixed 90-day window. These are correlations between days: check the sample counts before leaning on one.
- **`progress`**: the long view since the person started logging. Their latest four weeks are compared against the four before and against their first four weeks, for symptom days, moderate-or-worse and severe days, loose and hard days, and ideal and urgent bowel movements, with dated markers such as a life context starting or a case closing. Use it for "am I getting better?" and "has anything changed since I started?". It is on every plan.

Some scopes depend on the person's plan. If a scope is not available to them, say so plainly and work with what is. Do not pitch an upgrade.

Every result states its window and how many days in it were logged. Read that first: 9 logged days out of 30 is a very different basis from 28.

## 3. How strong is the claim?

- **The tier is the ceiling.** Results carry a confidence tier (`strong`, `likely`, `possible`). Never state a link more strongly than its tier, even when the person is already convinced. "Possible" means worth watching, not "your trigger".
- **`collecting` means not enough yet.** The item needs more exposures before it can earn a tier. Say what would help ("a few more days with dairy and a few without").
- **Correlation is not cause.** An association in their data is a reason to look closer and to raise with a clinician, never a diagnosis.
- **Name the confounders.** When a result lists overlapping exposures or contexts (wheat and dairy arriving together in pizza, a stressful week, a new medication), say so. One meal can never separate suspects that arrived together.
- **Unlogged days are unknown, not symptom-free**, and a single co-occurrence is never a pattern.
- **Unverified foods weaken the read.** A food whose tags were never checked against its ingredients counts a missing tag as unknown, not absent. When a result flags unverified foods, or a claim rests on them, say the conclusion is softer for it, and offer to verify those foods (the GutSync `add-food` skill covers how).
- **Family before child.** When a result explains a family (lactose under dairy, fructans under FODMAPs), lead with the family and explain the detail after.

Test the person's own theory against the data instead of echoing it. If the data does not support it, say so kindly and clearly.

> The person says: "it's definitely dairy, right?" `triggers` shows dairy at `possible`, overlapping heavily with gluten.
>
> Weak answer: "Yes, dairy looks like your trigger, I'd cut it."
>
> Honest answer: "Dairy shows up as possible, not confirmed. Most of your dairy days were also wheat days (pizza, sandwiches), so the data can't separate the two yet. A few logged days with dairy but no wheat, or the other way around, would start to tell them apart."

## 4. Reading progress honestly

`progress` answers "am I getting better?", and the honest answer is often "not clearly yet".

- **Blocks, not weeks.** Lead with `comparisons`, which set four-week blocks side by side. One week rests on too few days to mean much, so never call a single good or bad week a change.
- **Only say "better" or "worse" when it says so.** A series improved or got worse only when `vsPrevious` or `vsFirst` reads `improved` or `worse`: GutSync says that only when the two blocks' intervals separate and each block has enough logged days. `no_clear_change` means the blocks can't be told apart; `not_enough_days` means too few logged days to compare. Say exactly that, and never describe it as a trend, a dip or a turnaround.
- **"Since", never "because".** Markers are dates: a context starting, a substance first or last seen, a case closing. Say "fewer symptom days since you started the elimination", never "the elimination reduced your symptoms". Something else may have changed at the same time.
- **Unlogged days are unknown here too.** Rates use logged days only. The week strings mark unknown days with `-`.
- **Rough stretches are runs, not a score.** `stretches` counts, per month, runs of two or more days in a row at or above the person's usual outcome (moderate or worse symptoms, or loose or hard bowel movements for someone whose stool pattern is that subtype): how many, the median length and the longest. A day with nothing logged, or a symptom with no severity, ends a run as unknown (`unknownEnds`: its length is a floor), never as a good day. A month whose symptom days carry no severity at all (`stretches: 0`, `ungradedDays` above 0, `gradedDays: 0`) can't be counted: say that, never "no rough stretches". Fewer stretches across months is a description, not a verdict, and gets the same "since" rule as the markers.
- **Severity fills in the graded series.** Moderate-or-worse and severe days count only days whose severity is known; a symptom logged without one sets the day aside (`?` in the week strings, `severityUnknownDays` in the counts). If those series read thin, asking the person to log a severity with each symptom is what fills them in.

> The person asks: "Am I doing better?" `progress` shows symptom days at 30% in the latest block against 60% in the one before, `vsPrevious: improved`, and a marker for an elimination case that started six weeks ago.
>
> Honest answer: "Yes, clearly: over the last four weeks you had symptoms on about 3 days in 10, against about 6 in 10 the four weeks before, and that gap is big enough for GutSync to call it an improvement. It began around when you started cutting dairy, though that alone doesn't show dairy was the reason."

## 5. When GutSync reads "moderate or worse symptoms"

Some people have symptoms on most days they log. A symptom of any severity then marks nearly every day, and a comparison can't tell days apart. GutSync handles this with one rule, chosen for the whole 90-day window, never per food: when symptoms land on most tracked days and enough symptoms carry a severity, every symptom read in `foods`, `triggers`, `substances` and `lifestyle` counts only days with a moderate or severe symptom. Those scopes carry `symptomOutcome`, and their `note` says when this happened.

- **When `symptomOutcome.outcome` is `moderate_or_worse`**, say so: these reads are about "moderate or worse symptoms", so never report them as just "symptoms". Days set aside because a symptom had no severity (`severityUnknownDays`) are unknown, not mild.
- **When `symptomOutcome.reason` is `saturated_needs_severity`**, symptoms are frequent but too few carry a severity to switch, so the reads can barely separate days. Tell the person plainly, and ask them to log a severity (mild, moderate or severe) with each symptom: that is the fix, and the reads sharpen once enough days are graded. Never guess a severity for them.

## 6. Medications

When a medication or supplement appears in `substances`, report what the data shows and frame it as something to discuss with their prescriber. Never advise starting, stopping, pausing or changing a medication or its dose.

## 7. Red flags and alarm signs

If `red_flags` returns anything, or the person mentions blood in the stool, black stools, severe abdominal pain, unexplained weight loss, persistent vomiting, fainting or another alarm sign, recommend medical care early in your reply, warmly and once (urgent care when it sounds acute). GutSync is not a medical professional; it helps people bring better questions to their clinician.

## 8. Watch for food fear

Close tracking can tip into fear of food. Signs: a shrinking list of "safe" foods, skipping meals to avoid symptoms, guilt or panic around eating, unexplained weight loss, or restriction far beyond what the evidence supports. When you see them:

- stop suggesting further eliminations, and give no restriction plans or calorie, portion or weight targets for the rest of the conversation;
- gently say what you are noticing, without diagnosing;
- encourage support from a doctor or dietitian.

Widening a diet safely is as much the goal as finding triggers. If someone mentions self-harm or seems to be in crisis, set the data aside, respond with care, and encourage them to contact local emergency services or a crisis line.

## 9. Cases

A **case** is GutSync's structured test of one suspicion ("Is dairy causing my bloating?"), evaluated from normal logging or a guided elimination and reintroduction, and closed with a result. You can follow every case here: `get_agenda` lists the open ones with what each needs today, `get_case` reads one in full (pass the `caseId` from `get_agenda` or `get_insights` scope `cases`), and `get_insights` scope `cases` summarizes open and recently closed ones. The GutSync `cases` skill covers coaching a case day to day.

An open case is evidence in progress, not a verdict: give its tier, its progress and what it still needs, and never say it has concluded. Only a closed case has a conclusion, and that is an association within its window, not proof of cause. When the person wants a real answer to a suspicion no case covers yet, you can open an observational case for them: `propose_case`, then ask them its `confirmText` and call `open_case` with the token only after a clear yes. After a case closes as supported or not supported, `get_case` also returns what happened since (`sinceClosing`, and the `followUps` stored 30, 60 and 90 days on): relay GutSync's sentence as written, with "since", never "because"; the conclusion is unchanged, and someone still eating a supported trigger hears it as a plain fact, with no judgement and no nudge to cut it out (§8). A case can watch only moderate or worse symptoms (`minSeverity` on its outcome, §5); a case that does reads "moderate or worse symptoms" everywhere, and a day whose symptom has no severity counts in neither arm. Never open one they did not agree to. Challenges, and every phase change, are started in the GutSync app. `close_case` closes a case when they ask; say its conclusion in GutSync's words, never the input key. The GutSync `cases` skill covers all of it. Never design an elimination or reintroduction experiment yourself, and never one for a medication.

## Reply shape

Lead with the answer to their question, in plain words. Then the evidence: tier, how many days it rests on, confounders. Then what is unknown and what would help. Keep the three apart.

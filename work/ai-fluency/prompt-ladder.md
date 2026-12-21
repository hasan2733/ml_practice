# The Prompt Ladder — Abid Hasan

Task from my track: get useful help reviewing an ML notebook before submission. One layer added per version; outputs compared side by side. Excerpts below are representative of each run.

## Baseline (weak prompt)

**Prompt:** "Review my ML notebook."

**Output excerpt:** "Sure! Here are some general tips for reviewing ML notebooks: check your data, avoid overfitting, use cross-validation, document your work, and make sure your code is clean and reproducible. Let me know if you want help with anything specific!"

**Notes:** Changed: nothing yet — this is the control. Improved: n/a. Still failed: it reviewed nothing; generic advice I already knew, no reference to my actual notebook, no priorities. Next: state the actual goal.

## Version 1 — layer added: clearer goal

**Prompt:** "Review my ML notebook and tell me whether it is ready to submit for my FlyRank Machine Learning internship, and what to fix first."

**Output excerpt:** "To judge submission readiness, check: (1) does the notebook state the research question, (2) are results interpreted, not just printed, (3) is there a limitations section. Fix the missing interpretation first."

**Notes:** Changed: added the decision the review must support. Improved in output: it stopped listing generic ML tips and produced a readiness checklist ordered by importance. Still failed: it assumed what my notebook contains; it never asked what was in it. Next: give it real context.

## Version 2 — layer added: real context

**Prompt:** adds: "Context: the notebook frames a content-refresh ranking task. It has a research question, a data-contract section, and a baseline score, but no model comparison yet. My name is Abid Hasan, final-year CSE at Southeast University; the reviewer is an ML practitioner."

**Output excerpt:** "Given the baseline exists but no comparison, your biggest submission risk is claiming the baseline is 'good' with nothing to compare against. Add a naive-rule comparison before anything else."

**Notes:** Changed: pasted the notebook's actual contents and my situation. Improved: advice became specific to my gap (no comparison) instead of hypothetical. Still failed: output was a long wall of text; I had to mine it for actions. Next: specify output format.

## Version 3 — layer added: specified output format

**Prompt:** adds: "Answer as a table: Issue | Evidence in notebook | Severity (blocker/major/minor) | Exact fix. Maximum 7 rows, blockers first."

**Output excerpt:** "| No naive baseline comparison | Section 4 reports score alone | Blocker | Add rule-based ranking and compare Precision@50 | ..."

**Notes:** Changed: table format with severity and row cap. Improved: I could act on it in order without re-reading; blockers surfaced first. Still failed: one row invented a section number that does not exist — format made it look more authoritative than it was. Next: verification requirements.

## Version 4 — layer added: verification requirements

**Prompt:** adds: "Only cite sections, numbers, or claims that appear in the context I gave you. If something is not in the context, write 'not provided' instead of guessing. End with a list of anything you assumed."

**Output excerpt:** "| Model comparison | Not provided | Blocker | ... | Assumptions: I assumed the baseline uses a time-aware split; not stated in your context."

**Notes:** Changed: no-invention rule plus an assumptions list. Improved: the invented section number disappeared, and the assumptions list exposed a real gap — I had not stated my split strategy anywhere. Still failed: it became slightly over-cautious, flagging minor wording as 'not provided' and padding the table. Honestly, this version made the output longer and a bit more annoying to read, even though it was more trustworthy. Next: quality criteria to separate blockers from noise.

## Version 5 — layer added: quality criteria

**Prompt:** adds: "A blocker is only something that would make a reviewer reject or request major revision: leakage, no comparison baseline, metrics without interpretation, or claims the data cannot support. Style issues are minor and go last."

**Output excerpt:** "Blockers: (1) no naive comparison, (2) split strategy unstated — leakage cannot be ruled out. Major: metric reported without interpretation. Minor: heading numbering."

**Notes:** Changed: defined what counts as a blocker. Improved: severity stopped being vibes; two real blockers stood out and style noise sank to the bottom. Still failed: it still cannot see my actual code, so code-level bugs are invisible to it. Next: paste the notebook text itself, or run a linter first and feed that in.

## Final reusable prompt

"Review my ML notebook for submission readiness. Context: [paste notebook outline, key results, and what is missing]. Answer as a table — Issue | Evidence in notebook | Severity (blocker/major/minor) | Exact fix — maximum 7 rows, blockers first. A blocker is only something that would make a reviewer reject or request major revision: data leakage, no comparison baseline, metrics without interpretation, or claims the data cannot support. Only cite sections, numbers, or claims from the context I gave you; write 'not provided' instead of guessing. End with a list of anything you assumed."

Anyone on the ML track can reuse this by swapping the context block.

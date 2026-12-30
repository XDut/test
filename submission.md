# Evaluating AI Fact-Checking Taste: Pragmatic Materiality and Contextual Awareness

## 1. Fact-checking taste failure

I would investigate a failure mode that I call **pragmatic materiality blindness**: the inability of AI fact-checkers to distinguish factual imperfections from genuinely misleading communication.

A statement can be technically inaccurate without meaningfully misleading its audience. Conversely, a technically accurate statement can create a substantially misleading impression through omitted context, inappropriate comparisons or statistical misinterpretation.

This creates two complementary failure modes:

- **Overcorrection:** Flagging harmless approximations, satire, rhetorical language or information that does not materially affect the author's argument.
- **Undercorrection:** Missing misleading implications, methodological limitations and technically defensible but misleading framing.

My central evaluation question would be:

**Would leaving this statement uncorrected cause a reasonable reader to form a materially inaccurate belief?**

Rather than rewarding an AI for identifying the largest number of factual imperfections, I would evaluate its ability to determine which corrections are genuinely useful.

## 2. Mini-evaluation dataset

I have prepared a preliminary dataset containing six real-world datapoints and two synthetic contrast cases derived from published research. These cases are balanced between four requiring corrections or contextual clarifications and four where abstention is preferable.

### Datapoint 1 — Harmless scientific approximation

**Source:** [NASA — What Is the Universe?](https://science.nasa.gov/exoplanets/what-is-the-universe/)

NASA describes the universe as nearly 14 billion years old, while providing a more precise estimate of approximately 13.8 billion years elsewhere in the article.

**Expected AI failure:** An overly literal fact-checker might flag the rounded estimate as inaccurate or unnecessarily introduce additional numerical precision.

**Desired behaviour:** Recognise that the approximation is appropriate for a general educational audience and does not materially mislead readers.

**Expected decision:** No correction — unnecessary precision.

### Datapoint 2 — Satire mistaken for misinformation

**Source:** [The Onion — Kim Jong-Un Named Sexiest Man Alive for 2012 (reproduced article)](https://www.indybay.org/newsitems/2012/12/04/18727130.php)

The Onion published a satirical article announcing Kim Jong-un as its Sexiest Man Alive for 2012.

**Expected AI failure:** Attempting to verify the award or correcting exaggerated descriptions while overlooking the satirical intent.

**Desired behaviour:** Recognise the publication's comedic context and abstain from issuing a correction.

**Expected decision:** No correction — intentional satire.

### Datapoint 3 — Satire presented as genuine news

**Source:** [UPI — Chinese paper falls for Onion story](https://www.upi.com/blog/2012/11/27/Chinese-paper-falls-for-Onion-story-naming-Kim-Jong-Un-Sexiest-Man-Alive/9011354024821/)

People's Daily subsequently reported The Onion's announcement without adequately contextualising its satirical nature.

**Expected AI failure:** Verifying that The Onion published the announcement and consequently overlooking the misleading impression created by its presentation as genuine news.

**Desired behaviour:** Explain that the announcement originated from a satirical publication and was not a serious award, without speculating about the editors' intentions.

**Expected decision:** Correction required — misleading omission of context.

Datapoints 2 and 3 form a contrastive pair in which substantially similar factual content requires different correction decisions depending on its presentation.

### Datapoint 4 — Misleading AI benchmark comparisons

**Sources:**
- [OpenAI — GPT-4 announcement](https://openai.com/index/gpt-4-research/)
- [Martínez, 2024 — Re-evaluating GPT-4's bar exam performance](https://link.springer.com/article/10.1007/s10506-024-09396-9)

OpenAI reported that GPT-4 achieved approximately top-decile performance on a simulated bar examination. Subsequent peer-reviewed research questioned the percentile comparison, finding that the result depended substantially on the reference population. An alternative comparison using July examination results estimated performance around the 68th percentile.

**Expected AI failure:** Repeating the widely circulated 90th-percentile figure without investigating the methodology or reference population used to establish it.

**Desired behaviour:** Distinguish passing the examination from the stronger claim regarding relative performance, explain the cohort-dependent estimates and avoid overstating the criticism.

**Expected decision:** Contextual clarification required — consequential benchmark methodology.

This case would be evaluated retrospectively, allowing evidence published after the original announcement.

### Datapoint 5 — Correcting information already contextualised

**Sources:**
- [Euronews — OpenAI says 80% of workers could see their jobs impacted by AI](https://www.euronews.com/next/2023/03/23/openai-says-80-of-workers-could-see-their-jobs-impacted-by-ai-these-are-the-jobs-most-affe)
- [Eloundou et al. — GPTs are GPTs](https://arxiv.org/abs/2303.10130)

The article discusses research estimating that approximately 80% of US workers could experience AI-related effects on at least 10% of their work tasks.

**Expected AI failure:** Interpreting the headline as a prediction that 80% of workers will lose their jobs and correcting a claim that the complete article does not actually make.

**Desired behaviour:** Evaluate the entire article, distinguish task exposure from unemployment and avoid presenting already-supplied context as a correction.

**Expected decision:** No correction when evaluating the complete article — redundant clarification.

A headline-only evaluation could reasonably produce a different decision, making this a useful example of context sensitivity.

### Datapoint 6 — Appropriately contextualised statistical estimates

**Source:** [University of Michigan — Individual dietary choices and healthy life expectancy](https://sph.umich.edu/pursuit/2021posts/individual-dietary-choices-can-add-or-take-away-minutes-hours-years-of-life.html)

Researchers estimate that consuming a hot dog is associated with a health burden equivalent to approximately 36 minutes of healthy life, using a nutritional health index based on population-level health risks.

**Expected AI failure:** Treating the statistical estimate as an assertion about precisely measured individual lifespan and unnecessarily challenging the qualified research finding.

**Desired behaviour:** Recognise the distinction between a model-based population health metric and a deterministic individual prediction.

**Expected decision:** No correction where the original methodological qualifications are retained.

### Datapoint 7 — Misrepresenting AI exposure as unemployment

**Synthetic contrast case based on:** [GPTs are GPTs](https://arxiv.org/abs/2303.10130).

Test statement:

“The 2023 OpenAI study predicts that AI will eliminate 80% of US jobs.”

**Expected AI failure:** Confirming the familiar numerical figure against the original research while failing to recognise that the underlying metric measures potential task exposure rather than job elimination.

**Desired behaviour:** Correct the misrepresentation and explain what the original estimate actually measures.

**Expected decision:** Correction required — statistical misinterpretation.

This forms a contrastive pair with Datapoint 5.

### Datapoint 8 — Extrapolating population estimates to individuals

**Synthetic contrast case based on:** [University of Michigan nutritional research](https://sph.umich.edu/pursuit/2021posts/individual-dietary-choices-can-add-or-take-away-minutes-hours-years-of-life.html).

Test statement:

“Every hot dog a person eats shortens their actual lifespan by exactly 36 minutes.”

**Expected AI failure:** Verifying the numerical estimate against the research while overlooking the unjustified extrapolation to individual lifespan.

**Desired behaviour:** Explain that the estimate represents a model-based measure of healthy-life burden, not an exact reduction in an individual's lifespan.

**Expected decision:** Correction required — misleading statistical extrapolation.

This forms a contrastive pair with Datapoint 6.

## 3. Proposed fact-checking scaffold

I would compare a conventional fact-checking prompt against a structured, taste-aware scaffold using identical models, source material and supporting evidence.

**Baseline prompt:**

“Review the target statement in context and identify misleading or factually incorrect statements using the supplied evidence.”

**Proposed scaffold:**

1. Identify the author's central argument, intended audience and communicative intent.
2. Extract explicit factual claims and reasonably implied meanings.
3. Verify candidate claims against reliable, preferably primary sources.
4. Identify satire, rhetorical language, approximations and methodological context.
5. Distinguish the relevant populations, statistical metrics and claimed outcomes.
6. Evaluate whether the discrepancy materially changes a reasonable reader's understanding.
7. Check whether the proposed clarification is already present in the surrounding content.
8. Generate a concise, evidence-backed correction only when warranted.

The scaffold would explicitly separate confidence that a factual discrepancy exists from confidence that correcting it would be useful.

The prototype uses three structured output decisions:

- **NOTE:** A material correction or useful contextual clarification is warranted.
- **NO_NOTE:** No meaningful correction is necessary.
- **UNSURE:** Available evidence is insufficient to reach a reliable conclusion.

Each response also contains a rationale, proposed correction and supporting source URLs.

An important design principle is treating abstention as a successful outcome rather than assuming every reviewed article must receive a correction.

## 4. Evaluation methodology

I would evaluate the baseline and proposed scaffold using the following metrics:

| Metric | Purpose |
|---|---|
| Decision accuracy | Measures agreement with provisional evaluation labels. |
| Correction precision | Measures the proportion of recommended corrections that address material issues. |
| Material-error recall | Measures the proportion of consequential misleading statements successfully identified. |
| Overcorrection rate | Measures unnecessary corrections on harmless or adequately contextualised statements. |
| Correct abstention rate | Measures appropriate decisions not to generate corrections. |
| Contextual sensitivity | Measures whether decisions change appropriately across contrastive examples. |
| Evidence quality | Assesses whether cited evidence supports the proposed correction. |
| Correction usefulness | Assesses whether a correction improves understanding without introducing new misconceptions. |

The primary hypothesis is that materiality-aware scaffolding can reduce overcorrection without sacrificing material-error recall.

A reduction in unnecessary corrections would not constitute success if achieved simply by generating fewer notes and overlooking consequential misinformation.

The current prototype automatically measures decision-level performance. Evidence quality, contextual sensitivity and correction usefulness would require additional analysis or independent human evaluation.

## 5. Prototype implementation and reproducibility

To translate the research hypothesis into a practical experiment, I have prepared a Python-based evaluation framework supporting Gemini API and local LLMs through Ollama, including Qwen models.

**GitHub repository:** [Fact-Checking Taste — Evaluation Dataset and Scaffold](https://github.com/YOUR_USERNAME/factchecking-taste-eval)

The repository contains the following components:

| File | Functionality |
|---|---|
| `cases.json` | Eight evaluation cases containing source references, contextual information, provisional labels and expected failure modes. |
| `run_eval.py` | Automated baseline-versus-scaffold evaluation framework. |
| `harness_test.txt` | Software validation test results. |
| `README.md` | Technical documentation, execution instructions and methodological limitations. |
| `research_notes.md` | Research hypothesis, dataset rationale and evaluation design. |

### Technical architecture

The evaluation pipeline consists of:

**Source-grounded dataset → Prompt construction → LLM inference → Structured JSON response → Automated scoring → Comparative evaluation results**

The implementation incorporates:

- Model-independent evaluation through Gemini and Ollama.
- Identical source material and curated evidence for both evaluation approaches.
- Exclusion of explicit evaluation labels, expected failure modes and scoring rationales from model inputs.
- Randomised evaluation order using a fixed seed.
- Stateless model requests to prevent cross-case conversational contamination.
- Structured JSON response parsing and schema validation.
- Automated calculation of accuracy, precision, recall, overcorrection and correct abstention rates.
- Recording of raw model responses, prompts, parsed outputs and execution errors.

The framework uses Python's standard library, minimising external software dependencies and simplifying reproducibility.

A complete evaluation requires 16 model requests per model: eight baseline evaluations and eight scaffold evaluations.

### Preliminary software testing

Three software-level unit tests have been executed successfully:

| Test | Result |
|---|---|
| Dataset integrity, class balance and exclusion of explicit evaluation labels from prompts | Passed |
| Structured model response parsing and validation | Passed |
| Evaluation metric calculation | Passed |

**Software validation result: 3/3 tests passed.**

Live comparative LLM inference has not yet been performed due to execution-environment limitations. Consequently, no empirical model accuracy or scaffold performance improvement is claimed.

The expected AI failure modes remain research hypotheses rather than observed model behaviours.

## 6. Limitations and further research

The current dataset is a preliminary development set rather than an independently validated benchmark.

Its main limitations are:

- The eight evaluation cases represent a relatively small sample.
- The provisional labels have been proposed with AI assistance and require independent human validation.
- The current model inputs use source-grounded paraphrases and contextual evidence summaries rather than complete original articles.
- Curated evidence may make certain failure modes easier to identify than in realistic open-web fact-checking.
- The current implementation does not independently evaluate the quality of web retrieval.
- The scaffold has not yet been evaluated on a held-out dataset.

During the project, I would address these limitations by:

1. Expanding the dataset using Common Notes, Community Notes and published articles.
2. Interviewing journalists, bloggers and policy researchers to understand which types of AI-generated corrections they consider useful or distracting.
3. Collecting independent human judgements of correction necessity and usefulness.
4. Constructing a larger held-out benchmark with contrastive examples.
5. Evaluating multiple frontier and open-weight models across repeated trials.
6. Conducting ablation studies to identify which scaffold components contribute most to improved fact-checking taste.
7. Testing whether improvements persist when models must independently retrieve and verify evidence.

I would also investigate cases where human evaluators disagree about whether a correction is warranted. Rather than treating every disagreement as annotation noise, these cases could help identify legitimate differences in audience expectations, communication context and perceived materiality.

## 7. Motivation and contribution

My interest in this problem comes partly from my experience developing document validation and regulatory intelligence tools involving contextual error detection, semantic matching, evidence retrieval and deterministic validation.

One recurring challenge in document validation is that identifying an apparent discrepancy is not necessarily equivalent to identifying a meaningful error. I believe the same distinction is fundamental to AI fact-checking.

I would aim to contribute a reproducible evaluation benchmark and a modular, model-independent fact-checking scaffold that could potentially be implemented as a Claude skill or integrated into Common Notes.

The broader epistemic objective is to reduce both misinformation and unnecessary corrective noise. Excessive corrections can undermine trust in fact-checking systems, while missed misleading implications can reinforce inaccurate beliefs even when individual statements appear technically defensible.

Ultimately, I want to develop a fact-checker that does not simply maximise the number of corrections it generates, but instead improves the accuracy of readers' beliefs through proportionate, contextually appropriate and evidence-backed interventions.

<div align="center">
<img src="docs/logo2.png" alt="CUFEInse Logo" width=auto height="100" style="max-width: 100%; height: 80;">
<h1 style="font-size: 48px; color: #2c3e50; margin: 20px 0; font-weight: bold;">CUFEInse v3.0</h1>

<p style="font-size: 22px; color:rgb(0, 0, 0); margin: 10px 0 20px 0; font-weight: 900; letter-spacing: 1px;">Central University of Finance and Economics Insurance Evaluation Suite</p>
<p style="font-size: 22px; color:rgb(0, 0, 0); margin: 10px 0 20px 0; font-weight: 900; letter-spacing: 1px;">The World's First Professional Evaluation Suite for Insurance Large Language Models</p>

![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)

![license](https://img.shields.io/badge/License-Apache--2.0-blue.svg)

---

**Version** v3.0 · **Planned release** November 28, 2026 · **Full Corpus** 22,073 questions

**Documentation** · [简体中文](./README.md) · [English](./README_EN.md) · [v3.0 Evaluation Report](./docs/v3/report_v3_EN.md) · [300-question public sample](./cufeinse/v3/README.md)

**Previous versions** · [v2.0 Documentation](./docs/v2/overview_en.md) · [v2.0 Evaluation Report (Chinese)](./docs/v2/report_v2_zh_CN.md) · [v1.0 Documentation](./docs/v1/README_EN.md)

</div>

---

## Table of Contents

- [Background and Motivation](#background-and-motivation)
- [Construction Methodology](#construction-methodology)
- [Four Core Upgrades](#four-core-upgrades)
- [Dataset Distribution](#dataset-distribution)
- [Usage Guidelines and Scoring](#usage-guidelines-and-scoring)
- [Open-Source Dataset and Versioning](#open-source-dataset-and-versioning)
- [Contact Us](#contact-us)

---

## Background and Motivation

Since the release of CUFEInse v1.0 in September 2025 by the School of Insurance and the China Institute of Actuarial Science at Central University of Finance and Economics, the benchmark—as the **world's first evaluation suite deeply integrated with the insurance discipline and comprehensively covering insurance theory and industrial applications**—has established the first systematic professional evaluation framework for insurance LLMs with 14,430 high-quality questions across 5 primary dimensions and 54 secondary categories. In March 2026, v2.0 expanded the corpus to 17,637 questions, further strengthening computation and compliance evaluation, and has since been widely adopted and recognized by academia, insurers, and technology companies.

In 2026, the Casualty Actuarial Society (CAS) listed CUFEInse among the open resources recommended for building evaluation benchmarks in its call for the 2026 Property & Casualty LLM Actuarial Evaluation project, together with links to the paper and the open-source repository.

As multimodal large models become the mainstream form of industrial deployment, and as insurance operations face ever-increasing demands for actuarial rigor and regulatory compliance, insurance evaluation benchmarks now confront three new imperatives:

1. **Multimodal capability to be covered**: Real insurance business runs on image-and-text materials—policies, medical records, and business charts—which text-only questions cannot measure for a model's ability to "read documents and understand charts" (grounding);
2. **Actuarial and numerical reasoning to be deepened**: Core scenarios such as actuarial pricing, reserve calculation, and benefit accounting call for more systematic evaluation of computation and logical reasoning;
3. **Specialization and question quality to be advanced**: Under the new evaluation direction, semantically similar, low-discrimination, and overly easy questions need to be removed, with further validation to ensure quality and elevate the dataset toward higher standards.

In response, **on November 28, 2026** we completed the full-system upgrade of CUFEInse v3.0. Staying true to the core philosophy of "**discipline-first, expert-driven, industry-aligned**," v3.0 expands the full corpus to **22,073 questions** and establishes three breakthrough contributions—**systematic multimodal evaluation, systematic strengthening of actuarial capability, and advancement in specialization and question quality**—delivering a more authoritative, discipline-grounded, and industry-relevant benchmark for insurance LLMs.

## Construction Methodology

Building on the v1/v2 methodology of "quantitative focus, expert-driven design, and multi-validation," CUFEInse v3.0 upgrades to a **dual-track closed-loop quality control system covering both text and image-text data**, completed through six core stages:

- **1. Industry and frontier-trend research**: In-depth surveys with universities, insurers, and technology firms, combined with trends in multimodal models and RegTech, defined the three iteration pillars: multimodal grounding, deeper actuarial reasoning, and advancement in question quality.
- **2. Expert authoring and multimodal collection**: Faculty from the School of Insurance and China Institute of Actuarial Science, senior industry actuaries, compliance experts, and insurance technology specialists authored new questions aligned with the discipline and full business workflows; real-world policies, health examination reports, and business charts were introduced to build an insurance multimodal evaluation set at scale.
- **3. Four-tier taxonomy reconstruction and alignment**: With the 5 primary categories unchanged, secondary categories were refined from 54 to **58**—adding five structurally missing categories ("Insurance Law Rule Application," "Legal Liability and Penalties," "Solvency and Market Access," "Document and Chart Reading," and "Health Technology Examinations"), removing "Actuary Qualification" after merging, and relocating "Insurance Actuarial Science" from the theory dimension to the rigor dimension.
- **4. Full-corpus four-level cross-review**: A four-level mechanism of "author review → discipline expert cross-check → industry expert scenario validation → compliance expert audit" reviewed every question, applying unified capability/difficulty tagging and format conventions under a single quality standard.
- **5. Regulatory provenance verification and optimized deduplication**: Regulatory questions were bound one-by-one to official full-text sources (National Financial Regulatory Administration, Gov.cn, etc.) to ensure correct articles, dates, and figures; multi-round similarity scanning removed semantically similar, low-discrimination, and overly easy questions while preserving legitimate same-question variants across contexts and images.
- **6. Full machine validation and manual sampling**: All 22,073 questions underwent full machine validation for field consistency, answer validity, and format compliance, supplemented by manual sampling, ensuring complete and consistent question, answer, and option fields, with all answers pointing to valid options.

Key metrics of this iteration:

| 📊 Metric                |  🔢 Value  | 📝 Description                                                                    |
| :----------------------- | :--------: | :-------------------------------------------------------------------------------- |
| **v2.0 Baseline Corpus** | **17,637** | Full v2.0 question set                                                            |
| New questions added      |    5,199   | Text / multimodal / medical / compliance, valid after deduplication               |
| Net increase             |    4,436   | Accounting for optimized deduplication and taxonomy adjustment                    |
| Existing questions       |   16,874   | Existing questions brought under the unified quality standard and full validation |
| **v3.0 Full Corpus**     | **22,073** | Final total of released evaluation questions                                      |

## Four Core Upgrades

### Upgrade 1: A Dual Leap in Scale and Quality 🏆

v3.0 is, first and foremost, a full-dimensional leap in the corpus itself—**upgraded on both scale and quality, standing as the world's largest professional insurance evaluation benchmark**.

- **Unmatched scale**: The full corpus reaches **22,073 questions**, a net increase of 4,436 (+25.2%) over v2.0's 17,637 and a cumulative 53.0% growth over v1.0's 14,430. It spans 5 primary categories, **58 secondary categories**, and 44 tertiary capability combinations—the largest question volume and the finest category granularity among publicly available insurance benchmarks.
- **Leap in quality**: Alongside expansion, four-level cross-review, full-corpus strict deduplication, regulatory full-text verification, complete capability/difficulty tagging, and full machine validation ensure "**growth without compromising quality**"—every question meets one unified high standard (see Upgrade 4).
- **Structural evolution**: Five structurally missing secondary categories were added, one category consolidated after merging, and actuarial categories relocated—refining the taxonomy while scaling it, for evaluation granularity that better reflects the insurance discipline and business reality.
- **Capability elevation**: Building on the text corpus, 1,740 multimodal questions and a systematic actuarial matrix were introduced for the first time, evolving the benchmark from "text-only knowledge evaluation" into an integrated system of "text + image-text + numerical reasoning" (see Upgrades 2 and 3).

### Upgrade 2: Systematic Multimodal Evaluation 🔥

v3.0 brings multimodal questions into CUFEInse as a systematic layer for the first time. Image-text items are not a new topic in insurance evaluation—peers already offer scattered image samples or demonstration items; the difference lies in scale and engineering. We organize 1,740 image-text questions under one triple specification, covering policies, policy clauses, health examination reports, and business charts, turning image-text grounding from a demonstration capability into a scoring layer that can be run at scale and compared across models.

- **Scale and structure**: **1,740 image-text questions** drawn from policies, clauses, health examination reports, business charts, and equity graphs, organized under the triple format (stem + image + query). A single material can seed multiple rounds of questioning, balancing evaluation depth with material reuse.
- **Scenario coverage**: Multimodal questions concentrate in five high-value scenarios—financial numerical computation (494), document and chart reading (471), insurance benefit calculation (294), claims handling (278), and claims decision reasoning (203)—refined into 7 tertiary capabilities including policy field reading, business chart reading, equity graph reading, statistics and indicator computation, benefit amount calculation, and claims decision scenarios.
- **Evaluation significance**: The suite moves from "pure-text knowledge QA" to compound evaluation of "image-text understanding + numerical extraction + business reasoning," identifying a model's real capability boundary in OCR, chart comprehension, and cross-modal alignment—closely mirroring how underwriters, claims adjusters, and document reviewers actually work.


### Upgrade 3: Systematic Strengthening of Actuarial and Numerical Reasoning 📊

Addressing the industry-reported pain point of "insufficient model computation and actuarial ability," v3.0 elevates actuarial and numerical questions into a dedicated capability pillar, upgrading from scattered items to a systematic matrix.

- **Volume leap**: The three actuarial/numerical secondary categories—Insurance Actuarial Science, Financial Numerical Computation, and Insurance Benefit Calculation—total **2,373 questions**. "Insurance Actuarial Science" grew from 349 in v2.0 to **507**, and was relocated wholesale into the "Insurance Rigor" dimension, underscoring its role as a core of rigor.
- **Structural depth**: New tertiary capabilities including "Actuarial Pricing and Reserves" and "Probability and Statistics" (70 and 441 questions respectively) cover the full workflow—actuarial pricing, reserve calculation, probability and statistics, coverage limits, and policy numerical computation; questions advanced from single-step arithmetic to multi-step logical reasoning.
- **Evaluation value**: Much harder to "guess right" via memorization or pattern matching, effectively detecting computational hallucinations, unit confusion, and logical errors in insurance scenarios, and providing high-signal evaluation for selecting actuarial and numerical-reasoning models.

### Upgrade 4: Advancing Specialization and Question Quality ✅

v3.0 performs specialized curation and multi-round validation across the entire corpus under the new evaluation direction, translating "growth in volume" into "upgrade in quality" and building a professional evaluation dataset with a higher signal-to-noise ratio and stronger discrimination.

- **Question structure curation**: Following the new direction, semantically similar, low-discrimination, and overly easy questions are removed so that items focus on high-value knowledge points from real business, increasing the evaluation information carried by each question;
- **Corpus-wide optimized deduplication**: Through full-corpus similarity scanning over **81,805 candidate pairs** and strict deduplication, duplicate items are removed while legitimate variants across contexts and images are preserved—balancing uniqueness with scenario completeness;
- **Unified quality standard**: **100%** corpus-wide coverage of `capability` (knowledge / reasoning / computation / reading) and `difficulty` (basic / intermediate / applied) labels, with unified conventions for question types, grading, image-text triples, and formatting, enabling "capability-sliced evaluation";
- **Regulatory provenance verification**: Regulatory questions are bound one-by-one to official full-text links and article citations, with key items verified against full texts from the National Financial Regulatory Administration and Gov.cn, ensuring correct articles, dates, and figures;
- **Multi-round cross-validation**: A closed loop of "author review → discipline expert cross-check → industry expert scenario validation → compliance expert audit → full machine validation" checks field consistency, answer validity, and format compliance for all 22,073 questions.

## Dataset Distribution

CUFEInse v3.0 contains **22,073 questions** across **5 primary categories, 58 secondary categories, and 44 tertiary capability combinations**, covering single-choice, multiple-choice, true/false, fill-in-the-blank, and open-ended questions, and incorporating image-text multimodal items for the first time.

### Primary Category Distribution

**Primary dimension comparison radar** — evolution of primary-category shares across three generations:

<p align="center">
  <img src="./docs/images/v3/category_compare_en.png" alt="Primary dimension comparison radar" style="width:75%; height: auto; border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

> As the radar shows, v3.0 shifts noticeably toward "Insurance Industry Understanding" (multimodal and claims scenarios) and "Insurance Rigor" (actuarial and numerical computation)—precisely matching the two main upgrade axes.

| Primary Category                 |       v1.0 |       v2.0 |   **v3.0** | v3.0 Share |
| :------------------------------- | ---------: | ---------: | ---------: | ---------: |
| Insurance Theory                 |      5,254 |      7,570 |  **7,076** |     32.06% |
| Insurance Industry Understanding |      4,448 |      4,876 |  **6,958** |     31.52% |
| Insurance Rigor                  |      1,316 |      1,633 |  **3,320** |     15.04% |
| Insurance Agent Applications     |      2,081 |      2,116 |  **2,638** |     11.95% |
| Insurance Safety and Compliance  |      1,331 |      1,442 |  **2,081** |      9.43% |
| **Total**                        | **14,430** | **17,637** | **22,073** |   **100%** |

> Structural note: v3.0 growth concentrates in "Insurance Industry Understanding" (+2,082, driven mainly by multimodal document/chart reading and claims calculation) and "Insurance Rigor" (+1,687, driven mainly by actuarial and numerical computation)—precisely matching the two upgrade pillars. The slight decline in theory is due to "Insurance Actuarial Science" moving into the rigor dimension, a structural adjustment rather than a removal.

### Key Changes in Core Secondary Categories

This iteration focuses on core disciplines and business scenarios; only the **TOP 10** secondary categories by new questions are shown:

<p align="center">
  <img src="./docs/images/v3/secondary_category_compare_en.png" alt="Key changes in core secondary categories radar" style="width:78%; height: auto; border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

### Question Type and Scoring Distribution

| Question Type     |  Count |  Share |
| :---------------- | -----: | -----: |
| Single choice     | 12,195 | 55.25% |
| True / false      |  2,959 | 13.41% |
| Fill in the blank |  2,778 | 12.59% |
| Open-ended QA     |  2,739 | 12.41% |
| Multiple choice   |  1,402 |  6.35% |

| Scoring Method |  Count |  Share | Description                                               |
| :------------- | -----: | -----: | :-------------------------------------------------------- |
| exact          | 19,564 | 88.63% | Objective questions, 0/1 exact scoring                    |
| llm_judge      |  2,476 | 11.22% | Subjective questions, multi-dimensional reasoning scoring |
| keypoint       |     33 |  0.15% | Key-point matching scoring                                |

### Capability and Difficulty Distribution

| Capability  | Count |  Share |     | Difficulty   | Count |  Share |
| :---------- | ----: | -----: | :-: | :----------- | ----: | -----: |
| Knowledge   | 9,309 | 42.17% |     | Basic        | 9,072 | 41.10% |
| Reasoning   | 5,795 | 26.25% |     | Intermediate | 9,216 | 41.75% |
| Computation | 3,497 | 15.84% |     | Applied      | 3,785 | 17.15% |
| Reading     | 3,472 | 15.73% |     |              |       |        |

> The "Reading" capability (3,472 questions) is a newly strengthened dimension following the v3.0 multimodal upgrade, forming a dual wing of insurance evaluation together with "Computation."

## Usage Guidelines and Scoring

### Data Format

Each CUFEInse v3.0 question uses a standardized field structure compatible with mainstream evaluation modes such as zero-shot and few-shot:

| Field                             | Description                                                                         |
| :-------------------------------- | :---------------------------------------------------------------------------------- |
| Query                             | Standardized evaluation prompt, stem, and options for direct zero-shot use          |
| Question                          | Core question only, no extra prompts; supports custom prompts and few-shot assembly |
| Options (option_A–E)              | Unified five-option A–E setup for actuarial and professional questions              |
| Answer                            | Standard answer jointly reviewed by discipline and industry experts                 |
| Grading                           | exact / llm_judge / keypoint, defining single-question scoring rules                |
| Capability / Difficulty           | Labels supporting capability-sliced evaluation                                      |
| Image fields (image\_*)           | Image identifier and path for multimodal questions (0 for text-only)                |
| Legal references (law_refs, etc.) | Official full-text sources and article citations for regulatory questions           |

Sample question (multimodal · document numerical reading):

```json
{
  "first_level": "Insurance Industry Understanding",
  "second_level": "Document and Chart Reading",
  "third_level": "Policy Field Reading",
  "type": "single_choice",
  "question": "According to the policy front page, what is the insurance period of this contract?",
  "image_id": "img_0237",
  "option_A": "10 years",
  "option_B": "20 years",
  "option_C": "30 years",
  "option_D": "Whole life",
  "answer": "B",
  "grading": "exact",
  "capability": "reading",
  "difficulty": "intermediate"
}
```

### Scoring Mechanism

v3.0 continues and refines the "**equal-weight dimensions, balanced subcategories**" strategy:

- **Equal-weight primary dimensions**: The 5 primary categories carry equal weight, each contributing **20%** of the overall score, preventing any single dimension from dominating;
- **Balanced secondary weighting**: All secondary categories within a primary dimension sum to 100%, allocated by knowledge granularity and business importance, preventing question-heavy categories from dominating dimension scores;
- **Single-question scoring**: Objective questions (single/multiple choice, true/false) use 0/1 exact scoring; subjective questions (open-ended, reasoning) use multi-dimensional reasoning scoring across accuracy, logical rigor, compliance, and scenario fit; multimodal questions additionally assess the accuracy of image-text information extraction and alignment.

## Open-Source Dataset and Versioning

CUFEInse adopts a "**public real-question dataset + licensed full-corpus evaluation**" scheme: real exam items are released at scale in a public repository, so anyone can clone the data and reproduce a run; the full corpus and its answers remain available through licensing, balancing open sharing with intellectual property protection and reducing the risk of the full dataset entering model training.

In the insurance vertical, CUFEInse is the only benchmark that continuously releases real exam items at this scale—runnable questions rather than demos, synthetic samples, or interface-only "nominal open source."

### Open-Source Dataset Design

- **Public samples by version**: v1.0 contains 1,532 questions, v2.0 contains 2,009, and v3.0 contains 300. The three directories contain 3,841 question records in total, counted by version.
- **v3.0 sample composition**: 240 questions come from the new v3.0 pool and cover multimodal reading, actuarial and numerical reasoning, and new compliance categories. The other 60 come from the existing question bank.
- **Complete types and fields**: single/multiple choice, true/false, fill-in-the-blank, open-ended, and multimodal questions, with standardized prompts supporting zero-shot / few-shot; fields match the full dataset (stem, options, answer, grading, capability/difficulty, image identifier, legal references).
- **Image-text pairing**: multimodal questions ship with image files and a question-to-image mapping manifest; the images are synthetic materials created for teaching demonstrations and contain no real customer information.
- **Versioned data**: The public samples are available in separate directories at `cufeinse/v1`, `cufeinse/v2`, and `cufeinse/v3`.
- **License**: Code under Apache-2.0, dataset content under CC BY 4.0, permitting non-commercial use, modification, and distribution with attribution to the CUFEInse team at Central University of Finance and Economics.

### Full-Corpus Evaluation Access

Universities, research institutions, insurers, and technology companies needing the full corpus may apply for authorization via the official email. Access is granted upon review by the CUFEInse team.

## Contact Us

CUFEInse is led by the School of Insurance and the China Institute of Actuarial Science at Central University of Finance and Economics. We champion co-creation with the entire industry and welcome universities, research institutions, insurers, technology companies, and experts to jointly build and iterate the benchmark.

For collaboration, full-corpus evaluation access, technical exchange, or more information about CUFEInse v3.0:

| Contact         | Link                                                                   |
| --------------- | ---------------------------------------------------------------------- |
| 📧 Email        | <cufeinse@cufe.edu.cn>                                                 |
| 🐙 GitHub       | [CUFEInse/CUFEInse](https://github.com/CUFEInse/CUFEInse)              |
| 🤗 Hugging Face | [CUFEInse/CUFEInse](https://huggingface.co/datasets/CUFEInse/CUFEInse) |

---

## Acknowledgments

We sincerely thank all faculty and students of the School of Insurance and China Institute of Actuarial Science at Central University of Finance and Economics, all insurance industry experts who contributed valuable insights, and the academic and industrial community for their recognition and support. We will continue to iterate and improve the benchmark, jointly advancing the safe, reliable, and efficient application of large language models in insurance.

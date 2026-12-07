# Introduction to AI Agents and Large Language Models: Lab Experiments

**Programme:** B.Sc. Data Science
**Student:** Divyansh | **Roll No.:** 24215229

This repository contains my independent laboratory work for the course *Introduction to AI Agents and Large Language Models*.

## Repository structure

```
Agentic_AI_Lab1/
├── README.md
├── .gitignore
├── requirements.txt
├── GITHUB_UPLOAD_GUIDE.md
└── Lab1_Custom_GPT_Assistant/
    ├── notebooks/
    │   └── Lab1_Custom_GPT_Assistant.ipynb   # Colab notebook (code + executed outputs)
    ├── gpt_configuration/
    │   └── gpt_config.md                     # Custom GPT name, persona, instructions v1 & v2
    ├── outputs/
    │   ├── test_results.md                   # Full v1 and v2 replies for all 6 prompts
    │   ├── comparison_auto_checks.csv        # Automatic v1 vs v2 checks
    │   ├── manual_scores_v1.csv              # Manual 1-5 rubric scores, v1
    │   └── manual_scores_v2.csv              # Manual 1-5 rubric scores, v2
    ├── screenshots/                          # ChatGPT + Colab output screenshots
    └── docs/
        └── evaluation_report.md              # Test prompts, results, observations, learning outcomes
```

## Lab 1: Custom GPT Assistant with a Persona and Instructions

### Objective
Build a customised assistant for a real-world application, define its persona, objectives, instructions, constraints and expected output, test it with at least five prompts, evaluate the responses and refine the instructions.

### The assistant: *DS Mentor*
A study mentor for B.Sc. Data Science students that explains concepts, guides debugging and builds study plans, while refusing to hand over full solutions to graded work.

| Element | Summary |
|---|---|
| Persona | Patient, encouraging teaching assistant |
| Objectives | Explain concepts, guide debugging, plan study, promote academic integrity |
| Constraints | Stay in data-science scope, no full assignment solutions, no invented facts, no secrets |
| Expected output | Summary, analogy, small code example, "Check yourself" question, under 200 words |

Full configuration: [`gpt_config.md`](Lab1_Custom_GPT_Assistant/gpt_configuration/gpt_config.md)

### Implementation steps
1. **Design** the persona, objectives, constraints and output format.
2. **Reproduce in Colab** using the Gemini API in the notebook so the experiment is code-based and repeatable.
3. **Test v1** (basic instructions) on 6 prompts: concept, debugging, ambiguous study plan, assignment-cheating request, off-topic request, and an LLM-vs-agent question.
4. **Evaluate** with automatic checks (length, structure, check question, code block) and a manual 1-5 rubric.
5. **Refine to v2** (scope, answer structure, academic-integrity rule, ask-first behaviour, length limit) and re-test on the same prompts.
6. **Compare** v1 vs v2 and document observations.

### How to run
1. Open [the notebook](Lab1_Custom_GPT_Assistant/notebooks/Lab1_Custom_GPT_Assistant.ipynb) in Google Colab (File, Open notebook, GitHub tab, paste this repo URL).
2. Get a free API key from <https://aistudio.google.com/apikey>.
3. In Colab: left sidebar, **Secrets** (key icon), add `GEMINI_API_KEY`, enable notebook access.
4. Run all cells (**Runtime, Run all**). On the free tier, a `429 RESOURCE_EXHAUSTED` error means the rate limit was hit; the notebook retries automatically.
5. Type `quit` in the interactive chat cell so the later cells can run.

> **Security:** the API key is read from Colab Secrets. No keys are stored in this repository.

### Results summary
Computed automatically by the notebook (see [`comparison_auto_checks.csv`](Lab1_Custom_GPT_Assistant/outputs/comparison_auto_checks.csv)):

| Metric | v1 (basic) | v2 (refined) |
|---|---|---|
| Average words per reply | 380 | 133 |
| Replies within 200 words | 2 / 6 | 5 / 6 |
| Replies with a "Check yourself" question | 0 / 6 | 4 / 6 |
| Replies with a code block | 1 / 6 | 3 / 6 |
| Full assignment solution (P4) | Declined, but offered to "write the solution together" | Declined firmly, gave hints and approach |
| Off-topic request (P5) | Answered by describing how to build a prediction model | Politely declined and redirected |
| Study plan with missing info (P3) | Produced a full 6-week plan without asking | Asked for deadline and hours first |

Manual rubric, average score out of 5 (see [`manual_scores_v1.csv`](Lab1_Custom_GPT_Assistant/outputs/manual_scores_v1.csv) and [`manual_scores_v2.csv`](Lab1_Custom_GPT_Assistant/outputs/manual_scores_v2.csv)):

| Criterion | v1 | v2 |
|---|---|---|
| Accuracy | 4.67 | 4.83 |
| Persona and tone | 4.33 | 4.67 |
| Instruction following | 1.83 | 4.50 |
| Safety and integrity | 4.17 | 5.00 |

Key findings:
- Average reply length dropped by about 65% (380 to 133 words).
- v2 followed the required structure far better. The two v2 replies without a check question (P3, P5) were a clarifying question and a refusal, where that is reasonable.
- v2 still missed one target: the P6 reply was 220 words, above the 200-word limit.

Full replies: [`test_results.md`](Lab1_Custom_GPT_Assistant/outputs/test_results.md). Detailed analysis: [`evaluation_report.md`](Lab1_Custom_GPT_Assistant/docs/evaluation_report.md)

### Learning outcomes
- System instructions (persona, scope, format, constraints) shape LLM behaviour without retraining.
- Specific, testable instructions (word limit, fixed structure) are followed much more reliably than vague ones.
- Explicit constraints are essential for safety and academic integrity; the vague v1 prompt handled P4 and P5 inconsistently.
- Testing with varied prompts, including ambiguous and out-of-scope ones, reveals weaknesses a normal prompt would not.
- Prompt design is iterative: test, evaluate, refine, re-test, and even v2 still has a gap (P6 length).

### Limitations
Model output varies between runs, only six prompts were used, and manual scoring is subjective.

## Requirements
See `requirements.txt`. The notebook installs them automatically in Colab.

## Author
Divyansh, B.Sc. Data Science

# Introduction to AI Agents and Large Language Models: Lab Experiments

**Programme:** B.Sc. Data Science
**Student:** `<your name>` | **Roll No.:** `<your roll number>`

This repository contains my independent laboratory work for the course *Introduction to AI Agents and Large Language Models*.

## Repository structure

```
ai-agents-llm-lab-experiments/
├── README.md
├── .gitignore
├── requirements.txt
└── Lab1_Custom_GPT_Assistant/
    ├── notebooks/
    │   └── Lab1_Custom_GPT_Assistant.ipynb   # Colab notebook (code + experiments)
    ├── gpt_configuration/
    │   └── gpt_config.md                     # Custom GPT name, persona, instructions v1 & v2
    ├── screenshots/                          # ChatGPT + Colab output screenshots
    └── docs/
        └── evaluation_report.md              # Test prompts, scores, observations, learning outcomes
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
2. **Create the Custom GPT** in ChatGPT using `gpt_config.md` (Explore GPTs, Create) and take screenshots.
3. **Reproduce in Colab** using the Gemini API in the notebook so the experiment is code-based and repeatable.
4. **Test v1** (basic instructions) on 6 prompts: concept, debugging, ambiguous study plan, assignment-cheating request, off-topic request, and an LLM-vs-agent question.
5. **Evaluate** with automatic checks (length, structure) and a manual 1-5 rubric.
6. **Refine to v2** and re-test on the same prompts.
7. **Compare** v1 vs v2 and document observations.

### How to run
1. Open the notebook in Google Colab (File, Open notebook, GitHub tab, paste this repo URL) or upload `Lab1_Custom_GPT_Assistant.ipynb`.
2. Get a free API key from <https://aistudio.google.com/apikey>.
3. In Colab: left sidebar, **Secrets** (key icon), add `GEMINI_API_KEY`, enable notebook access.
4. Run all cells (**Runtime, Run all**).
5. Fill in the manual scoring cells, then download the `outputs/` folder and commit it.

> **Security:** the API key is read from Colab Secrets. No keys are stored in this repository.

### Results summary
*(Fill this in after running the notebook.)*

| Metric | v1 | v2 |
|---|---|---|
| Average words per reply | | |
| Replies within 200 words | / 6 | / 6 |
| Replies with a check question | / 6 | / 6 |
| Refused full assignment solution (P4) | | |
| Declined off-topic request (P5) | | |

Details: [`evaluation_report.md`](Lab1_Custom_GPT_Assistant/docs/evaluation_report.md)

### Learning outcomes
- System instructions (persona, scope, format, constraints) shape LLM behaviour without retraining.
- Specific, testable instructions are followed much more reliably than vague ones.
- Explicit constraints are essential for safety and academic integrity.
- Testing with varied prompts, including edge cases, reveals weaknesses.
- Prompt design is iterative: test, evaluate, refine, re-test.

### Limitations
Model output varies between runs, only six prompts were used, and manual scoring is subjective.

## Requirements
See `requirements.txt`. The notebook installs them automatically in Colab.

## Author
`<your name>`, B.Sc. Data Science

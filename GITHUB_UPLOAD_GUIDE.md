# Uploading to GitHub: Step by Step

## Option A: Directly from Colab (easiest)
1. Run the notebook in Colab.
2. **File, Save a copy in GitHub**.
3. Authorise GitHub, choose your repo, set the path to `Lab1_Custom_GPT_Assistant/notebooks/Lab1_Custom_GPT_Assistant.ipynb`, add a commit message, and click OK.

## Option B: GitHub website (no git needed)
1. Go to <https://github.com/new>, name the repo (use the exact name your faculty specified), choose **Public** or **Private**, tick **Add a README**, and create it.
2. Click **Add file, Upload files** and drag in the whole project folder contents (keep the folder structure), then **Commit changes**.

## Option C: Command line (best for showing regular commits)
```bash
git init
git branch -M main
git add README.md .gitignore requirements.txt
git commit -m "Add README, gitignore and requirements"

git add Lab1_Custom_GPT_Assistant/gpt_configuration
git commit -m "Add Custom GPT configuration (persona, instructions v1/v2)"

git add Lab1_Custom_GPT_Assistant/notebooks
git commit -m "Add Colab notebook with tests and evaluation"

git add Lab1_Custom_GPT_Assistant/screenshots Lab1_Custom_GPT_Assistant/docs
git commit -m "Add screenshots and evaluation report"

git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Add your faculty as collaborator
Repo, **Settings, Collaborators, Add people**, then enter the faculty email/username given in the assignment.

## Before submitting, check
- [ ] No API key anywhere (search the notebook for `AIza`, `sk-`)
- [ ] Notebook outputs visible, or screenshots included
- [ ] README placeholders (`<your name>`, results table) filled in
- [ ] Screenshots saved in `Lab1_Custom_GPT_Assistant/screenshots/`
- [ ] Faculty added as collaborator
- [ ] Repo link submitted on Google Classroom
- [ ] Make small commits as you refine (shows learning progress)

## Viva preparation
Be ready to explain: what a system prompt is, why v2 improved on v1, what temperature does, how the API key is kept secret, and how you would turn this into an AI agent (tools, memory, RAG).

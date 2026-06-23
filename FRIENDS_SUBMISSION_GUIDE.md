# BITS Graded Assignment - GitHub Submission Guide

I have created a clean starter repository structure for the assignment. Use this as a template, then run the commands yourself and add your own command outputs and screenshots.

## 1. Clone The Starter Repository

```bash
git clone https://github.com/SAICHAITU2012/Bits-Term-4-Project.git
cd Bits-Term-4-Project
```

## 2. Run The Commands

Run these scripts in your own Linux lab terminal:

```bash
bash scripts/run_question1.sh
bash scripts/run_question2.sh
bash scripts/run_question3.sh
bash scripts/run_question4.sh
bash scripts/run_question5.sh
```

The scripts will create command output files inside each question folder.

## 3. Complete The Reports

Open and complete these files using your own command outputs:

```text
Question1/Environment_Report.txt
Question2/Project_Workspace_Report.txt
Question3/Link_Analysis_Report.txt
Question4/IO_Investigation_Report.txt
Question5/Storage_Assessment_Report.txt
```

For Question 5, open the report using `vi`:

```bash
vi Question5/Storage_Assessment_Report.txt
```

## 4. Add Screenshots

Add screenshots of your terminal command outputs into:

```text
Question1/Screenshots/
Question2/Screenshots/
Question3/Screenshots/
Question4/Screenshots/
Question5/Screenshots/
```

## 5. Create Your Own Public GitHub Repository

Create a new public repository from your own GitHub account.

## 6. Remove Old Remote

```bash
git remote remove origin
```

## 7. Connect Your Own Repository

```bash
git remote add origin YOUR_NEW_GITHUB_REPO_LINK
```

Example:

```bash
git remote add origin https://github.com/YourUsername/YourRepoName.git
```

## 8. Commit And Push

```bash
git add .
git commit -m "Complete BITS graded assignment"
git branch -M main
git push -u origin main
```

## BITS Requirements

- Repository must be public.
- Repository must contain 5 folders, one for each question.
- Include commands executed.
- Include outputs.
- Include screenshots.
- Include files created during the lab.
- Include 1-2 line explanations after every command/output.

## Final Step

Submit your own public GitHub repository URL in the BITS assignment portal.


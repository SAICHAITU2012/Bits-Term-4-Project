# BITS Lab Repository Setup Guide

This repository is a starter kit for the Modules 1-4 Linux CLI graded lab. It already has the required five-question folder layout, but it does not contain final answers. You need to run the commands yourself and fill in your own outputs, screenshots, and observations.

## A. Get The Template

```bash
git clone https://github.com/SAICHAITU2012/Bits-Term-4-Project.git
cd Bits-Term-4-Project
```

## B. Execute The Lab Scripts

Run these one by one in your Linux lab terminal:

```bash
bash scripts/run_question1.sh
bash scripts/run_question2.sh
bash scripts/run_question3.sh
bash scripts/run_question4.sh
bash scripts/run_question5.sh
```

Each script creates a `terminal_log.txt` file in the matching question folder.

## C. Fill The Question Files

For each question:

1. Open `Commands_And_Observations.md`.
2. Paste your command output from `terminal_log.txt`.
3. Write a short observation after every command.
4. Complete the required report file.
5. Add terminal screenshots in the `Screenshots` folder.

For Question 5, edit the report with `vi`:

```bash
vi Question5/Storage_Assessment_Report.txt
```

## D. Push To Your Own GitHub Repo

Create a new public GitHub repository from your own account. Then connect and push:

```bash
git remote remove origin
git remote add origin YOUR_NEW_PUBLIC_REPO_URL
git add .
git commit -m "Complete Linux CLI graded lab"
git branch -M main
git push -u origin main
```

## E. Submit

Submit your own public GitHub repository link in the BITS portal.

## Checklist

- Five folders are present: `Question1` to `Question5`.
- Commands executed are documented.
- Outputs are included.
- Screenshots are added.
- Created files are present.
- Each command has a 1-2 line explanation.
- Repository visibility is public.


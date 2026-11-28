# AI Loan Eligibility Checker

An educational, browser-based loan and personal finance project built with HTML, CSS, and JavaScript. It helps users explore an estimated EMI, debt-to-income (DTI) ratio, sample credit guidance, and general financial tips.

> **Important:** This is a student demo, not a bank or lending service. It does not approve or reject real loan applications and does not provide financial advice. Its thresholds are simplified examples and may not match any lender's rules. Do not enter real personal or financial information.

## Project links

- **Live demo:** https://dragonqueen-code.github.io/ai-loan-eligibility-checker/
- **Source code:** https://github.com/dragonqueen-code/ai-loan-eligibility-checker
- **Demo video:** Add your public demo video link here after uploading it.

## Features

1. **Loan estimate:** Takes age, monthly net income, existing monthly EMIs, requested loan amount, annual interest rate, and tenure. It estimates the EMI and DTI ratio. The displayed 35% and 50% bands are demo guidelines only.
2. **Credit score guide:** Uses a selected sample score and repayment history to show general guidance. It is not a credit bureau check or a lender assessment.
3. **EMI calculator:** Shows estimated monthly EMI, total interest, and total repayment for the supplied amount, annual rate, and tenure.
4. **General financial tips:** Shows one of a few preset tips based on keywords in the question. **This feature is not connected to an AI service**, despite “AI” in the project name.
5. **Responsive interface:** Layout adapts to desktop and mobile screens.

## Run the project

No installation or API key is needed.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Try each of the four sections with sample values.

The live version is hosted using GitHub Pages. To publish updates, push the changed files to the repository's configured GitHub Pages branch/source and wait for the Pages deployment to finish.

## How the estimate works

The app calculates EMI with the standard reducing-balance formula:

```text
monthly rate = annual interest rate / 12 / 100
number of payments = tenure in years × 12
EMI = principal × monthly rate × (1 + monthly rate)^payments
     / ((1 + monthly rate)^payments - 1)
DTI = (existing monthly EMIs + estimated new EMI) / monthly net income × 100

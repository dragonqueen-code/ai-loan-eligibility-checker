AI Loan Eligibility Checker
An educational, browser-based loan and personal finance project built with HTML, CSS, and JavaScript. It helps users explore an estimated EMI, debt-to-income (DTI) ratio, sample credit guidance, and general financial tips.
Important: This is a student demo, not a bank or lending service. It does not approve or reject real loan applications and does not provide financial advice. Its thresholds are simplified examples and may not match any lender's rules. Use sample data only.

Project Links
- Live Demo: https://dragonqueen-code.github.io/ai-loan-eligibility-checker/
- Source Code: https://github.com/dragonqueen-code/ai-loan-eligibility-checker
- Demo Video: https://drive.google.com/file/d/1DeT8Lg_vO_MsUWDM7BEYX60-ja17FoAe/view?usp=drivesdk
Features
1. Loan Eligibility Estimate: Uses age, monthly income, existing EMIs, requested loan amount, annual interest rate, and tenure to estimate the EMI and DTI ratio. The 35% and 50% bands are simplified demo guidelines.
2. Credit Score Guide: Shows general guidance based on a sample credit score and repayment history. It does not check a credit bureau or predict a lender's decision.
3. EMI Calculator: Estimates the monthly EMI, total interest, and total repayment based on the loan amount, annual interest rate, and tenure.
4. General Financial Tips: Displays preset tips based on keywords in the question. This feature is not connected to an AI service.
5. Responsive Interface: The layout adapts to desktop and mobile screens.
Technologies Used
- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Pages
Run the Project
No installation or API key is needed.
1. Download or clone this repository.
2. Open index.html in a modern web browser.
3. Try each of the four sections using sample values.
How the Estimate Works
The app uses the standard reducing-balance EMI formula:
Monthly interest rate = Annual interest rate / 12 / 100
Number of payments = Loan tenure in years × 12

EMI = Principal × Monthly interest rate × (1 + Monthly interest rate)^Number of payments
     / ((1 + Monthly interest rate)^Number of payments - 1)

DTI = (Existing monthly EMIs + Estimated new EMI) / Monthly net income × 100
Actual loan eligibility depends on each lender's policies and other factors. The app's results are estimates for learning purposes only.
Example Walkthrough
For the loan estimate, enter:
- Age: 26
- Monthly net income: 50000
- Existing monthly EMIs: 0
- Requested loan amount: 500000
- Annual interest rate: 9
- Loan tenure: 5 years
Select Calculate Estimate to see the estimated EMI and DTI result.

For the credit guide, compare a score of 780 with “No missed payments” against a lower score and “Frequent late payments or past default.”

For the EMI calculator, change the sample amount, interest rate, or tenure and select Calculate EMI.

For General Financial Tips, enter a question containing words such as “credit,” “score,” or “debt,” then select Show General Tips.
Project Files
ai-loan-eligibility-checker/
├── index.html   # Page structure, forms, and labels
├── style.css    # Styling and responsive layout
├── script.js    # EMI, DTI, sample guidance, and preset tips
└── README.md    # Project overview and usage guide
Privacy and Limitations
- Calculations run in the browser. This project has no database or server-side storage.
- Use sample data only. Do not enter real personal or financial information.
- Results are simplified educational examples, not financial advice or real credit, loan, or lending decisions.
- The “General Financial Tips” feature selects from preset tips using a few keywords. It does not understand arbitrary questions or call an AI model.
Author
Vedangi Shinde
Student project for the BFSI domain.

        
10:55 PM

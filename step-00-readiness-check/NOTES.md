# Step 00 readiness check: my results

Recorded on 2026-12-05. This file holds the results of the seven checks in step-00-readiness-check/README.md, plus my route.

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Passed. Both Claude Desktop and ChatGPT Desktop returned the correct answer. | Tested both desktop apps with access to my project. Inspected copperleaf/customers.csv and verified that both correctly identified the four customers with credit limits above 10,000: C001 Harbourline Hotels Group (25,000), C019 Westgate College Catering (15,000), C008 Northfield Canteen Services (12,000) and C027 Lakeview Conference Centre (12,000). No additional reading from the recommended app guides was needed. |
| 2. Files, folders and zip files | Passed | Practised compressing and extracting the four emails in copperleaf/emails using WinRAR, then manually checked the extracted files. No additional reading from the recommended book sections was needed. |
| 3. Keeping your work with GitHub Desktop | Passed. Adapted workflow: Git CLI instead of GitHub Desktop. | Practised repository synchronization using Git CLI. No specific reading from the recommended Appendix sections recorded. Committed NOTES.md, created the step-00-done tag, pushed the commit and tag to my fork, and verified both on my fork's GitHub page. |
| 4. Reading Markdown | Passed | Read copperleaf/policies/credit-and-collections-policy.md and correctly answered all three questions: Section 9 covers bank-detail changes; the reminder table in Section 5 has 5 data rows; and ## starts a second-level heading. No additional reading from the recommended Markdown lessons was needed. |
| 5. Spreadsheets | Passed | Practised working with copperleaf/invoices.csv in Excel. Identified disputed invoice INV-4199 (1,084.06) and calculated C001's open invoices total of 10,211.79. No additional reading from the recommended book sections was needed. |
| 6. Keeping data safe | Passed | Worked through all three data-safety scenarios and correctly identified how to handle personal customer data, confidential bank statements and suspicious instructions to change bank details. No specific reading from the recommended sections recorded. |
| 7. Working in a Claude project | Passed. | Claude Desktop accessed my local repository, read AGENTS.md, inspected the copperleaf folder and reported the project instructions. My GitHub fork is in Project Knowledge. Claude also demonstrated the plan-first and ask-before-writing behaviour. I reviewed the NOTES.md, committed, tagged and pished it in GitHub myself.  |
| 8. Route chosen | Recorded | Read the root README.md section “What it costs: two routes”. My route is an adapted Desktop-first, API-backed workflow, outside the two published routes. I use Claude Desktop authenticated with an Anthropic API key through a custom gateway router, without a Claude Pro subscription. Projects, scheduled tasks, connectors, skills and cloud sessions are available and working in this setup; they are not simulated. My second app is ChatGPT Desktop with free account. I use Git CLI and GitHub CLI myself. |

## Reflection

**- What I learned:** I learned how to use Claude Desktop and ChatGPT Desktop with my project files, verify AI-generated answers against the original data, work with CSV files and Markdown, and handle confidential information safely. I also learned how to build and configure a desktop-first AI working environment, including setting up a custom Claude router for API-backed model access such as Claude/Anthropic and Deepseek and working with API automation scripts.

**- What was difficult and how I handled it:** Configuring the router, handling API connections, and getting different tools and automation scripts to work together required troubleshooting. I overcame these challenges by experimenting, testing each component, and resolving issues step by step.

**- What I plan to learn next:** I want to improve my API integration and automation skills, become more confident in building AI-assisted workflows, and learn how to use AI tools to perform practical tasks reliably while keeping control over their actions and changes.

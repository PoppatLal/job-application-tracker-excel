Excel Job Application Tracker & Career Decision Support System
==============================================================

An Excel-based job search management system designed to help job seekers organise applications, monitor recruitment progress, identify skill gaps and compare job offers.

The workbook combines application tracking, automated follow-up monitoring, dashboard reporting and weighted decision analysis in one place.
<img width="1841" height="745" alt="image" src="https://github.com/user-attachments/assets/ac40a255-eb7d-4845-b796-c3f5595486a3" />

Overview
--------

Managing multiple job applications can become difficult when application details, recruiter interactions, interview stages and follow-up dates are scattered across different files or notes.

This project aims to provide a structured solution through an Excel workbook that brings these activities together.

The system also includes tools for analysing frequently requested job skills and comparing employment offers based on financial and personal preferences.

Features
--------

### 1\. Application Tracking

-   Track up to 500 job applications.

-   Record company names, job roles, application channels and resume versions.

-   Monitor application dates, last activity dates and recruitment stages.

-   Store job URLs, recruiter contact details, required skills and notes.

-   Automatically calculate application IDs, elapsed days and follow-up status.

-   Identify applications that require follow-up.

### 2\. Interactive Dashboard

-   Monitor total applications and active pipeline.

-   Track response, interview, offer and ghosting rates.

-   Visualise the application conversion funnel.

-   Analyse response rates across application channels.

-   Compare performance across resume versions.

-   View applications with overdue follow-ups.

-   Identify the top five skill gaps.

### 3\. Skill Gap Analyzer

-   Record skills relevant to target job roles.

-   Track current proficiency/readiness on a 1–5 scale.

-   Automatically count how frequently skills appear in recorded job applications.

-   Calculate skill priority based on job-description frequency and current readiness.

-   Rank skills and highlight the top five areas to focus on.

### 4\. Job Offer Comparator

-   Compare up to four job offers simultaneously.

-   Evaluate base salary, variable compensation, sign-on bonuses/equity and benefits.

-   Calculate first-year and recurring annual compensation.

-   Account for working hours and commute time.

-   Calculate effective hourly compensation.

-   Include subjective ratings for culture, growth and stability.

-   Apply customisable weights to generate a weighted decision score.

-   Identify the highest-scoring offer based on the selected criteria.

### 5\. Customisation

-   Customise application channels.

-   Maintain resume-version options.

-   Adjust follow-up target days for application stages.

-   Modify offer-comparison weights according to personal priorities.

Workbook Structure
------------------

The workbook contains seven worksheets:

| Worksheet | Purpose |
| --- | --- |
| `Quick Start` | Introduces the workbook and explains the recommended workflow. |
| `Dashboard` | Displays application metrics, conversion rates, charts, overdue follow-ups and skill gaps. |
| `Application_Log` | Stores application details and automatically calculates follow-up information. |
| `Skill_Gap_Analyzer` | Analyses required skills and prioritises learning areas. |
| `Offer_Comparator` | Compares up to four offers using compensation, working conditions and weighted preferences. |
| `Setup` | Stores customisable application channels, resume versions and follow-up rules. |
| `Guides` | Contains detailed worksheet instructions. |

How to Use
----------

1.  **Configure the workbook:** Open the `Setup` worksheet and customise application channels, resume versions and follow-up target days.

2.  **Record applications:** Enter application details in `Application_Log`. Use the available dropdowns and update the application stage and last activity date as the process progresses.

3.  **Monitor progress:** Use the `Dashboard` to review application activity, conversion metrics, channel performance and follow-up requirements.

4.  **Analyse skill gaps:** Enter relevant skills and readiness ratings in `Skill_Gap_Analyzer`. Record required skills in application entries, separating multiple skills with commas.

5.  **Compare offers:** Enter up to four offers in `Offer_Comparator`, adjust the weights to reflect personal priorities and review the resulting scores.

Refer to the `Quick Start` and `Guides` worksheets for additional instructions.

Calculation & Decision Logic
----------------------------

Some of the main calculations implemented in the workbook include:

-   **Follow-up monitoring:** Calculates days since the last activity date, using the application date when no last activity date has been entered. Compares elapsed days against the configured follow-up target.

-   **Application metrics:** Calculates response, interview, offer and ghosting rates from recorded application stages.

-   **Skill priority:** Combines the frequency of a skill across recorded job applications with the difference between maximum readiness (5) and the user's current readiness rating.

-   **Effective hourly compensation:** Calculates recurring annual compensation relative to weekly working and commuting hours.

-   **Weighted offer comparison:** Normalises financial and working-condition metrics, incorporates subjective ratings and applies user-defined weights to calculate a comparative score.

The offer-comparison model is intended as a decision-support aid. Its scores depend on the selected weights, entered information and available offer details; they should not be treated as objective measures of job quality.

Repository Contents
-------------------

| File | Description |
| --- | --- |
| `Job_tracker_blank.xlsx` | Blank workbook intended for personal use. |
| `Job_tracker_sample.xlsx` | Demonstration workbook containing example entries. |

The sample workbook illustrates how application records, dashboard metrics, skill analysis and offer comparisons work together.

Testing
-------

The workbook was manually tested using structured test scenarios covering:

-   Initial workbook state and dashboard behaviour.

-   Application entry and stage updates.

-   Automated follow-up calculations.

-   Dashboard metrics and conversion calculations.

-   Channel and resume-version comparisons.

-   Skill frequency, priority calculations and ranking.

-   Weighted offer comparisons.

-   Customisation and edge cases, including application-log capacity.

The testing process focused on checking formula behaviour, expected outputs and the interaction between worksheets.

Compatibility
-------------

Designed and tested primarily for **Microsoft Excel**.

Compatibility with Google Sheets and LibreOffice has not been guaranteed. Differences in formula handling, charts, formatting and interactive elements may affect the workbook's appearance or behaviour in other spreadsheet applications.

Limitations
-----------

-   Dashboard metrics depend on accurate and consistently updated application records.

-   Skill-gap results depend on the skills entered for each job application and the user's self-assessed readiness ratings.

-   Offer-comparison scores depend on the weights and values supplied by the user.

-   The workbook provides tracking and decision-support functionality; it does not predict hiring outcomes or determine which job offer is objectively best.

Screenshots
-----------

### Dashboard

<img width="1841" height="745" alt="image" src="https://github.com/user-attachments/assets/ac40a255-eb7d-4845-b796-c3f5595486a3" />


### Application Log

<img width="1841" height="745" alt="image" src="https://github.com/user-attachments/assets/32f287aa-18fe-4b6f-8f69-b0b7b6ae72dc" />

### Skill Gap Analyzer

<img width="1841" height="745" alt="image" src="https://github.com/user-attachments/assets/55181f38-fc1d-49a1-8838-38f3154e3b47" />

### Offer Comparator

<img width="1841" height="745" alt="image" src="https://github.com/user-attachments/assets/a097bfca-5524-4a0c-ad57-b84898eec280" />

Project Background
------------------

This project was developed as an independent exercise to strengthen practical Microsoft Excel skills and explore how spreadsheet automation, dashboard reporting and decision-support models can be combined into a usable tool.

**If you find an issue or have suggestions for improving the workbook, feel free to open a GitHub issue.**

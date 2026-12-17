# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.




# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The aim of the anonymized survey will be to gather the reasons for high employee turnover across different departments for entry level and lower level positions. I will attempt to survey former employees by email at the cost of low response rates (convenience sampling), as current employees may not trust the survey to be truly anonymous, or may not be employees whose complaints will result in turnover. The aim is to present these results to management- and director-level employees across the company, to advise which areas of company structure or work culture need improvement.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: all entry-level and lower-level employees who have left the company within the last 1 year
Sampling frame: above-mentioned former employees whose personal emails are listed in HR records
Sampling units: former employees
Observational units: former employees
```

Your 5-10 question survey:
```
The following survey seeks to identify the reasons behind recent turnover rates at Company. Your responses will remain anonymous, and will be presented in aggregate to ensure individual privacy.

1. From very dissatisfied to very satisfied, how would you characterize your time employed at Company (multiple choice question)
[]very dissatisfied, []dissatisfied, []neutral, []satisfied, []very satisfied

2. From very unlikely to very likely, would you apply for an open position in your former department at Company (multiple choice question)
[]very unlikely, []unlikely, []neutral, []likely, []very likely

3. From very unlikely to very likely, would you apply for an open position in another department at Company (multiple choice question)
[]very  unlikely, [] unlikely, [] neutral, [] likely, [] very likely

4. From the following options, select up to 3 in any order that lead to you leaving your role at Company (multiple choice)
[]compensation
[]benefits
[]working hours
[]work technical difficulty
[]work culture
[]found better role
[]management conflict
[]coworker conflict
[]in-office work requirements
[]lack of professional development opportunities
[]lack of challenge
[]other

5. (OPTIONAL RESPONSE) If you selected "other" and are willing to share, indicate the reason in the space provided.

6. (OPTIONAL RESPONSE) If you have any comments about the circumstances of your departure from Company, please respond in the space provided. We are seeking to understand how conditions can be improved for current and future employees at Company, so any comment is welcome.

7. write your question here... (optional)
8. write your question here... (optional)
9. write your question here... (optional)
10. write your question here... (optional)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: survey with cross-sectional design. Specifically, stratified probability sampling, with stratification on province/census metropolitan area. A two-stage sampling is conducted, with PSUs being grouped phone numbers, and SSUs being individual people.
2. Sample size: 50,000 units were selected, 40,000 invitation letters for the survey distributed. Expected 24,000 responses.
3. Target population: all people aged 15+ living in the provinces of Canada, excluding full-time residents of institutions.
4. Sampling frame: combined landline and cellphone numbers from Census and administrative sources. Sampling units are groups of one or several phone numbers associated with one address
5. Survey mode(s): electronic questionnaire  
6. Timeline: 2018-09-04 to 2018-12-28
7. Response rate: 41.9%
8. Weights: i) the number of people represented by one person's response (WGHT_PER) ii)bootstrap weights for variance estimation iii) weights for certain characteristics (ex: age-sex groups).
9. Data processing: manual and automatic edits (family, consistency, and flow edits). Quality evaluation included analysis of change over time, estimate verification through cross-tabulation, and confrontation with other similar data sources.
10. Cleaning, imputation, etc: all imputations were made using donor records selected through a score function; it was carried out in 9 steps, imputing personal and family income, formal volunteering varibles, informal volunteering variables, and imputing variables in donation file and solicitation methods. Personal income data was not surveyed, but derived from tax data.
11. Sources of error: sampling error was estimated using bootstrapped weights, significant to 95% confidence level. Other errors noted include non-response error, coverage error (imperfect coverage, ex: households without telephones)
12. Limitations, known biases, etc: biases are stated as expected to be small; the questionnaire is stated to be well-tested with a proven methodology.
13. Link to documentation and any additional sources used https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234 
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 13 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

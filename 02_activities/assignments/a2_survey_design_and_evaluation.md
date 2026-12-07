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

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s)
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design:

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The survey measures why employees in entry- and lower-level positions are leaving the
company and which changes would most improve their satisfaction. It asks current
employees about the main drivers of turnover (pay, workload, manager support, career
growth and flexibility) and about their intention to stay. Human Resources will use the
results to decide which drivers to act on first, and in which departments.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
TARGET POPULATION
All current employees of the company in entry- and lower-level positions (for example,
job levels 1 to 3 in the HR job structure), in every department, full-time and
part-time. Mid- and senior-level employees are included as a smaller comparison group,
so that HR can see which problems are specific to the lower levels.

SAMPLING FRAME
The active employee list in the company's HR information system, extracted on one fixed
date. Each record holds an employee ID, work email, department, job level and hire date.
Contractors, interns and employees on long-term leave are removed. The frame cannot
include people who have already left, so it under-covers the group most affected by
turnover. I would address this by reading the survey results together with exit
interview data, and I would report it as a limitation.

SAMPLING UNITS
The individual employee (one record in the frame). Sampling happens in one stage, so
there are no clusters such as teams or offices.

OBSERVATIONAL UNITS
The individual employee. Each respondent answers about their own experience, so the
sampling unit and the observational unit are the same.

SAMPLING STRATEGY
Stratified random sampling with disproportionate allocation.
- Strata: department (for example Engineering, Product, Sales, Customer Support,
  Operations, Corporate) crossed with level band (entry, lower, mid/senior).
- Selection: within each stratum, a simple random sample without replacement, drawn from
  the frame with a random number generator and a recorded seed so the draw can be
  reproduced.
- Allocation: entry and lower-level strata are sampled at a higher rate than mid/senior
  strata. Each stratum gets at least 30 invitations; a stratum with fewer than 50
  employees is surveyed in full.
- Size (assumed company of about 6,000 employees): invite about 1,500. With an expected
  response rate of 50%, this gives about 750 completed surveys, enough for a margin of
  error of about 4 percentage points overall at 95% confidence, and usable estimates for
  each department and level band.
- Weights: each response is weighted by the number of employees in its stratum divided
  by the number of respondents in that stratum, so company-wide results are not
  distorted by the oversampling or by different response rates.

WHY THIS STRATEGY FITS THE PURPOSE
- The company needs to know why turnover is high "across many departments" and at
  specific levels. Stratifying by department and level guarantees enough respondents in
  every group to compare them. A simple random sample could leave small departments with
  too few responses.
- Oversampling entry and lower levels puts the most precision where the turnover problem
  is.
- Employees in the same department and level tend to have similar pay and working
  conditions, so stratifying on these gives more precise estimates than a simple random
  sample of the same size.
- A random sample from the full employee list avoids the self-selection bias of an open
  survey link, where the most unhappy or the most engaged people are more likely to
  answer.
- A sample is preferred to surveying everyone because it reduces survey fatigue and lets
  HR put its effort into reminders and follow-up, which raises the response rate and
  reduces non-response bias.

DELIVERY
Anonymous online questionnaire sent to the work email, open for two weeks with two
reminders, about 5 minutes to complete. Department and level band are attached to the
survey link from the frame, so respondents are not asked for them. Results are reported
only for groups of 10 or more respondents, which protects confidentiality and encourages
honest answers about managers and intention to leave.
```

Your 5-10 question survey:
```
1. How long have you worked at this company?
   ( ) Less than 6 months  ( ) 6 to 12 months  ( ) 1 to 2 years  ( ) 3 to 5 years
   ( ) More than 5 years

2. Overall, how satisfied are you with your job?
   ( ) Very dissatisfied  ( ) Dissatisfied  ( ) Neither satisfied nor dissatisfied
   ( ) Satisfied  ( ) Very satisfied

3. How satisfied are you with each of the following? (Same five-point scale as question
   2, plus "Not applicable")
   a. Your base pay
   b. Your benefits
   c. Your workload
   d. Flexibility in where and when you work
   e. Support from your direct manager
   f. Opportunities to learn new skills
   g. Opportunities for promotion
   h. Recognition for your work

4. In the past 3 months, how often did you have more work than you could complete in
   your regular working hours?
   ( ) Never  ( ) Rarely  ( ) Sometimes  ( ) Often  ( ) Always

5. How much do you agree or disagree: "My direct manager gives me feedback that helps me
   do my job better."
   ( ) Strongly disagree  ( ) Disagree  ( ) Neither agree nor disagree  ( ) Agree
   ( ) Strongly agree

6. How much do you agree or disagree: "I can see a clear path to advance my career at
   this company."
   ( ) Strongly disagree  ( ) Disagree  ( ) Neither agree nor disagree  ( ) Agree
   ( ) Strongly agree

7. How likely is it that you will still be working at this company 12 months from now?
   ( ) Very unlikely  ( ) Unlikely  ( ) Not sure  ( ) Likely  ( ) Very likely

8. In the past 6 months, have you looked for a job outside this company?
   ( ) Yes  ( ) No  ( ) Prefer not to say

9. If you decided to leave this company, what would be the main reason? (Select one)
   ( ) Pay or benefits
   ( ) Lack of career growth
   ( ) Workload or burnout
   ( ) Relationship with my manager
   ( ) Company culture
   ( ) Lack of flexibility in where or when I work
   ( ) The work itself does not interest me
   ( ) Personal reasons not related to work
   ( ) Other (please specify): ________

10. What is the one change that would most improve your experience of working here?
    (Open text)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
Survey: General Social Survey - Giving, Volunteering and Participating (GSS GVP), 2018,
Cycle 33. Statistics Canada, survey number 4430.

1. SAMPLE TYPE
A probability sample from a cross-sectional survey, with a stratified two-stage design.
- Stratification: by province and census metropolitan area (CMA), 27 strata in total.
- Stage 1: households, represented by groups of telephone numbers, are selected within
  each stratum.
- Stage 2: one person aged 15 or older is selected at random in each household. Answers
  by another person on their behalf (proxy responses) are not allowed.
- "Rejective sampling": volunteers receive the long interview; non-volunteers are
  randomly split between a long and a short interview.

2. SAMPLE SIZE
- Field sample: about 50,000 units.
- About 40,000 invitation letters were sent for the electronic questionnaire.
- About 24,000 completed questionnaires were expected.
- Final number of respondents: 16,149.

3. TARGET POPULATION
Persons aged 15 and older living in private households in the ten provinces of Canada.
Excluded: residents of Yukon, the Northwest Territories and Nunavut, and full-time
residents of institutions (living there more than six months).

4. SAMPLING FRAME
A frame that combines landline and cellular telephone numbers from the Census and from
administrative sources with Statistics Canada's dwelling frame. Telephone numbers are
grouped so that one group represents one household.

5. SURVEY MODE(S)
- Self-completed electronic questionnaire (online), offered for the first time in this
  cycle. Invitations were sent by letter.
- Computer-assisted telephone interviewing (CATI).
- Offered in English or French. Average completion time is estimated at 44 minutes.
- Survey answers were also linked to tax records (T1, T1FF and T4) for income
  information. Respondents were told about the linkage and could object.

6. TIMELINE
- Data collection: September 4, 2018 to December 28, 2018.
- Reference period: the 12 months before the interview date.
- Frequency: every five years. The previous GSS GVP was 2013 (Cycle 27).
- Public use microdata file and data tables released: January 26, 2021.

7. RESPONSE RATE
The overall response rate is 41.9%.

8. WEIGHTS
- Each respondent has a person-level weight (variable WGHT_PER) that represents the
  number of people in the target population the respondent stands for.
- The weight of non-volunteers who were kept for the long interview is multiplied by an
  adjustment factor, to account for the rejective sampling.
- Weights are adjusted for non-response. For 2018, administrative data on income and
  household composition were used to model non-response.
- Weights are adjusted so that the income distribution matches the 2017 Canadian Income
  Survey, by province.
- Weights are calibrated to independent population estimates by age-sex group and
  province, for each month of collection.
- Bootstrap weights are provided to estimate variance in a way that respects the sample
  design.

9. DATA PROCESSING
- Edits were built into the CATI application: checks on questionnaire flow and on
  out-of-range values.
- Head office repeated these checks and added more detailed ones: family, consistency
  and flow edits.
- Records were linked to tax data to obtain income.
- Disclosure control: information that could identify a person, business or organization
  is protected under the Statistics Act, and data are suppressed where needed. The
  public use file is modified to keep respondents anonymous.
- Quality evaluation: analysis of changes over time, checks of cross-tabulations, and
  comparison with similar data sources.

10. CLEANING, IMPUTATION, ETC.
- Imputation was mostly donor-based: a score function selects the nearest donor (a
  similar respondent) and that respondent's value is used.
- Mean imputation was used where donor imputation was not possible.
- Imputation was carried out in nine steps.
- Personal income was taken from 2017 T1FF tax data for 81.9% of respondents, and a
  family income value was obtained for 81.7% of households. The remaining values had to
  be imputed.

11. SOURCES OF ERROR
- Sampling error: estimates come from a sample, not the whole population. It is measured
  with the bootstrap method; differences between subgroups are reported as significant
  at the 95% level.
- Coverage error: households without a telephone are excluded from the frame. Weighting
  is used to make the estimates represent the full target population.
- Non-response error: about 58% of sampled units did not respond. If non-respondents
  differ from respondents, estimates are biased; the weights are adjusted to reduce
  this.
- Response (measurement) error: respondents must recall donations and volunteer hours
  over 12 months, and may misreport them.
- Processing error: mistakes introduced during editing, coding, linkage or imputation.

12. LIMITATIONS, KNOWN BIASES, ETC.
- Not comparable over time: Statistics Canada states that it is not appropriate to
  compare 2018 results with previous cycles, because of the changes in methodology, and
  that there are reasons to believe the electronic questionnaire had an impact on the
  estimates.
- Low response rate (41.9%), which leaves room for non-response bias even after weight
  adjustments.
- Coverage: excludes the three territories, people in institutions and households
  without a telephone, so results cannot be generalized to these groups.
- Self-reported data over a 12-month recall period, with no proxy answers.
- Long questionnaire (about 44 minutes), which adds to respondent burden.
- Some content was collected only in the long interview, so those estimates rest on a
  subsample.
- Income is imputed for respondents with no linked tax record (about 18%).
- Cross-sectional design: it describes one point in time and cannot show how an
  individual's giving or volunteering changes.
- My own assessment, not stated in the documentation: people who volunteer or donate may
  be more willing to answer a survey on this topic, and may overstate socially valued
  behaviour, which would push estimates of giving and volunteering upward.

13. LINKS TO DOCUMENTATION AND ADDITIONAL SOURCES
- Statistics Canada, Surveys and statistical programs, GSS GVP 2018 detailed information
  (main source for items 1 to 12):
  https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
- Statistics Canada, survey 4430 overview:
  https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=4430
- Public use microdata file, catalogue no. 45-25-0011 (user guide and data dictionary
  come with the file):
  https://www150.statcan.gc.ca/n1/en/catalogue/45250011
- The Daily, January 26, 2021, release of the public use microdata file and data tables:
  https://www150.statcan.gc.ca/n1/daily-quotidien/210126/dq210126h-eng.htm
- Hahmann, T. (2021). "Volunteering counts: Formal and informal contributions of
  Canadians in 2018." Insights on Canadian Society, catalogue no. 75-006-X (source for
  the 16,149 respondents and the comparability warning):
  https://www150.statcan.gc.ca/n1/pub/75-006-x/2021001/article/00002-eng.htm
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

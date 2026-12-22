# Data Science Project


## Degrees, Jobs, and Homeownership: How Education and Work Relate to Owning a Home

**Andrew Beaverson and Seon Ung Wang**

# Introduction

Owning a home is one of the main ways American families build wealth. Programs that help people buy their first home have limited funds, so they need to know which groups are most likely to be left out. The purpose of our analysis is to explore how a householder's education and work relate to whether their household owns its home, so that these programs can see which groups own less often and at what age the gaps appear. We set out to answer five questions:

- How does the homeownership rate change across education levels?

- Does the education gap in homeownership hold within age groups?

- How does homeownership differ by employment status and type of employer?

- At the same household income, do two-worker families own their homes more often than one-worker families?

- Do homeowners have longer commutes than renters, and does that change with education?

Our data is the U.S. Census Bureau's 2023 American Community Survey (ACS) Public Use Microdata Sample (PUMS), which contains anonymous individual survey responses. The Census Bureau is a federal agency with established data standards, and its data is public domain. This report is intended mainly for people involved in first-time homebuyer assistance, housing policy, and research on household economic conditions.

# Methods

## Data Collection

The ACS surveys a random sample of addresses every month by mail, online, phone, or in person. We downloaded two files from the Census website (U.S. Census Bureau, 2024a): a household file with one row per home (tenure and income) and a person file with one row per person (age, education, and employment). Each file is split into an "a" half (states 01 to 28) and a "b" half (states 29 to 56). Variables are documented in the PUMS Data Dictionary (U.S. Census Bureau, 2024b). We used Python with pandas, NumPy, matplotlib, and seaborn.

## Initial Observations

The combined household data has 1,620,290 rows and 241 columns, and the combined person data has 3,405,809 rows and 287 columns. Since most of these columns had nothing to do with our questions, we loaded only nine columns from each file. These are described in Appendix A.

We found 277,245 household rows with no tenure or income. These were group quarters (dorms, prisons, nursing homes) and vacant homes, listed at the start of each state's section. Work questions like commute time were blank for over a million people, which is expected for children, retirees, and people who work from home.

## Data Cleaning and Processing

We stacked the "a" and "b" halves of each file to cover all 50 states and D.C., then merged the household and person data on SERIALNO, the household identifier shared by the two files. This connects each household record with the people reported in that household. We kept only the householder from the person data so each household matched exactly one person. The household file also includes WGTP, the household survey weight, which was retained in the source variables but was not applied in the analysis.

We removed the 277,245 rows with no tenure, since they are not households. We filtered on tenure only, because dropping every row with any blank would also remove people who live alone (their workers-in-family value is blank). Other blanks, like commute time for non-commuters, were kept and left out only of the relevant question. The clean data has 1,343,045 households.

## Formatting

PUMS stores categories as number codes (for example, tenure 1 = owned with a mortgage, 3 = rented). We replaced these with readable labels for tenure, employment status, and type of employer, and combined some codes, such as local, state, and federal employees into "Government."

## Data Transformation

We created owns (True if the household owns its home; its average is the homeownership rate) and adj_income (income adjusted to 2023 dollars). We also grouped the 24 education codes into six levels, age into ten-year groups, and income into six brackets.

## Outliers and Anomalies

Income has a long right tail (Figure 1). By the IQR method, 81,953 households (6.1%) were above $290,563, and 16,329 had zero or negative income. We kept them as real responses and used medians and income brackets, which extreme values do not distort.

![figure_image_04](images/figure_image_04.png)

Figure 1. Household income has a long right tail of high earners.

Commute time uses 888 for hidden answers, so we set those 756 values to missing. Also, 85.7% of commute times are multiples of five because people round, which affected Question 5.

# Results

## Univariate Analysis

Table 1 summarizes the numeric variables. Mean income is well above the median, confirming the skew. The typical householder is in their mid-50s and works about 40 hours a week.

Table 1. Descriptive Statistics

**Table 1. Descriptive Statistics**

| Variable                  | Mean     | Median  | Standard Deviation |
|:--------------------------|---------:|--------:|-------------------:|
| Household income          | $112,832 | $80,134 | $123,643           |
| Householder age           | 55.6     | 57      | 17.5               |
| Hours worked per week     | 39.3     | 40      | 12.6               |
| Commute (minutes)         | 27.1     | 20      | 23.3               |

Overall, 73.1% of households own their home: 41.0% with a mortgage and 32.1% without one, while 25.1% rent (Figure 2).

![figure_image_01](images/figure_image_01.png)

Figure 2. Households by tenure.

Every education level has over 100,000 households, so all of our group comparisons are based on large groups (Figure 3).

![figure_image_11](images/figure_image_11.png)

Figure 3. Householders by education level.

The middle half of households earn between $40,000 and $140,000 (Figure 4). Householders range from 15 to 96 years old, with few under 25 (Figure 5); since age is tied to both education and owning a home, we account for it in Question 2.

![figure_image_10](images/figure_image_10.png)

Figure 4. Distribution of household income (up to the 99th percentile).

![figure_image_08](images/figure_image_08.png)

Figure 5. Distribution of householder age.

## Bivariate Analysis

Question 1: Homeownership by education level

Homeownership rises with education, from 58.4% with no diploma to 80.5% with a graduate degree (Figure 6). Associate and bachelor's degree holders own at the same rate (76.0%).

![figure_image_05](images/figure_image_05.png)

Figure 6. Homeownership rate by education level.

Question 2: Education and age

Within age groups the pattern changes (Figure 7). At 15 to 24, bachelor's holders own less often (17%) than those with no diploma (23%), and at 25 to 34 associate holders lead (57%). The lines cross around 35 to 44, after which bachelor's and graduate holders own most. The gap peaks at 45 to 54 (85% graduate vs. 54% no diploma). One possible explanation is that college graduates may enter the housing market later because of additional years in school or student debt. However, this analysis does not test those explanations directly. People without a diploma trail at every age after 25.

![figure_image_02](images/figure_image_02.png)

Figure 7. Homeownership rate by age group and education level.

Question 3: Employment status and type of employer

Householders not in the labor force, mostly retirees (median age 71), own most often at 78.3% (Figure 8). Employed householders own at 70.5%, the unemployed at 52.9%, and armed forces members, who are young (median age 32) and move often, at 40.8%.

![figure_image_12](images/figure_image_12.png)

Figure 8. Homeownership rate by employment status.

Among workers, the self-employed (77.9%) and government employees (76.3%) own more often than nonprofit (71.7%) and private company employees (68.7%) (Figure 9).

![figure_image_09](images/figure_image_09.png)

Figure 9. Homeownership rate by type of employer.

Question 4: One-worker and two-worker families

At the same income, one-worker families own more often than two-worker families in every bracket from $25,000 to $150,000, most at $50,000 to $75,000 (73.3% vs. 65.9%) (Figure 10). Two-worker families own more often only below $25,000. One-worker families are older (median householder age 56 vs. 47), so differences in age composition may contribute to this pattern. The comparison does not isolate the effect of age from other household differences.

![figure_image_07](images/figure_image_07.png)

Figure 10. Homeownership rate by income for one-worker and two-worker families.

Question 5: Commute time

Owners commute 27.9 minutes on average versus 25.4 for non-owners. Medians are 20 minutes for every group because of rounding, so we compared averages (Figure 11). Owners have longer average commutes at every education level in this sample. Because commute times are rounded and the averages can be affected by unusually long commutes, this difference should be interpreted as descriptive rather than as evidence that owning a home causes a longer commute.

![figure_image_06](images/figure_image_06.png)

Figure 11. Average commute time by education level for owners and non-owners.

Correlation analysis

Age has the strongest correlation with owning a home (r = 0.27), followed by income (0.20) and education (0.11); hours worked and commute time have weak correlations (Figure 12). Education and income correlate with each other (0.27), suggesting that the two relationships may overlap. These coefficients describe the direction and strength of linear associations; they do not establish statistical significance or causation. We did not conduct significance tests or a multivariable regression, so the analysis cannot determine how much each factor is independently associated with homeownership.

![figure_image_03](images/figure_image_03.png)

Figure 12. Correlation heatmap of homeownership and numeric variables.

# Discussion

## Findings

Education is associated with homeownership more strongly in later age groups, and homeownership rates also differ across employment groups. Age is related to several of these patterns and may help explain some differences that initially appear to be associated with education or work. Because this is an observational, descriptive analysis, these patterns should not be interpreted as causal effects.

## Recommendations

The results suggest that first-time homebuyer programs could (1) pay particular attention to adults without a high school diploma, who have lower homeownership rates at nearly every age; (2) consider whether college graduates in their late 20s and early 30s face barriers such as student debt when designing down-payment assistance; and (3) avoid treating a second income by itself as proof that a family is ready to buy. These are directions for program consideration, not tested estimates of which policies would be most effective.

## Limitations

We did not apply the ACS household survey weights (WGTP). Our overall ownership rate is 73.1% unweighted but 65.3% weighted, a difference of 7.8 percentage points. This shows that the unweighted sample does not reproduce the weighted overall estimate, so the unweighted rates should not be presented as national population estimates. The direction and size of subgroup differences may also change when weights are applied; we did not calculate weighted rates for every group, so we cannot confirm that all group comparisons hold. A weighted reanalysis is needed before making population-level claims. Our results show associations, not causes, and leave out factors such as location, local home prices, and household wealth. We used one year of data and only the householder's information, and some Census answers are imputed or rounded. Finally, we did not use significance tests or a multivariable model, so we cannot separate the independent relationships of age, education, income, and employment.

# Conclusions

We began with five questions, and our analysis answers each of them:

1. Education level: Homeownership rises with education, from 58.4% for householders without a diploma to 80.5% for those with a graduate degree.

2. Education within age groups: The gap changes with age. College graduates own less often in their 20s and early 30s but pass every group by ages 35 to 44, while people without a diploma trail at every age after 25.

3. Employment: Retirees own most often and members of the armed forces and the unemployed own least often. Self-employed and government workers own more often than private company workers.

4. Two-worker families: No. At the same income, one-worker families own more often than two-worker families in most brackets. One-worker households are older on average, and age composition may contribute to the difference.

5. Commute time: Yes. Homeowners commute about 2.5 minutes longer than non-owners on average, and this is true at every education level.

Education and work are associated with owning a home, and the observed patterns differ by age. The results suggest that homebuyer programs should pay attention to adults without a high school diploma and younger college graduates. Because the analysis uses unweighted descriptive comparisons, these findings should be treated as exploratory until the subgroup results are rechecked with ACS survey weights.

# References

Harris, C. R., Millman, K. J., van der Walt, S. J., et al. (2020). Array programming with NumPy. Nature, 585(7825), 357-362. https://doi.org/10.1038/s41586-020-2649-2

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

National Information Standards Organization. (2022). CRediT: Contributor roles taxonomy (ANSI/NISO Z39.104-2022). https://credit.niso.org/

The pandas development team. (2024). pandas-dev/pandas: Pandas (Version 2.3) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.3509134

Project Jupyter. (n.d.). JupyterLab [Computer software]. https://jupyter.org/

Timbers, T., Campbell, T., Lee, M., Ostblom, J., & Heagy, L. (2024). Data science: A first introduction with Python. CRC Press. https://python.datasciencebook.ca/

U.S. Census Bureau. (2024a). American Community Survey 2023 1-year Public Use Microdata Sample [Data set]. https://www2.census.gov/programs-surveys/acs/data/pums/2023/1-Year/

U.S. Census Bureau. (2024b). 2023 ACS PUMS data dictionary. https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2023.pdf

Waskom, M. L. (2021). seaborn: Statistical data visualization. Journal of Open Source Software, 6(60), 3021. https://doi.org/10.21105/joss.03021

# Appendix A: Variable Descriptions

Columns marked (new) were created by us; the rest come from the Census files.

**Table A1. Variables Used in the Analysis**

| Variable             | Description                                      | Data Type |
|:---------------------|:-------------------------------------------------|:----------|
| SERIALNO             | Household ID, used to merge the two files       | str       |
| STATE                | State code (01 to 56)                           | int       |
| PUMA                 | Area within the state of about 100,000 people   | int       |
| TYPEHUGQ             | Type of unit: housing unit or group quarters    | int       |
| TEN                  | Tenure: 1 = owned with mortgage, 2 = owned free and clear, 3 = rented, 4 = no rent | float |
| HINCP                | Household income in the past 12 months          | float     |
| ADJINC               | Factor to adjust income to 2023 dollars         | int       |
| WIF                  | Number of workers in the family (families only) | float     |
| WGTP                 | Household survey weight                         | int       |
| RELSHIPP             | Relationship to householder (20 = householder)  | int       |
| AGEP                 | Age in years                                    | int       |
| SCHL                 | Highest level of school completed (24 codes)    | float     |
| ESR                  | Employment status                               | float     |
| COW                  | Type of employer (class of worker)              | float     |
| WKHP                 | Usual hours worked per week (99 = 99 or more)   | float     |
| JWMNP                | Travel time to work in minutes (888 = hidden)   | float     |
| OCCP                 | Occupation code (loaded but not used)           | float     |
| owns (new)           | True if the household owns its home             | bool      |
| tenure (new)         | Readable label for TEN                          | str       |
| owner_renter (new)   | Owner or Non-owner                               | str       |
| adj_income (new)     | Household income in 2023 dollars                | float     |
| employment (new)     | Readable label for ESR                          | str       |
| worker_class (new)   | Readable label for COW                          | str       |
| edu_level (new)      | Education grouped into 6 levels                 | category  |
| age_group (new)      | Age grouped into ten-year groups                | category  |
| income_bracket (new) | Income grouped into 6 brackets                  | category  |
| workers (new)        | 1 worker or 2 workers (families only)           | str       |

# Contributions

Andrew Beaverson: Conceptualization, Data Curation, Formal Analysis, Investigation, Methodology, Project Administration, Software, Validation, Visualization, Writing (original draft), Writing (review and editing)

Contribution roles follow the CRediT taxonomy (National Information Standards Organization, 2022).

Seon Ung Wang: Conceptualization, Data Curation, Formal Analysis, Investigation, Methodology, Software, Validation, Visualization, Writing (original draft), Writing (review and editing)

Dr. Amish Mishra: Resources, Supervision, Writing (review and editing)

Not Applicable: Funding Acquisition

# Acknowledgements

We would like to thank who reviewed and provided feedback on this report.

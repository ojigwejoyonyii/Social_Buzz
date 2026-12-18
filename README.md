# Social Buzz Content Analysis

![Cover](https://github.com/ojigwejoyonyii/Social_Buzz/blob/main/Image/cover%20page.jfif)

> **Data period:** 18 June 2020 – 18 June 2021

>  **Tools:** Microsoft Power BI, Power Query, DAX

> **Prepared by:** Joy Onyinye

**An analysis of user engagement on Social Buzz, a social platform where people post photos, videos, GIFs and audio and other users react to them. The project cleans three raw CSV exports, combines them in a Power BI data model and ranks content categories by popularity.**

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Project Scope](#4-project-scope)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Source](#6-data-source)
7. [Data Preparation, Cleaning and Validation](#7-data-preparation-cleaning-and-validation)
   - [7.1 Exploratory checks](#71-exploratory-checks)
   - [7.2 Data quality issues and treatment](#72-data-quality-issues-and-treatment)
   - [7.3 Model, DAX and calculated fields](#73-model-dax-and-calculated-fields)
   - [7.4 Validation](#74-validation)
8. [Analytical Methodology](#8-analytical-methodology)
9. [Key Performance Indicators](#9-key-performance-indicators)
10. [Analysis Performed](#10-analysis-performed)
    - [10.1 Category Popularity](#101-category-popularity)
    - [10.2 Content Format](#102-content-format)
    - [10.3 Reaction Sentiment](#103-reaction-sentiment)
    - [10.4 Monthly Trend](#104-monthly-trend)
    - [10.5 Weekday and Hour](#105-weekday-and-hour)
11. [Dashboard Development](#11-dashboard-development)
12. [Key Findings and Insights](#12-key-findings-and-insights)
13. [Recommendations](#13-recommendations)
14. [Project Limitations](#14-project-limitations)
15. [Tools](#15-tools)
16. [Project Workflow](#16-project-workflow)
17. [Conclusion](#17-conclusion)
18. [Appendix A: Data Dictionary](#appendix-a-data-dictionary)

---

## 1. Project Overview

This project analyses user engagement on Social Buzz, a social platform where people post photos, videos, GIFs and audio and other users react to them. It joins three tables:

- **1,000** pieces of content
- **25,553** raw reaction records (**24,573** after cleaning)
- A lookup of **16** reaction types, each carrying a sentiment label and a score

The reaction records span exactly one year, from 18 June 2020 to 18 June 2021.

The raw CSV files were cleaned (irrelevant columns removed, category labels standardized, incomplete reaction records handled), combined in a Power BI data model and summarized in a one-page report with a bar chart and KPI cards. The central question is **which content categories are the most popular**, measured by the total popularity score of the reactions their content receives.

## 2. Business Problem

The platform records every post and every reaction, but has no consolidated view of which kinds of content attract the most engagement. Without it, the business cannot answer questions such as:

- Which content categories are most popular, and which lag behind?
- Do users react more positively to some categories, content formats or periods than to others?
- Is engagement steady over time, or does it peak at particular months, weekdays or hours?
- How much of the reaction data can be trusted, given records with missing users or reaction types?

This project turns the raw records into reliable, ranked insight that can guide content and advertising decisions.

## 3. Project Objectives

- Prepare clean, validated and joined datasets from the three source files.
- Clean the data and create a data model.
- Rank content categories by total popularity score and identify the top five.
- Present the results in an interactive Power BI report.

## 4. Project Scope

### In scope

- All 1,000 content items and all 25,553 reaction records, from 18 June 2020 to 18 June 2021.
- 16 cleaned content categories, 4 content formats and 16 reaction types.
- Descriptive analysis of engagement by category, format, sentiment and time period.
- Data cleaning, validation, KPI calculation and report development in Power BI.

### Out of scope

- User demographics, segmentation or retention (the data contains only anonymous user IDs).
- Revenue, advertising performance or cost analysis (no financial fields exist).
- Analysis of the content itself, such as images, text or the URLs stored in the dataset.
- Forecasting, or statistical testing of differences between categories.

## 5. Dataset Overview

| Table | Records | Fields | Description |
| --- | --- | --- | --- |
| Content | 1,000 | Content ID, User ID, Type, Category (index and URL columns removed in cleaning) | One row per post; Content ID is unique |
| Reactions | 25,553 | Content ID, User ID, Type, Datetime | One row per reaction to a post |
| ReactionTypes | 16 | Type, Sentiment, Score | Lookup giving each reaction a sentiment and popularity score |

| Attribute | Detail |
| --- | --- |
| Period covered | 18 June 2020 – 18 June 2021 (reactions) |
| Content formats | 4 – photo (261), video (259), GIF (244), audio (236) |
| Content categories | 16 after cleaning (41 raw spellings) |
| Distinct reacting users | 500 identified user IDs |
| Content items with reactions | 962 of 1,000 (after cleaning) |
| Reaction types | 16, grouped into positive, neutral and negative |

### Sentiment groups and scores

| Sentiment | Reaction types (score) |
| --- | --- |
| Positive | super love (75), adore (72), want (70), cherish (70), love (65), heart (60), like (50), intrigued (45), interested (30) |
| Neutral | peeking (35), indifferent (20) |
| Negative | worried (12), scared (15), dislike (10), hate (5), disgust (0) |

## 6. Data Source

The data comes from three CSV exports from the Social Buzz platform:

- `Content.csv`
- `Reactions.csv`
- `ReactionTypes.csv`

These were loaded into the Power BI file `Social_Buzz.pbix`. Each CSV also contains an unnamed index column, which is a serial number; it was removed from the Content table.

## 7. Data Preparation, Cleaning and Validation

### 7.1 Exploratory checks

- **Row counts:** Content has 1,000 rows, Reactions 25,553 (raw) and ReactionTypes 16.
- **Keys:** Content ID is unique in the Content table. Every Content ID in Reactions exists in Content, so the join leaves no orphan reactions.
- **Time coverage:** Reaction timestamps run from 18 June 2020 to 18 June 2021, so the first and last months are partial.
- **Duplicates:** No exact duplicate reaction records were found (same content, user, type and timestamp).
- **Blank cells:** The Reactions table has 3,019 blank User IDs and 980 blank reaction types. All 980 records with no type also have no user ID.

### 7.2 Data quality issues and treatment

The analysis aims to find the top-performing categories, and performance is measured by the reactions each piece of content receives. Each cleaning decision below follows from that aim.

| Table | Issue | Treatment | Reason |
| --- | --- | --- | --- |
| Content | Serial-number column (column A) and URL column are not needed | Both columns removed | They do not contribute to measuring category performance |
| Content | Category labels are inconsistent: 41 raw values for 16 categories, caused by spelling and case differences and added signs | Values trimmed, signs removed and the first letter capitalised | The same category must not be counted twice because of spelling or punctuation, leaving 16 consistent categories |
| Reactions | 3,019 blank User ID cells | Where the reaction has a type, the blank was replaced with `N/A` (2,039 reactions) | The reaction still counts towards its content's performance, so it is kept; who reacted does not affect the score |
| Reactions | 980 blank Type cells | Records removed (25,553 raw rows become 24,573) | Without a type there is no sentiment or score, so these records cannot help measure performance |
| Reactions | Only a raw Datetime field | Time, date, year and month name columns created from Datetime | Allows engagement to be analysed by period |
| Reactions | Sentiment is held in the ReactionTypes table | Sentiment brought into Reactions with the `RELATED` function | Allows reactions to be grouped by positive, neutral and negative sentiment |

### 7.3 Model, DAX and calculated fields

#### Relationships

The three tables are related as follows:

- `Reactions[Content ID]` → `Content[Content ID]` (many to one)
- `Reactions[Type]` → `ReactionTypes[Type]` (many to one)

#### Calculated fields

- Time, date, year and month name columns were created from the `Datetime` field, and the weekday and hour views in this document come from the same field.
- Sentiment is brought into the Reactions table with the `RELATED` function.
- The popularity score of a reaction is the `Score` value of its reaction type, and the score of a category is the sum of the scores of all reactions to its content.

#### DAX measures

| Measure | DAX |
| --- | --- |
| Total number of content | `COUNTA(Content[Content ID])` |
| Unique Number of Identifiable Users | `CALCULATE(DISTINCTCOUNT(Reactions[User ID]), Reactions[User ID] <> "N/A", Reactions[User ID] <> BLANK())` |
| Total number of Identifiable users | `CALCULATE(COUNT(Reactions[User ID]), Reactions[User ID] <> "N/A", Reactions[User ID] <> BLANK())` |
| Total number of unidentifiable users | `CALCULATE(COUNTROWS(Reactions), Reactions[User ID] = "N/A")` |
| Total number of reactions / views | `COUNT(Reactions[User ID])` |

### 7.4 Validation

- Reactions after cleaning: 25,553 raw records minus the 980 with no type leaves 24,573, which equals the sum of reactions across all categories.
- The sum of category scores equals the total popularity score of 973,645.
- Sentiment counts reconcile: 13,807 positive + 3,071 neutral + 7,695 negative = 24,573 reactions.
- Every retained reaction maps to exactly one content item and one reaction type.

## 8. Analytical Methodology

The analysis is descriptive and uses the same approach for every dimension:

1. **Join:** Reactions are joined to Content (for category and format) and to ReactionTypes (for sentiment and score).
2. **Scoring:** Each reaction receives the score of its type, so a "super love" (75) counts far more than a "hate" (5).
3. **Aggregation:** Scores and reaction counts are summed by category, content format, sentiment, month, weekday and hour.
4. **Share of total:** Each category's score is expressed as a percentage of the total score.
5. **Ranking:** Categories are ranked by total score to identify the top five.
6. **Visualisation:** Results are presented in a Power BI report with KPI cards and a category chart.

## 9. Key Performance Indicators

| KPI | Value | Definition |
| --- | --- | --- |
| Total content | 1,000 | Count of content items |
| Total reactions | 24,573 | Reactions retained after removing records with no type (25,553 raw) |
| Total popularity score | 973,645 | Sum of scores of all retained reactions |
| Average score per reaction | 39.6 | Total score ÷ 24,573 reactions |
| Identifiable users | 500 | Distinct User IDs, excluding N/A |
| Unidentified reaction records | 2,039 | Retained reactions with User ID N/A |
| Positive sentiment share | 56.2% | Positive reactions ÷ total reactions |
| Content categories | 16 | Distinct cleaned categories |

## 10. Analysis Performed

### 10.1 Category Popularity

Animals is the most popular category, ahead of science, healthy eating, technology and food. The five leaders together account for **36.0%** of total score.

| Rank | Category | Total score | Share of score | Typed reactions | Avg. score per reaction |
| --- | --- | --- | --- | --- | --- |
| 1 | Animals | 74,965 | 7.70% | 1,897 | 39.5 |
| 2 | Science | 71,168 | 7.31% | 1,796 | 39.6 |
| 3 | Healthy eating | 69,339 | 7.12% | 1,717 | 40.4 |
| 4 | Technology | 68,738 | 7.06% | 1,698 | 40.5 |
| 5 | Food | 66,676 | 6.85% | 1,699 | 39.2 |

Culture (66,579), travel (64,880) and cooking (64,756) follow closely, so ranks 5 to 8 are separated by only about 3%. The least popular categories are tennis (50,339), veganism (49,619) and public speaking (49,264, 5.06%).

The average score per reaction sits in a narrow band of about 37.9 to 40.5 across all categories. Rankings are therefore driven mainly by **how many** reactions a category receives, not by how strongly positive those reactions are.

### 10.2 Content Format

| Format | Total score | Typed reactions |
| --- | --- | --- |
| Photo | 262,838 | 6,589 |
| Video | 246,463 | 6,245 |
| GIF | 238,217 | 6,079 |
| Audio | 226,127 | 5,660 |

Photos lead, but the formats are close: the top format scores 16% more than the lowest, and part of that gap reflects photos being the most numerous content type (261 items against 236 for audio).

### 10.3 Reaction Sentiment

| Sentiment | Reactions | Share |
| --- | --- | --- |
| Positive | 13,807 | 56.2% |
| Negative | 7,695 | 31.3% |
| Neutral | 3,071 | 12.5% |

More than half of typed reactions are positive, but almost a third are negative, so high reaction volume does not by itself mean content is liked.

### 10.4 Monthly Trend

| Month | Reactions | Total score |
| --- | --- | --- |
| Jun 2020 (from 18 Jun) | 892 | 35,406 |
| Jul 2020 | 2,070 | 82,464 |
| Aug 2020 | 2,114 | 82,176 |
| Sep 2020 | 2,022 | 80,077 |
| Oct 2020 | 2,056 | 82,810 |
| Nov 2020 | 2,034 | 82,333 |
| Dec 2020 | 2,092 | 81,163 |
| Jan 2021 | 2,126 | 82,938 |
| Feb 2021 | 1,914 | 75,509 |
| Mar 2021 | 2,012 | 78,915 |
| Apr 2021 | 1,974 | 78,598 |
| May 2021 | 2,138 | 86,293 |
| Jun 2021 (to 18 Jun) | 1,129 | 44,963 |

> **Note:** The reaction counts in this table are typed reactions only (those with a score).

Engagement is flat across the full months, at roughly 1,900 to 2,150 typed reactions and 75,000 to 86,000 points per month. May 2021 is the strongest full month and February 2021 the weakest, partly because it is shorter. The first and last months are partial and should not be compared with the others.

### 10.5 Weekday and Hour

Typed reactions are spread almost evenly across the week, from 3,396 on Saturday (the lowest) to 3,581 on Monday (the highest), a difference of about 5%. There is no pronounced hourly peak: the five busiest hours (6 AM, 9 AM, 11 PM, 8 AM and 4 PM) each receive 1,044 to 1,087 typed reactions.

## 11. Dashboard Development

The Power BI report (`Social_Buzz.pbix`) contains a single page with:

- **KPI cards (five):** Total number of content, total number of identifiable Social Buzz users, unidentified reaction records, total views/reactors and total number of identifiable users.
- **Chart (one):** A bar chart of reaction counts by content category.

![Dashboard](https://github.com/ojigwejoyonyii/Social_Buzz/blob/main/Image/Dashboard.PNG)

## 12. Key Findings and Insights

1. **Animals, science, healthy eating, technology and food are the top five categories,** together accounting for 36.0% of total popularity score.
2. **Popularity is tightly bunched.** The score ranges from 7.7% for the leader to 5.1% for the lowest category, so no category is dominant.
3. **Volume, not intensity, drives the ranking.** Average score per reaction is about 38 to 40 in every category.
4. **Engagement is steady over the year,** with no strong seasonal, weekday or hourly pattern.
5. **Content format matters less than topic.** Photos lead, but formats sit within 16% of each other.
6. **Sentiment is mixed.** 56% of typed reactions are positive and 31% negative.
7. **Data gaps are material.** 3.8% of raw reactions had neither a user ID nor a reaction type and were removed, and a further 2,039 retained reactions (8.3%) have no user ID.

## 13. Recommendations

> The recommendations below are based on one year of data and are hypotheses to test.

1. **Prioritise the top five categories** (animals, science, healthy eating, technology, food) when selecting themes for featured content and promotion.
2. **Look at the next tier before committing.** Culture, travel and cooking are within about 3% of food, so small changes could reorder ranks 5 to 8.
3. **Combine popularity with sentiment** before promoting a category, so that high-volume but polarising topics are identified.
4. **Invest in photo and video content,** the two leading formats, while testing why audio lags.
5. **Fix data capture.** Make User ID and reaction type mandatory so that incomplete reaction records, 980 of which were removed here, do not recur.
6. **Standardise category values at source** to remove the need for cleaning 41 spellings into 16 categories.
7. **Extend the analysis** with content counts per category, user-level behaviour and revenue data to measure return on promotion.

## 14. Project Limitations

- **Reactions per post are not normalised.** Category scores are totals, so categories with more posts have an advantage; the analysis does not compare scores per post.
- **Partial first and last months.** June 2020 and June 2021 each cover only part of the month.
- **Score weights are judgement-based.** The scores assigned to reaction types come from the lookup table, and changing them could change the ranking.
- **Missing data.** The 980 reactions with no reaction type were removed because they cannot be scored, and the 2,039 retained reactions with no user ID (marked N/A) cannot be linked to users.
- **Descriptive only.** The differences between neighbouring categories are small and were not tested for statistical significance.

## 15. Tools

| Tool or feature | Use in the project |
| --- | --- |
| Microsoft Power BI Desktop | Data model, measures and report |
| Power Query | Loading and cleaning the CSV files |
| DAX | KPI and score measures |
| CSV (Content, Reactions, ReactionTypes) | Source data |

## 16. Project Workflow

1. **Understand the data:** Inspect the three files and their keys, counts and periods.
2. **Clean:** Standardise category labels and remove redundant columns.
3. **Validate:** Check for duplicates, missing values and orphan keys.
4. **Model:** Relate Reactions to Content and ReactionTypes.
5. **Measure:** Define the popularity score and KPIs.
6. **Analyse:** Rank categories and compare formats, sentiment and time periods.
7. **Visualise:** Build the Power BI report.
8. **Interpret and document:** Record findings, recommendations and limitations.

## 17. Conclusion

The project joined three raw files into a clean, validated model of 24,573 reactions across 962 content items. The analysis shows that animals, science, healthy eating, technology and food are the most popular categories, together holding 36% of the total popularity score. Engagement is steady across the year and spread evenly across weekdays and hours, so topic is the main lever for the business to act on.

The main caveats are that category totals are not adjusted for how many posts each category contains, and that some reaction records lack a user ID or reaction type. Capturing those fields reliably, and adding per-post metrics, would strengthen the next phase.

## Appendix A: Data Dictionary

| Table | Column | Description |
| --- | --- | --- |
| Content | Content ID | Unique identifier of the post |
| Content | User ID | Identifier of the user who posted |
| Content | Type | Format of the post: photo, video, GIF or audio |
| Content | Category | Topic of the post (16 after cleaning) |
| Content | URL | Link to the content; removed in cleaning (199 of 1,000 were blank) |
| Reactions | Content ID | Post the reaction was made to |
| Reactions | User ID | User who reacted; 3,019 blank in the raw file, replaced with N/A where the reaction has a type |
| Reactions | Type | Reaction type; the 980 rows with no type were removed |
| Reactions | Datetime | Date and time of the reaction |
| ReactionTypes | Type | Reaction name (16 values) |
| ReactionTypes | Sentiment | Positive, neutral or negative |
| ReactionTypes | Score | Popularity score assigned to the reaction (0 to 75) |


# Social Buzz Content Analysis

A Power BI analysis of which content categories drive the most engagement on Social Buzz, a social platform where people post photos, videos, GIFs and audio and others react to them.

**Data period:** 18 June 2020 – 18 June 2021 · **Tools:** Power BI, Power Query, DAX · **Author:** Joy Onyinye

![Social Buzz Power BI dashboard](images/dashboard.png)

## Contents

- [Key findings](#key-findings)
- [Business problem](#business-problem)
- [Scope](#scope)
- [Dataset](#dataset)
- [Data preparation](#data-preparation)
- [Data model and measures](#data-model-and-measures)
- [Methodology](#methodology)
- [Analysis](#analysis)
- [Dashboard](#dashboard)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Data dictionary](#data-dictionary)

## Key findings

1. **Animals, science, healthy eating, technology and food** are the top five categories, with 36.0% of the total popularity score.
2. **No category dominates.** Shares range from 7.7% down to 5.1%.
3. **Volume, not intensity, drives the ranking.** The average score per reaction is about 38 to 40 in every category.
4. **Engagement is steady,** with no strong seasonal, weekday or hourly pattern.
5. **Format matters less than topic.** Photos lead, and the top format scores 16% more than the lowest.
6. **Sentiment is mixed:** 56% of typed reactions are positive and 31% negative.
7. **Data gaps are material.** 3.8% of raw reactions had neither a user ID nor a type and were removed; a further 2,039 retained reactions (8.3%) have no user ID.

## Business problem

The platform records every post and reaction but has no consolidated view of which content attracts the most engagement. This project addresses:

- Which content categories are most popular, and which lag behind?
- Do users react more positively to some categories, formats or periods?
- Is engagement steady over time, or does it peak at particular months, weekdays or hours?
- How much of the reaction data can be trusted, given missing users and reaction types?

**Objectives:** clean, validate and join the three source files; build a data model; rank categories by total popularity score and identify the top five; and present the results in an interactive Power BI report.

## Scope

**In scope:** all 1,000 content items and 25,553 reaction records; 16 categories, 4 formats and 16 reaction types; descriptive analysis by category, format, sentiment and time period.

**Out of scope:** user demographics, segmentation or retention (user IDs are anonymous); revenue, advertising or cost analysis (no financial fields); analysis of images, text or URLs; forecasting and statistical testing.

## Dataset

The data comes from three CSV exports from the Social Buzz platform, loaded into `Social_Buzz.pbix`.

| Table | Records | Fields | Description |
|---|---|---|---|
| `Content.csv` | 1,000 | Content ID, User ID, Type, Category, URL | One row per post |
| `Reactions.csv` | 25,553 | Content ID, User ID, Type, Datetime | One row per reaction |
| `ReactionTypes.csv` | 16 | Type, Sentiment, Score | Sentiment and popularity score for each reaction |

Each CSV also has an unnamed serial-number column, which was removed from the Content table.

- **Content formats:** photo (261), video (259), GIF (244), audio (236)
- **Categories:** 16 after cleaning (41 raw spellings)
- **Identified reacting users:** 500
- **Content items with reactions:** 962 of 1,000 (after cleaning)

**Reaction scores**

| Sentiment | Reaction types (score) |
|---|---|
| Positive | super love (75), adore (72), want (70), cherish (70), love (65), heart (60), like (50), intrigued (45), interested (30) |
| Neutral | peeking (35), indifferent (20) |
| Negative | scared (15), worried (12), dislike (10), hate (5), disgust (0) |

## Data preparation

### Exploratory checks

- Content ID is unique in Content, and every Content ID in Reactions exists there.
- No exact duplicate reactions (same content, user, type and timestamp).
- Reactions had 3,019 blank User IDs and 980 blank types. All 980 untyped records also had no user ID.
- The first and last months of the period are partial.

### Cleaning steps

| Table | Issue | Treatment | Reason |
|---|---|---|---|
| Content | Serial-number and URL columns not needed | Removed | They do not help measure category performance |
| Content | 41 category spellings for 16 categories | Trimmed, signs removed, first letter capitalised | Avoids counting one category twice |
| Reactions | 3,019 blank User IDs | Replaced with `N/A` where the reaction has a type (2,039 records) | The reaction still counts towards performance |
| Reactions | 980 blank types | Removed (25,553 → 24,573 rows) | No type means no sentiment or score |
| Reactions | Only a raw Datetime field | Added time, date, year and month name columns | Enables analysis by period |
| Reactions | Sentiment held in ReactionTypes | Brought in with `RELATED` | Enables grouping by sentiment |

### Validation

- 25,553 raw reactions − 980 untyped = **24,573**, matching the sum across all categories.
- Category scores sum to the total popularity score of **973,645**.
- 13,807 positive + 3,071 neutral + 7,695 negative = **24,573**.
- Every retained reaction maps to one content item and one reaction type.

## Data model and measures

Relationships (many to one):

- `Reactions[Content ID]` → `Content[Content ID]`
- `Reactions[Type]` → `ReactionTypes[Type]`

A reaction's popularity score is the `Score` of its type. A category's score is the sum of the scores of all reactions to its content.

```dax
Total number of content =
    COUNTA ( Content[Content ID] )

Unique Number of Identifiable Users =
    CALCULATE (
        DISTINCTCOUNT ( Reactions[User ID] ),
        Reactions[User ID] <> "N/A",
        Reactions[User ID] <> BLANK ()
    )

Total number of Identifiable users =
    CALCULATE (
        COUNT ( Reactions[User ID] ),
        Reactions[User ID] <> "N/A",
        Reactions[User ID] <> BLANK ()
    )

Total number of unidentifiable users =
    CALCULATE ( COUNTROWS ( Reactions ), Reactions[User ID] = "N/A" )

Total number of reaction / views =
    COUNT ( Reactions[User ID] )
```

> `Total number of Identifiable users` counts **reactions** made by identifiable users (22,534), not distinct people (500).

## Methodology

The analysis is descriptive:

1. **Join** reactions to Content (category, format) and ReactionTypes (sentiment, score).
2. **Score** each reaction by its type.
3. **Aggregate** scores and counts by category, format, sentiment, month, weekday and hour.
4. **Compare** each category's share of the total score.
5. **Rank** categories to identify the top five.
6. **Visualise** the results in Power BI.

## Analysis

### Key performance indicators

| KPI | Value | Definition |
|---|---:|---|
| Total content | 1,000 | Count of content items |
| Total reactions | 24,573 | Typed reactions (25,553 raw) |
| Total popularity score | 973,645 | Sum of all reaction scores |
| Average score per reaction | 39.6 | Total score ÷ total reactions |
| Identifiable users | 500 | Distinct User IDs, excluding N/A |
| Unidentified reaction records | 2,039 | Retained reactions with User ID N/A |
| Positive sentiment share | 56.2% | Positive ÷ total reactions |
| Content categories | 16 | Distinct cleaned categories |

### Top five categories

| Rank | Category | Total score | Share | Reactions | Avg. score |
|---:|---|---:|---:|---:|---:|
| 1 | Animals | 74,965 | 7.70% | 1,897 | 39.5 |
| 2 | Science | 71,168 | 7.31% | 1,796 | 39.6 |
| 3 | Healthy eating | 69,339 | 7.12% | 1,717 | 40.4 |
| 4 | Technology | 68,738 | 7.06% | 1,698 | 40.5 |
| 5 | Food | 66,676 | 6.85% | 1,699 | 39.2 |

Culture (66,579), travel (64,880) and cooking (64,756) follow closely, so ranks 5 to 8 are within about 3% of each other. The lowest are tennis (50,339), veganism (49,619) and public speaking (49,264, 5.06%). Average scores across all categories fall between about 37.9 and 40.5.

### Content format

| Format | Total score | Reactions |
|---|---:|---:|
| Photo | 262,838 | 6,589 |
| Video | 246,463 | 6,245 |
| GIF | 238,217 | 6,079 |
| Audio | 226,127 | 5,660 |

Part of the photo lead reflects photos being the most numerous content type.

### Reaction sentiment

| Sentiment | Reactions | Share |
|---|---:|---:|
| Positive | 13,807 | 56.2% |
| Negative | 7,695 | 31.3% |
| Neutral | 3,071 | 12.5% |

Almost a third of reactions are negative, so high volume does not by itself mean content is liked.

### Monthly trend

| Month | Reactions | Total score |
|---|---:|---:|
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

Full months are flat, at roughly 1,900–2,150 reactions and 75,000–86,000 points. May 2021 is strongest and February 2021 weakest, partly because it is shorter.

### Weekday and hour

Reactions range from 3,396 on Saturday to 3,581 on Monday, a difference of about 5%. There is no clear hourly peak: the five busiest hours (6 AM, 9 AM, 11 PM, 8 AM and 4 PM) each receive 1,044 to 1,087 reactions.

## Dashboard

The one-page report (`Social_Buzz.pbix`) has:

- **Five KPI cards:** total content, unique identifiable reactors, identifiable reactions, unidentifiable reactions and total reactions.
- **One bar chart:** reaction count by category.

The chart ranks by reaction count, while this analysis ranks by popularity score. The top five categories are the same, but food and technology swap places.

## Recommendations

These are based on one year of data and are hypotheses to test.

1. **Prioritise the top five categories** for featured content and promotion.
2. **Watch the next tier.** Culture, travel and cooking are within about 3% of food.
3. **Combine popularity with sentiment** to spot polarising topics before promoting them.
4. **Invest in photo and video content,** while testing why audio lags.
5. **Fix data capture** by making User ID and reaction type mandatory.
6. **Standardise category values at source.**
7. **Extend the analysis** with content counts per category, user behaviour and revenue data.

## Limitations

- **Scores are not normalised per post,** so categories with more posts have an advantage.
- **First and last months are partial.**
- **Score weights are judgement-based;** changing them could change the ranking.
- **Data is missing:** 980 untyped reactions were removed, and 2,039 retained reactions cannot be linked to users.
- **Descriptive only:** small differences between categories were not tested for significance.

## Conclusion

Three raw files were combined into a validated model of 24,573 reactions across 962 content items. Animals, science, healthy eating, technology and food are the most popular categories. With engagement steady over time, topic is the main lever to act on. Reliable data capture and per-post metrics would strengthen the next phase.

## Data dictionary

| Table | Column | Description |
|---|---|---|
| Content | Content ID | Unique identifier of the post |
| Content | User ID | User who posted |
| Content | Type | Photo, video, GIF or audio |
| Content | Category | Topic of the post |
| Content | URL | Link to content; removed in cleaning (199 blank) |
| Reactions | Content ID | Post reacted to |
| Reactions | User ID | User who reacted; blanks replaced with N/A |
| Reactions | Type | Reaction type |
| Reactions | Datetime | Date and time of the reaction |
| ReactionTypes | Type | Reaction name |
| ReactionTypes | Sentiment | Positive, neutral or negative |
| ReactionTypes | Score | Popularity score (0 to 75) |

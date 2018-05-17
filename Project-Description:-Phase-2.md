# Phase 2 Summary
- **Timeframe**
  - October 2017 to May 2018
- **Staff**
  - Metadata Specialist: Amanda Ross ([@WaxCylinderRevival](https://github.com/WaxCylinderRevival))
  - Search Product Owner: Joe Wicentowski ([@joewiz](https://github.com/joewiz))
  - Backlog Publishers: Virginia Kinniburgh, Stephanie Eckroth
- **By the Numbers**
  - Between October 21, 2016* and June 1, 2018, we've added at least one dateline to 275,704 historical documents (a 65.32% increase).
  - As of May 17, 2018, 100% of historical documents (excluding attachments) in the FRUS digital archive have at least one dated dateline.

Category | October 12, 2016 | May 17, 2018 | Change | August 30, 2017 | May 17, 2018 | Change |
--- | --- | --- | --- | --- | --- | --- |
**Total Documents** | 192,930  | 284,088 | +91,158 documents (47.25% increase) | --- | --- | ---
I. Editorial Notes | 7,765 (4.02%) | 8,080 (2.84%) | +315 editorial notes (0.04% increase) | --- | --- | ---
II. Historical Documents | 185,165 (95.98%) | 276,000 (97.15%) | +90,835 historical documents (49.06% increase) | --- | --- | ---
IIa. Historical Documents w/at least 1 `dateline` | 166,774 (90.00%) | 275,704 (99.89%) | +108,930 (65.32% increase) | --- | --- | ---
IIb. Historical Documents (excluding attachments) w/at least 1 `dateline` | --- | --- | --- | 225,113 (99.71%) | 276,137 (100%) | 51,024 (22.67% increase)
IIc. Historical Documents (excluding attachments) w/at least 1 `dateline//date` | --- | --- | --- | 224,751 (99.55%) | 276,136 (100%) | +51,385 (22.86% increase)

[* October 21, 2016 is the date of the first FRUS-dates-project commit. October 12, 2016 is the date of the first query-based analysis of the FRUS corpus.]

# Project Brief
As of May 2018, ...

[
, the majority of non-editorial note documents have now been given a date/date range, including those “undated” by FRUS compilers past.

- We attempted to establish the most discrete date/date range per document, using:
  - Document header
  - Document content
  - Chapter or subchapter headings with dates/dateTimes
  - Dates of sibling documents within the same chapter or subchapter
  - Outside research
  - Logical rules
  - Volume date spans

- We used the same clues to generate date ranges for imprecise dates such as “April 1976”

- We also identified non-Gregorian dates within the text, declared the original calendar used, and converted to Gregorian/UTC. Examples include:
```xml
<dateline>Dated the <date when="1947-10-09" calendar="tibetan-phugpa"
  >25th of the 8th month of Tibetan Fire-Pig Year [1947]</date>.</dateline>

<dateline>
<date when="1865-06-18" ana="#date_undated-inferred-from-document-content" 
  calendar="masonic-anno-lucis">24th day of the 3d month, 
  in the year of light 5865</date>
</dateline>
```

- Each `date` touched has received an `@ana` tag alerting editors to the reason/source behind the date range, in order to maintain an analytical history behind machine-readable date assignment. Examples include:
  - `#date_apparent-typo-based-on-document-content`
  - `#date_apparent-typo-based-on-document-scan`
  - `#date_apparent-typo-based-on-outside-research`
  - `#date_editorial-correction`
  - `#date_imprecise-inferred-from-date-rules`
  - `#date_imprecise-inferred-from-document-content`
  - `#date_imprecise-inferred-from-document-scan`
  - `#date_imprecise-inferred-from-document-content-and-sibling-dates`
  - `#date_imprecise-inferred-from-outside-research`
  - `#date_imprecise-inferred-from-sibling-dates`
  - `#date_undated-inferred-from-chapter-heading`
  - `#date_undated-inferred-from-document-content`
  - `#date_undated-inferred-from-document-content-and-sibling-dates`
  - `#date_undated-inferred-from-document-head`
  - `#date_undated-inferred-from-document-scan`
  - `#date_undated-inferred-from-sibling-dates`
  - `#date_undated-inferred-from-outside-research`

- These date/date ranges and the `@ana` reasoning can be revised/updated as needed.

- We leveraged `placeName` + `date` to add appropriate time zone adjustments, when needed.

  - We relied on https://www.timeanddate.com/ to identify appropriate historic time zones, which have shifted greatly throughout the FRUS publication span.

- From there, we took the values of the manually established `@when` | `@from`, `@to` | `@notBefore`, `@notAfter` attributes to devise a minimum dateTime (`div/@frus:doc-dateTime-min`) and maximum dateTime (`div/@frus:doc-dateTime-ax`) for each document.  The search prototype works on the `div/@frus:doc-dateTime-min`–`div/@frus:doc-dateTime-max` range.

- The documents should appear in the chronologically sort by the first day of their estimated or known date/date range.  Where time is not known, they are sorted as being at 12:00 a.m. of that day.
]
 
(For more on completed work and future development, please visit [Issue Tracking](https://github.com/WaxCylinderRevival/frus-dates-project/issues))

***

**Previous:** [Introduction](https://github.com/WaxCylinderRevival/frus-dates-project/wiki)  |  **Next:** [Date Encoding Practices](https://github.com/WaxCylinderRevival/frus-dates-project/wiki/Date-Encoding-Practices) 
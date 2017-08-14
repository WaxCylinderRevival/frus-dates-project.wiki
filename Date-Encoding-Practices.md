## Tagging dateline dates in retrospectively digitized volumes


### Case 1: Document has a supplied dateline date

A *supplied dateline date* is a date printed in the dateline in the original publication. It must be tagged with:

#### **`@when`** (for a single date [yyyy-mm-dd]); or

#### **`@from`/`@to`** (for a date range); or

#### **`@notBefore`/`@notAfter`/`@when`/`@ana`** (for imprecise date [yyyy-mm or yyyy])

   - If the supplied date is imprecise (e.g., the date is only a year or month in a year) and you can determine a more precise date range, record this date range with `@notBefore`/`@notAfter` and the method used for this analysis with `@ana`.


### Case 2: Document does not have a supplied dateline date

An *undated document* is a document whose dateline in the original publication is missing a date or is labeled "undated" or the like. It must be tagged with:

#### A. **`@when`/`@ana`** (for a single date that **can** be reasonably determined); or

A.1. https://history.state.gov/historicaldocuments/frus1950v03/d183
```xml
<date when="1950-09-15T14:40:00-04:00" 
  ana="#date_undated-inferred-from-document-head">undated</date>
```

#### B. **`@from`/`@to`/`@ana`** (for a date range that **can** be reasonably determined); or

B.1. https://history.state.gov/historicaldocuments/frus1950v03/d437
```xml
<date from="1950-03-22" to="1950-03-24" 
  ana="#date_undated-inferred-from-document-head">undated</date>
```

#### C. **`@notBefore`/`@notAfter`/`@ana`** (when the date or date range **cannot** be reasonably determined and thus can only be inferred using less precise methods, such as preceding/following document dates or volume dates).

C.1. https://history.state.gov/historicaldocuments/frus1950v03/d669
```xml
<date notBefore="1950-04-06T00:00:00-05:00" 
  notAfter="1950-05-26T23:59:59-05:00" 
  ana="#date_undated-inferred-from-document-content">undated</date>
```

Record the method used for this analysis with `@ana`.


***


## Tagging dateline dates in currently published volumes


...


***

[Core texted initially drafted by @joewiz, 2017-08-10]
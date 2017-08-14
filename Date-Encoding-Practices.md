## Tagging dateline dates in retrospectively digitized volumes


### Case 1: Document has a supplied dateline date

A *supplied dateline date* is a date printed in the dateline in the original publication. It must be tagged with:

**`@when`** (for a single date [yyyy-mm-dd]); or

**`@from`/`@to`** (for a date range); or

**`@notBefore`/`@notAfter`/`@when`/`@ana`** (for imprecise date [yyyy-mm or yyyy])

   - If the supplied date is imprecise (e.g., the date is only a year or month in a year) and you can determine a more precise date range, record this date range with `@notBefore`/`@notAfter` and the method used for this analysis with `@ana`.


### Case 2: Document does not have a supplied dateline date

An *undated document* is a document whose dateline in the original publication is missing a date or is labeled "undated" or the like.

1. When a precise single date can be reasonably determined, use **`@when`/`@ana`**

Examples:

* https://history.state.gov/historicaldocuments/frus1950v03/d183
```xml
<date when="1950-09-15T14:40:00-04:00" 
  ana="#date_undated-inferred-from-document-head">undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d886
```xml
<date when="1954-04-13" ana="#date_undated-inferred-from-document-head">undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d927
```xml
<date when="1954-07-30T15:00:00-04:00" ana="#date_undated-inferred-from-document-head">undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d928
```xml
<date when="1954-07-30" ana="#date_undated-inferred-from-document-head">undated</date>
```

* https://history.state.gov/historicaldocuments/frus1955-57v01/d99
```xml
<date when="1955-04-05" ana="#date_undated-inferred-from-document-content-and-sibling-dates">undated</date>
```
*****
2. When a precise date range can be reasonably determined, use **`@from`/`@to`/`@ana`**

Examples:

* https://history.state.gov/historicaldocuments/frus1950v03/d437
```xml
<date from="1950-03-22" to="1950-03-24" 
  ana="#date_undated-inferred-from-document-head">undated</date>
```

*****
3. When the date or date range **cannot** be reasonably determined and thus can only be inferred using less precise methods (such as preceding/following document dates or volume date), use **`@notBefore`/`@notAfter`/`@ana`**

Examples:

* https://history.state.gov/historicaldocuments/frus1950v03/d669
```xml
<date notBefore="1950-04-06T00:00:00-05:00" 
  notAfter="1950-05-26T23:59:59-05:00" 
  ana="#date_undated-inferred-from-document-content">undated</date>
```

***


## Tagging dateline dates in currently published volumes


...


***

[Core texted initially drafted by @joewiz, 2017-08-10]
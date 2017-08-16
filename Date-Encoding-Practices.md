## Tagging dateline dates in retrospectively digitized volumes


### 1. Document has a supplied dateline date

A *supplied dateline date* is a date printed in the dateline in the original publication.

![](https://user-images.githubusercontent.com/8484286/29376712-7a461578-8287-11e7-9c85-8ebc514029b5.png)

1.1. For single dates (such as _January 1, 1918_ or _November 2, 1944, 5 p.m._), use **`@when`**

1.1.1. Examples:

* https://history.state.gov/historicaldocuments/frus1950v01/d331
```xml
<date when="1950-06-08">June 8, 1950</date>
```

* https://history.state.gov/historicaldocuments/frus1969-76v01/d4
```xml
<date when="1969-04-01" 
  ana="#date_imprecise-inferred-from-outside-research"
  >1969</date>
```

{Try to recreate steps to find publication date of essay, include screenshots of footnote}

* https://history.state.gov/historicaldocuments/frus1969-76ve01/d249
```xml
<date when="1971-01-22T17:27:00+00:00"
  >January 22, 1971, 1727Z</date>
```

* {INCLUDE #4 example with unusual time zone}

*****

1.2. For date ranges (such as _December 8-10, 1945_ or _June 3, 1951, 11 a.m.-1 p.m._), use **`@from`/`@to`**

1.2.1. Examples:

* https://history.state.gov/historicaldocuments/frus1941-43/d449
```xml
<date from="1943-01-22" to="1943-01-23"
  >January 22–23, 1943</date>
```

* {Include #2 from/to with time range}

*****

1.3. For imprecise dates for which a single date cannot be determined (such as _May 1921_), use **`@notBefore`/`@notAfter`/`@when`/`@ana`**

1.3.1. Examples:

* https://history.state.gov/historicaldocuments/frus1916Supp/d254
```xml
<date notBefore="1915-04-01T00:00:00+00:00" 
  notAfter="1915-04-30T23:59:59+00:00" 
  ana="#date_imprecise-inferred-from-date-rules" 
  when="1915-04">
      <hi rend="italic">April 1915</hi>
</date>
```

* https://history.state.gov/historicaldocuments/frus1964-68v30/d161
```xml
<date notBefore="1966-06-29T00:00:00-04:00" 
  notAfter="1966-06-30T23:59:59-04:00" 
  ana="#date_imprecise-inferred-from-sibling-dates" 
  when="1966-06">June 1966</date>
```

*****

### 2. Document does not have a supplied dateline date

An *undated document* is a document whose dateline in the original publication is missing a date or is labeled "undated" or the like.

![](https://user-images.githubusercontent.com/8484286/29376722-80391c00-8287-11e7-94a7-a12a554a2646.png)

2.1. When a precise single date can be reasonably determined, use **`@when`/`@ana`**

2.1.1. Examples:

* https://history.state.gov/historicaldocuments/frus1919Parisv06/d8
```xml
<date when="1919-05-27T16:00:00+01:00" 
  ana="#date_undated-inferred-from-document-head"
  >May 27, 1919, 4 p.m.</date>
</dateline>
```

* https://history.state.gov/historicaldocuments/frus1944Quebec/d173
```xml
<date when="1944-09-12T12:00:00-04:00" 
  ana="#date_undated-inferred-from-chapter-heading"
  >September 12, 1944, noon</date>
```

* https://history.state.gov/historicaldocuments/frus1950v03/d183
```xml
<date when="1950-09-15T14:40:00-04:00" 
  ana="#date_undated-inferred-from-document-head"
  >undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v01p2/d34
```xml
<date when="1953-03-18" 
  ana="#date_undated-inferred-from-document-head"
  >March 18, 1953</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d886
```xml
<date when="1954-04-13" 
  ana="#date_undated-inferred-from-document-head"
  >undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d927
```xml
<date when="1954-07-30T15:00:00-04:00" 
  ana="#date_undated-inferred-from-document-head"
  >undated</date>
```

* https://history.state.gov/historicaldocuments/frus1952-54v15p2/d928
```xml
<date when="1954-07-30" 
  ana="#date_undated-inferred-from-document-head"
  >undated</date>
```

* https://history.state.gov/historicaldocuments/frus1955-57v01/d99
```xml
<date when="1955-04-05" 
  ana="#date_undated-inferred-from-document-content-and-sibling-dates"
  >undated</date>
```
*****

2.2. When a precise date range can be reasonably determined, use **`@from`/`@to`/`@ana`**

2.2.1. Examples:

* https://history.state.gov/historicaldocuments/frus1946v02/d240
```xml
<date from="1946-07-04T17:45:00+01:00" 
  to="1946-07-04T18:50:00+01:00" 
  ana="#date_undated-inferred-from-document-head"
  >July 4, 1946, 5:45 p.m. to 6:50 p.m.</date>
```

* https://history.state.gov/historicaldocuments/frus1950v03/d437
```xml
<date from="1950-03-22" to="1950-03-24" 
  ana="#date_undated-inferred-from-document-head">undated</date>
```

* https://history.state.gov/historicaldocuments/frus1950v01/d57
```xml
<date from="1950-02-02T11:00:00-05:00" 
  to="1950-02-02T13:00:00-05:00" 
  ana="#date_undated-inferred-from-document-head"
  >February 2, 1950, 11 a.m. to 1 p.m.</date>
```

*****

2.3. When the date or date range **cannot** be reasonably determined and thus can only be inferred using less precise methods (such as preceding/following document dates or volume date range), use **`@notBefore`/`@notAfter`/`@ana`**

2.3.1. Examples:

* https://history.state.gov/historicaldocuments/frus1914-20v02/d264
```xml
<date notBefore="1917-09-25T00:00:00-05:00" 
  notAfter="1917-09-26T23:00:00-05:00" 
  ana="#date_undated-inferred-from-sibling-dates">
    <hi rend="italic">undated</hi>
</date>
```

* https://history.state.gov/historicaldocuments/frus1950v03/d669
```xml
<date notBefore="1950-04-06T00:00:00-05:00" 
  notAfter="1950-05-26T23:59:59-05:00" 
  ana="#date_undated-inferred-from-document-content"
  >undated</date>
```

***


## Tagging dateline dates in currently published volumes


...


***

[Core text initially drafted by @joewiz, 2017-08-10]
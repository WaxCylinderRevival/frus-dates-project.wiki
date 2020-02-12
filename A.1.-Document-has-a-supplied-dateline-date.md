A *supplied dateline date* is a date printed in the dateline in the original publication.

![](https://user-images.githubusercontent.com/8484286/29376712-7a461578-8287-11e7-9c85-8ebc514029b5.png)


*****


#### A.1.1. For single dates (such as _January 1, 1918_ or _November 2, 1944, 5 p.m._), use **`@when`**

A.1.1.1. Examples:

* https://history.state.gov/historicaldocuments/frus1950v01/d331
```xml
<date when="1950-06-08" calendar="gregorian">June 8, 1950</date>
```

* https://history.state.gov/historicaldocuments/frus1969-76v01/d4
```xml
<date when="1969-04-01" calendar="gregorian"
  ana="#date_imprecise-inferred-from-outside-research"
  >1969</date>
```

* https://history.state.gov/historicaldocuments/frus1969-76ve01/d249
```xml
<date when="1971-01-22T17:27:00+00:00" calendar="gregorian"
  >January 22, 1971, 1727Z</date>
```

* https://history.state.gov/historicaldocuments/frus1862/d226
```xml
<date when="1862-04-14T15:00:00-04:56" calendar="gregorian">
  April 14, 1862—3 p. m.</date>
```

*****


#### A.1.2. For concrete date ranges (such as _December 8-10, 1945_ or _June 3, 1951, 11 a.m.-1 p.m._), use **`@from`/`@to`**

A.1.2.1. Examples:

* https://history.state.gov/historicaldocuments/frus1941-43/d449
```xml
<date from="1943-01-22" to="1943-01-23" calendar="gregorian"
  >January 22–23, 1943</date>
```

* https://history.state.gov/historicaldocuments/frus1955-57v13/d271
```xml
<date from="1957-02-07T15:30:00-05:00" 
  to="1957-02-07T19:30:00-05:00" 
  type="conversation-or-meeting-date" 
  calendar="gregorian">
    February 7, 1957, 3:30–7:30 p.m.</date>
```


*****


#### A.1.3. For imprecise dates for which a single date cannot be determined (such as _May 1921_), use **`@notBefore`/`@notAfter`/`@when`/`@ana`**

A.1.3.1. Examples:

* https://history.state.gov/historicaldocuments/frus1916Supp/d254
```xml
<date notBefore="1915-04-01T00:00:00+00:00" 
  notAfter="1915-04-30T23:59:59+00:00" 
  ana="#date_imprecise-inferred-from-date-rules" 
  when="1915-04" calendar="gregorian">
      <hi rend="italic">April 1915</hi>
</date>
```

* https://history.state.gov/historicaldocuments/frus1964-68v30/d161
```xml
<date notBefore="1966-06-29T00:00:00-04:00" 
  notAfter="1966-06-30T23:59:59-04:00" 
  ana="#date_imprecise-inferred-from-sibling-dates" 
  when="1966-06" calendar="gregorian">June 1966</date>
```

***

**Previous:** [Date Encoding Practices](https://github.com/WaxCylinderRevival/frus-dates-project/wiki/Date-Encoding-Practices) |  **Next:** [A.2. Document does not have a supplied dateline date](https://github.com/WaxCylinderRevival/frus-dates-project/wiki/A.2.-Document-does-not-have-a-supplied-dateline-date)
For undated, imprecisely dated, or misdated _FRUS_ documents, a variety of sources offer clues to the single date or date range of the historical documents. 

## A. Document Header

Generally crafted by compilers at the time of publication, the document header serves as the most authoritative source of information.  When a date, dateTime, or range is present, staffers should defer to the temporal declaration in the `head` in the majority of cases.

```xml
ana="#date_undated-inferred-from-document-head"
```
```xml
ana="#date_imprecise-inferred-from-document-head"
```

### A.1. Examples


***

## B. Document Content

In the absence of a date declaration in the `head`, the content of the historical document or FRUS compiler's footnote may provide explicit or implicit indicators as to the exact date or probable date range in which the document was created.

```xml
ana="#date_undated-inferred-from-document-content"
ana="#date_undated-inferred-from-document-content-and-sibling-dates"
```
```xml
ana="#date_imprecise-inferred-from-document-content"
ana="#date_imprecise-inferred-from-document-content-and-sibling-dates"
```
```xml
ana="#date_apparent-typo-based-on-document-content"
```


### B.1. Examples

***


## C. Dates of Sibling Documents Within the Same Chapter or Subchapter

```xml
ana="#date_undated-inferred-from-sibling-dates"
ana="#date_undated-inferred-from-document-content-and-sibling-dates"
```
```xml
ana="#date_imprecise-inferred-from-sibling-dates"
ana="#date_imprecise-inferred-from-document-content-and-sibling-dates"
```
```xml
ana="#date_apparent-typo-based-on-sibling-dates"
```

### C.1. Examples

***

## D. Document Content and Dates of Sibling Documents Within the Same Chapter or Subchapter

```xml
ana="#date_undated-inferred-from-document-content-and-sibling-dates"
```
```xml
ana="#date_imprecise-inferred-from-document-content-and-sibling-dates"
```

### D.1. Examples


***


## E. Chapter or Subchapter Headings with dates/dateTimes

_FRUS_ volumes covering major international conferences often list date or dateTime of meetings and proceedings in the parent chapter or subchapter of the documents in question.

```xml
ana="#date_undated-inferred-from-chapter-heading">
```

### E.1. Examples


***


## F. Outside Research

```xml
ana="#date_undated-inferred-from-outside-research"
```
```xml
ana="#date_imprecise-inferred-from-outside-research"
```
```xml
ana="date_apparent-typo-based-on-outside-research"
```

### F.1. Examples


***


## G. Logical Rules

```xml
ana="#date_imprecise-inferred-from-date-rules"
```

### G.1. Examples


***


## H. Volume Date Spans

```xml
ana="#date_undated-inferred-from-volume-rules"
ana=="#date_undated-temporarily-inferred-from-volume-rules"
```

### H.1. Examples


***


## I. Document Scan

```xml
ana="#date_undated-inferred-from-document-scan"
```
```xml
ana="#date_imprecise-inferred-from-document-scan"
```
```xml
ana="#date_apparent-typo-based-on-document-scan"
```

### I.1. Examples


***


## J. Editorial Correction or Supplement

```xml
ana="#date_apparent-typo-based-on-document-content"
```

### J.1. Examples
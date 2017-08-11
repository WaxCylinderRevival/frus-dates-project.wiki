## Tagging dateline dates in retrospectively digitized volumes


### Case 1: Document has a supplied dateline date

A *supplied dateline date* is a date printed in the dateline in the original publication. It must be tagged with:

I. **`@when`** (for a single date [yyyy-mm-dd]); or

II. **`@from`/`@to`** (for a date range); or

III. **`@notBefore`/`@notAfter`/`@when`/`@ana`** (for imprecise date [yyyy-mm or yyyy])

   - If the supplied date is imprecise (e.g., the date is only a year or month in a year) and you can determine a more precise date range, record this date range with `@notBefore`/`@notAfter` and the method used for this analysis with `@ana`.


### Case 2: Document does not have a supplied dateline date

An *undated document* is a document whose dateline in the original publication is missing a date or is labeled "undated" or the like. It must be tagged with:

I. **`@when`/`@ana`** (for a single date that **can** be reasonably determined); or

II. **`@from`/`@to`/`@ana`** (for a date range that **can** be reasonably determined); or

III. **`@notBefore`/`@notAfter`/`@ana`** (when the date or date range **cannot** be reasonably determined and thus can only be inferred using less precise methods, such as preceding/following document dates or volume dates).

Record the method used for this analysis with `@ana`.


***


## Tagging dateline dates in currently published volumes


...


***

[Core texted initially drafted by @joewiz, 2017-08-10]
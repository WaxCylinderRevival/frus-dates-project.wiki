The following XPaths may be useful when working in a single volume or across volumes.  To use in oxygenXML:
1. Open the XPath/XQuery Builder [Window -> Show View -> XPath/XQuery Builder].
2. Copy or type the XPath into the XPath/XQuery Builder (eliminate any line breaks, which are rendered below for readability).
3. In the Project pane, select/highlight desired volume(s).
4. Press the RUN (red forward arrow) button to run the XPath across your selections.
5. Results should appear in a new pane at the bottom of your oxygenXML.

## A. Historical Documents

### A.1. To find date candidates in postscripts of historical documents without `date`:

```xml
//div[attribute::type='document']
  [not(attribute::subtype='editorial-note')][not(descendant::date)]
  //postscript[matches(.,'\d{1,2}[(st)(nd)(rd)(th)]*\s+
    (January|February|March|April|May|June|July|August|September|October|November|December)
      ,*\s+\d{4}|
    ((January|February|March|April|May|June|July|August|September|October|November|December)
      \s+\d{1,2}[(st)(nd)(rd)(th)]*,
    \s+\d{4})')]
```

### A.2. To find date candidates in last paragraphs of historical documents without `date`:

```xml
//div[attribute::type='document']
  [not(attribute::subtype='editorial-note')][not(descendant::date)]
  //p[last()][matches(.,'\d{1,2}[(st)(nd)(rd)(th)]*\s+
    (January|February|March|April|May|June|July|August|September|October|November|December),
      *\s+\d{4}|
    ((January|February|March|April|May|June|July|August|September|October|November|December)
      \s+\d{1,2}[(st)(nd)(rd)(th)]*,
    \s+\d{4})')]
```

## B. Attachments

### B.1. To find date candidates in last paragraphs of attachments without `date`:

```xml
//div[attribute::type='document'][not(attribute::subtype='editorial-note')]
  //*[local-name()='attachment'][not(descendant::date)]
  //p[last()][matches(.,

  '\d{1,2}[(st)(nd)(rd)(th)]*\s+(January|February|March|April|May|June|July|August|September|October|November|December),
    *\s+\d{4}|
  ((January|February|March|April|May|June|July|August|September|October|November|December)
    \s+\d{1,2}[(st)(nd)(rd)(th)]*,
  \s+\d{4})')]
```

### B.2. To find date candidates in postscripts of attachments without `date`:

```xml
//div[attribute::type='document'][not(attribute::subtype='editorial-note')]
  //*[local-name()='attachment'][not(descendant::date)]
  //postscript[matches(.,

  '\d{1,2}[(st)(nd)(rd)(th)]*\s+(January|February|March|April|May|June|July|August|September|October|November|December),
    *\s+\d{4}|
  ((January|February|March|April|May|June|July|August|September|October|November|December)
    \s+\d{1,2}[(st)(nd)(rd)(th)]*,
  \s+\d{4})')]
```
## C. Across all FRUS
### C.1. To find `date` without attributes within the _FRUS_ body:

#### C.1.a. Includes `date` containing "undated"
```xml
//date[ancestor::body][not(attribute::*)]
```
#### C.1.b. Does not include `date` containing "undated"
```xml
//date[ancestor::body][ancestor::closer][not(attribute::*)][not(contains(data(.),'undated'))]
```
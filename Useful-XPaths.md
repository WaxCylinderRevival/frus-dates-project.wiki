The following XPaths may be useful when working in a single volume or across volumes.  To use in oxygenXML, enter the XPath into the XPath/XQuery Builder.  Select the volume or volumes across which you want the XPath to run by highlighting the volume(s) in Project pane.  Press the run forward arrow button to run the XPath.

1. To find date candidates in postscripts of historical documents without `date`:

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

2. To find date candidates in last paragraphs of historical documents without `date`:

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
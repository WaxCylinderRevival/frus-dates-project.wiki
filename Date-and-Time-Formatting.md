# ISO 8601

[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) is the international standard for representing dates and times numerically for machine-readability.  This standard can be used by anyone who wants to reduce uncertainty and confusion, especially when communicating or exchanging data internationally.

![](https://user-images.githubusercontent.com/8484286/74294941-85078e80-4d0d-11ea-9577-c27aefb0f6fb.png)

## Expressing Date

### yyyy-mm-dd
[4-digit year] [hyphen] [2-digit month] [hyphen] [2-digit day]

Examples:

* December 31, 1884: 1864-12-31
* June 6, 1951: 1951-06-06
* March 4, 2001: 2001-03-04

## Expressing Date and Time

### yyyy-mm-ddThh:mm:ss
[4-digit year] [hyphen] [2-digit month] [hyphen] [2-digit day] [time separator "T"] [2-digit hours] [2-digit minutes] [2-digit seconds]

Examples:
* 9pm on December 31, 1884: 1864-12-31T21:00:00
* 11:36 am on June 6, 1951: 1951-06-06T11:30:00
* Noon on March 4m 2001: 2001-03-04T12:00:00

![](https://user-images.githubusercontent.com/8484286/74294961-92bd1400-4d0d-11ea-988d-be72dad7a4cf.png)

## Expressing Midnight

### yyyy-mm-ddT00:00:00
[4-digit year] [hyphen] [2-digit month] [hyphen] [2-digit day] [time separator "T"] 00:00:00

Examples:
* Midnight on December 31, 1884: 1864-12-31T00:00:00
* Midnight on June 6, 1951: 1951-06-06T00:00:00
* Midnight on March 4m 2001: 2001-03-04T00:00:00

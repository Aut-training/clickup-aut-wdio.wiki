### Quick Comparative

|| __Jest(Puppeteer)__     | __WDIO(Selenium)__ | 
|---|-------------|------------|
|Installation|Easy|Easy?|
|Slow Motion| Yes             | ?|
|Headless| Yes             | ?|
|Performance| Faster                 | Fast |
|Support/Community| Yes (higher)       | Yes  |
|Chrome| Yes| Yes |
|Firefox| Yes(Prototype 63.0.4)| Yes |
|Internet Explorer| Yes*| Yes  |
|Edge| ?| Yes  |
|Drag/Drop Issue|No (Chrome) | yes |
|Cucumber| ? |Yes*|
|Debugging| ? |Yes*|
|Snapshot|Yes|?|
|CI| Yes | Yes|
|Reporting|Yes|Yes|

### Issues identified when comparing the different tools
* Browser

* Drag/Drop
  * When writing a test cases that moves a card from a state to another state it was identified that WDIO doesn't work.
* Cucumber
  * When writing the test scenarios, specifically the hooks the following issues were identified
    * Issue 1
  * This was not tested with the Jest yet.  
* Debugging
  * With WDIO it was identified the following issues:
    * Issue 1

### Links
https://gziolo.pl/2017/06/17/picking-jest-over-mocha/

https://stackshare.io/webdriverio

https://stackshare.io/jest
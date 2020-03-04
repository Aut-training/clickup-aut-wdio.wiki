### Quick Comparative

|                    |____Jest(Puppeteer)___|___WDIO(Selenium)____|_______________TestCafe_______________|
|--------------------|----------------------|---------------------|--------------------------------------|
| Installation       | Easy                 | Easy                | Easy                                 |
| Slow Motion        | Yes                  | ?                   | Yes                                  |
| Headless           | Yes                  | Yes                 | Yes                                  |
| Performance        | Faster               | Fast                | Fast                                 |
| Support/Community  | Yes*                 | Yes                 | Yes                                  |
| Chrome             | Yes                  | Yes                 | Yes                                  |
| Firefox            | Yes(Prototype 63.0.4)| Yes                 | Yes                                  |
| Internet Explorer  | Yes*                 | Yes                 | Yes                                  |
| Edge               | Yes                  | Yes                 | Yes                                  |
| Drag/Drop Issue    | No (Chrome)          | yes                 | Yes                                  |
| Cucumber           |  Yes                 | Yes*                |                                      |
| Debugging          | ?                    | Yes*                |                                      |
| Snapshot           | Yes                  | Yes*                | Yes                                  |
| CI                 | Yes                  | Yes                 | Yes                                  |
| Reporting          | Yes                  | Yes                 | Yes (not official support for allure)|
| Logger(Built-in)   | ?                    | Yes                 | Yes                                  |

### Issues identified when comparing the different tools
* Browser
  * Firefox - Just works for an specific version
  * Internet Explorer - Needs to review with another application, different than Clickup app.

* Drag/Drop
  * When writing a test cases that moves a card from a state to another state it was identified that WDIO doesn't work.

* Cucumber
  * When writing the test scenarios, specifically the hooks the following issues were identified
    * Timeout message it is not clear, only for cucumber but no information from wdio.
    * AfterTest hook only works with Mocha and Jasmine.

  * This was not tested with the Jest yet.  
* Debugging
  * With WDIO it was identified the following issues:
    * Visual Studio - break point step definition, press F5, when selecting the file it is needed to select the corresponding feature.file - has workaround
    * CLI - debug mode, available only for Mocha and Jasmine.
* Snapshot
  * This method blocked when executing with Allure reporting because the AfterTest hook doesn't work. This is specify as enhancement for cucumber.
    

### Links
https://gziolo.pl/2017/06/17/picking-jest-over-mocha/

https://stackshare.io/webdriverio

https://stackshare.io/jest
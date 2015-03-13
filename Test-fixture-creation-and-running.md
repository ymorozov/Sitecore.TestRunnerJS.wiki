## Creating test file for page under test
By default TestRunnerJS uses convention method for loading tests for page under test.  
**For example:**  
Page under test has following url: `http://sc_instance/sitecore/client/Applications/SampleApp/FirstPage`  
Test folder is located by following path: `sc_website/sitecore/shell/client/Tests`  
By convention TestRunnerJS will load following test file: `sc_website/sitecore/shell/client/Tests/SampleApp/FirstPage.js`  
  
Sometimes it is necessary to have more than one test file for page under test. In this case it is possible to override default convention. To do this just add `sc_testfixture=<testfilename>` query parameter to page url.  
**For example:**  
Page under test has following url: `http://sc_instance/sitecore/client/Applications/SampleApp/FirstPage/Pages/SecondPage`  
Test folder is located by following path: `sc_website/sitecore/shell/client/Tests`  
Query parameter `sc_testfixture` has `additionalTests` value  
TestRunnerJS will load following test file: `sc_website/sitecore/shell/client/Tests/SampleApp/FirstPage/Pages/additionalTests.js`

## Writing first test
TBD

## Using fake server
TBD

## Running test fixture in browser
TBD
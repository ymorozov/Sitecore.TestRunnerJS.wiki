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
Test fixture represents RequireJS module. This module returns boolean value. If module returns undefined or false TesrtRunnerJS will nor run tests from this fixture. It is possible to reference another modules from test fixture. The most used module is sitecore. This module contains all SPEAK related controls and functionality. So the simplest testfixture with one test will have the following form:  
    
    (function () {
      // Define requirejs module for test fixture and inject sitecore dependency 
      define(['sitecore'], function (_sc) {
        
        // Define tests using mocha, sinon and chai
        describe('Another page', function () {
          it('Should load test from ActionTextBox into ResultTextBox on Action button click', function () {
            // arrange
            var expectedText = "Load into Result";
            // Set expected text into action text box
            _sc.app.ActionTextBox.set("text", expectedText);
    
            // act
            // Click ActionButton
            _sc.app.ActionButton.trigger("click");

            // assert
            // Ensure that ResultTextBox contains expected value
            expect(_sc.app.ResultTextBox.get("text")).to.equal(expectedText);
          });
        });

        // Return true to enable test running for this fixture, false or undefined will turn this test fixture off
        return true;
      });
    })();

## Using fake server
TBD

## Running test fixture in browser
TBD
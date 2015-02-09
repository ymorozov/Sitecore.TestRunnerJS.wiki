# Visual Studio installation
1. Install TestRunnerJS nuget package into Sitecore Web Project using Package Manager Console:  
`Install-Package Sitecore.TestRunnerJS `  
This command will download the package and copy all necessary files into specified project.
2. Create folder for integration JS test fixture files in your project if it is not already exist.  
By default TestRunnerJS expects that test fixture folder is located by following path: `/sitecore/TestRunnerJS/tests`  
Default path can be easily changed by changing `TestRunnerJS.RootTestFixturesFolder` setting that is located in `App_Config\Include\Sitecore.TestRunnerJS.config` but it is highly recommended not to edit default setting values in this config and override them in your custom sitecore config instead.

# Installation on CI server
1. Install PhantomJS nuget package
2. Install Sitecore.TestRunnerJS nuget package
3. Copy runner files from package tools folder to website folder
4. Update path to the test fixtures folder if necessary
5. Run test fixtures using PhantomJS.exe using following command:  
`phantomjs.exe loader.js deployed_instance_name app_name report.js [TIMEOUT]`  
  
Where:  
* phantomjs.exe - path to phantomjs executable from PhantomJS package
* loader.js - path to phantomjs test loader.js javascript file that is located in `\sitecore\TestRunnerJS\assets` folder on deployed instance
* deployed_instance_name - name of your deployed instance
* app_name - name of your SPEAK application
* report.js - path to console output report generator that is located in `\sitecore\TestRunnerJS\assets` folder on deployed instance
* TIMEOUT - optional value of test fixture load timeout in milliseconds. Can be big due to deployed instance warmup on first requests

Powershell example of deploy script:  
    
    $instanceName = "sitecore8"
    $instancePath = "c:\inetpub\wwwroot\$instanceName"
    $websitePath = "$instancePath\website"
    $toolsPath = "$instancePath\tools"
    
    # Install PhantomJS from nuget into tools folder
    # Install Sitecore.TestRunnerJS from nuget into tools folder
    
    $phantomPath = "$toolsPath\PhantomJS\tools\phantomjs\phantomjs.exe"
    Copy-Item -Path "$toolsPath\Sitecore.TestRunnerJS\tools\*" -Destination "$websitePath" -recurse -Force
    
    $phantomScriptsFolderPath = "$websitePath\sitecore\TestRunnerJS\phantom"
    $loaderPath = "$phantomScriptsFolderPath\loader.js"
    $reportPath = "$phantomScriptsFolderPath\report.js"

    &$phantomPath $loaderPath $instanceName 'myapplication' $reportPath 180000

    if (!$?) { throw "Failures reported in javascript integration tests." }`
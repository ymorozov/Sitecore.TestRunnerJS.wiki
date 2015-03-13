# Visual Studio installation
1. Install TestRunnerJS nuget package into Sitecore Web Project using Package Manager Console:  
`Install-Package Sitecore.TestRunnerJS `  
This command will download the package and copy all necessary files into specified project.
2. Create folder for integration JS test fixture files in your project if it is not already exist.  
By default TestRunnerJS expects that test fixture folder is located by following path: `/sitecore/TestRunnerJS/tests`  
Default path can be easily changed by changing `TestRunnerJS.RootTestFixturesFolder` setting that is located in `App_Config\Include\Sitecore.TestRunnerJS.config` but it is highly recommended not to edit default setting values in this config and override them in your custom sitecore config instead.
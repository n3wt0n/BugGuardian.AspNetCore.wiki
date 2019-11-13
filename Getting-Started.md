# Getting Started
**BugGuardian.AspNetCore** is the official *BugGuardian* extension for integrating it into your ASP.NET Core web application..

It automates the process of handling unhandled exceptions allowing to report them as Bug or Task work item to Team Project hosted on *Azure DevOps, Azure DevOps Server and Team Foundation Server 2015, 2017, 2018*.

To know more about *BugGuardian* take a look at [its documentation](https://github.com/n3wt0n/BugGuardian/wiki).

## ## Middleware
**BugGuardian.AspNetCore** provides two different Middlewares to automatically intercept unhandled exception:

+ BugGuardianBugMiddleware: it reports the unhandled exception as Bug
+ BugGuardianTaskMiddleware: it reports the unhandled exception as Task

See the [[Configuration]] page to know more about them.  
See the [[Parameters Configuration]] page to know how to store the needed configuration parameters in the appsettings.json file
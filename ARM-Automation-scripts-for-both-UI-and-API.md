
# Created ARM Automation scripts for both UI and API

## Time Est. : ~2 hours
## Time Actual: ~18 hours

[Link to my pull request](https://github.com/MerryFairyTalesAD440/Builds/pull/21)

I started by downloading the template from Azure and ended up splitting the templates into api and ui.

I followed some of what we did in class and used the videos on canvas as reference having the Ui template create both the necessary resources and the API creating 4.

I ran into some problems with my template as I was editing and found that `-Debug` in the powershell script invaluable because the default invalid template messages aren't very good and locating the problem.

I encountered a bug that if one of the parameters is `name` when you spin up a function app that is actually already taken so it asks you to enter a `nameFromTemplate` meaning it just wants you to rename your name in powershell.  To get around this I had to rename that key to apiname in the parameters. 
[Here is a link to this bug/issue on github.](https://github.com/Azure/azure-powershell/issues/2278).

I am still currently using the parameters file and fixed the location issues that Toddy had brought up in our code review on the off week.  I need to spend more time with these to really get a better idea of how everything interacts.

Currently the only thing you need to enter in powershell is the subscription ID, resource group location, and name of dev/name of enviroment.

Currently the scripts are on [my sprint 2 branch on github](https://github.com/MerryFairyTalesAD440/Builds/tree/clint_sp2_branch/DevOpsroot/Automation_Scripts).
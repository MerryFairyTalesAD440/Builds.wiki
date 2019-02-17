## Time Estimated: ~5 hours
## Time Total: ~ 7 hours

After many hours of figuring out how to create a Travis CI pipeline to Azure Functions, a breakthrough occurred when Clint found a .travis.yml configuration that actually enabled deploying to Azure Functions through Travis CI. 

It took almost an hour to figure out where to find the credentials needed for the .travis.yml file in Azure, but with guidance from Clint it was figured out. Took about 15 minutes to find the credentials and hide them as environmental variables in Travis CI. 

The remainder time has been spent trying to understand the contents of the .travis.yml file, how it connects to Azure Functions, and how the API team will trigger it to deploy their material.
 
Essentially what this file does is install a lot of resources in order to properly deploy to Azure web apps. We discovered you can access Azure Functions by deploying through Azure Web Apps. The deployment features will deploy to the proper Azure resource based on the branch being committed to in Github. The branch differentiation depends on the site name provided. These site name are the names of the resource groups being deployed to, and these values are securely stored in Travis CI's enivronmental variables.

The tentative "final" .travis.yml file is in my branch here: https://github.com/MerryFairyTalesAD440/API/blob/ryan_travis_ci/.travis.yml
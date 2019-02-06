## Time Estimated: ~5 hours
## Time Total: ~ 7 hours

After many hours of figuring out how to create a Travis CI pipeline to Azure Functions, a breakthrough occurred when Clint found a .travis.yml configuration that actually enabled deploying to Azure Functions through Travis CI. 

It took almost an hour to figure out where to find the credentials needed for the .travis.yml file in Azure, but with guidance from Clint it was figured out. Took about 15 minutes to find the credentials and hide them as environmental variables in Travis CI. 

The remainder time has been spent trying to understand the contents of the .travis.yml file, how it connects to Azure Functions, and how the API team will trigger it to deploy their material. 

The tentative "final" .travis.yml file is in my branch here: https://github.com/MerryFairyTalesAD440/API/blob/ryan_travis_ci/.travis.yml
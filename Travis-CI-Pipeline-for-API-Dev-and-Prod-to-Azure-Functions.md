## Time Estimated: ~5 hours
## Time Total: ~ 7 hours

After many hours of figuring out how to create a Travis CI pipeline to Azure Functions, a breakthrough occurred when Clint found a .travis.yml configuration that actually enabled deploying to Azure Functions through Travis CI. 

It took almost an hour to figure out where to find the credentials needed for the .travis.yml file in Azure, but with guidance from Clint it was figured out. Took about 15 minutes to find the credentials and hide them as environmental variables in Travis CI. 

Here are the specifics of the travis.yml file for **our** use case:

Language - This is the language of the environment that your Travis build will deploy in, see the [Travis documentation](https://docs.travis-ci.com/user/languages/) for a list of supported languages.  If your language is not supported you can use the generic or minimal option. 

Services - By default Travis will not deploy any services to conserve RAM, you must manually tell it what services to deploy **if you need them** they are not required.  In our case it was necessary to place docker as a service we need running in conjunction with our Travis deployment.

 


 
Essentially what this file does is install a lot of resources in order to properly deploy to Azure web apps. We discovered you can access Azure Functions by deploying through Azure Web Apps. The deployment features will deploy to the proper Azure resource based on the branch being committed to in Github. The branch differentiation depends on the "site name" provided, which is the name of the target resource group. These values are securely stored in Travis CI's environmental variables.

The tentative "final" .travis.yml file is in my branch here: https://github.com/MerryFairyTalesAD440/API/blob/ryan_travis_ci/.travis.yml
## Time Estimated: ~5 hours
## Time Total: ~ 7 hours

After many hours of figuring out how to create a Travis CI pipeline to Azure Functions, a breakthrough occurred when Clint found a .travis.yml configuration that actually enabled deploying to Azure Functions through Travis CI. 

It took almost an hour to figure out where to find the credentials needed for the .travis.yml file in Azure, but with guidance from Clint it was figured out. Took about 15 minutes to find the credentials and hide them as environmental variables in Travis CI. 

### The Basics

A travis.yml file is used to specify elements that are deployed when your travis.yml file builds.  See [this](http://blog.tgrrtt.com/exploring-the-travisci-configuration-file) link for more information.

Here are the specifics of the travis.yml file for **our** use case:

* Language - This is the language of the environment that your Travis build will deploy in, see the [Travis documentation](https://docs.travis-ci.com/user/languages/) for a list of supported languages.  If your language is not supported you can use the generic or minimal option. 

* Services - By default Travis will not deploy any services to conserve RAM, you must manually tell it what services to deploy **if you need them** they are not required.  In our case it was necessary to place docker as a service we need running in conjunction with our Travis deployment.  See more [here](https://docs.travis-ci.com/user/database-setup/).

* Add ons - This is one way to install packages for our build (as you would in a linux CLI).  There are many options you can configure here.  APT sets the repository for your build in our case we specified the packages sources with the line

_sourceline: deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-trusty-prod trusty main
     key_url: https://packages.microsoft.com/keys/microsoft.asc_ 

We then use **Packages** to install simple packages that do not require a source link

Also with in this section is the **before install** option.  As it states it will install required elements before your build is deployed.  In our case it was necessary to specify several packages for use after deployment.  For more information see [here](https://docs.travis-ci.com/user/installing-dependencies/).

* Script - This by default will deploy a test script, in our case it was necessary to specify another script. (need more info)

* Deploy - This section sets the deployment parameters after your packages have been installed.  In other words the instructions for how your configuration deploys.  Lets go over the sub sections for our script

Skip cleanup- This is set to True so that Travis CI will not reset our working directory and delete changes made during the build.

Provider - Self exclamatory, the provider of our services which in this case is Azure web apps

Site - This tells it which site to deploy to. **Note** you will want to make this a variable as you may not want your site name to be visible in your Travis configuration file.  In this instance we used Travis configuration to label our site as the variable _AZURE_PROD_SITENAME_

On- This tells it where to deploy on in our case we specified another sub section **branch** since we are using github for deployment, we then set the branch to master.  This is the branch it will deploy from.

The rests of the file contains duplicate information minus one change made to the **branch** sub section that tells the file not only to deploy on master but the development branch as well 


Essentially what this file does is install a lot of resources in order to properly deploy to Azure web apps. We discovered you can access Azure Functions by deploying through Azure Web Apps. The deployment features will deploy to the proper Azure resource based on the branch being committed to in Github. The branch differentiation depends on the "site name" provided, which is the name of the target resource group. These values are securely stored in Travis CI's environmental variables, along with a username and password for the specific resource being targeted.

The tentative "final" .travis.yml file is in my branch here: https://github.com/MerryFairyTalesAD440/API/blob/ryan_travis_ci/.travis.yml
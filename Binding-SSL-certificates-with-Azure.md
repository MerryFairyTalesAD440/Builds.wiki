# Introduction

## In this article we will discuss binding an SSL to a domain using Azure.

The quick:

Depending on your tier of hosting you may already have an option to automatically bind an SSL to your app, see this link:

https://docs.microsoft.com/en-us/cli/azure/webapp/config/ssl?view=azure-cli-latest#az-webapp-config-ssl-bind

This is a link that will issue you a free certificate and key:

https://certbot.eff.org/

The long:

In our instance the objective is to bind the SSL certificate to the endpoint of the function that will transfer data from an authorized admin to the back end database that stores the files in Azure.  This will ensure that the data is secure during the transfer process and that no malicious parties are attempting to access our data on either end.  First we will need to create a function in Azure, in production this would be the primary function for transferring the data.  Here is an example function:

   ![](https://portal.azure.com/#blade/WebsitesExtension/FunctionsIFrameBlade/id/%2Fsubscriptions%2F9f4dcf43-aa06-457b-b975-f0216baef20d%2FresourceGroups%2Fad440-api-dev-rg%2Fproviders%2FMicrosoft.Web%2Fsites%2Fad440devfunction)

During the configuration of the function you will need to create two things, one a custom domain with SSL binding and two, an valid .pfx file (the certificate).  This certificate can be configured in the SSL certificates section of your function (note: you must have configured this setting properly during the initial creation of the function).  Your custom domain is where your content is being hosted, when someone requests data from your site their (browser?) will ask for a valid approved certificate from your domain.  From Azure documentation:

_Bindings let you specify which certificate to use when responding to requests to a specific hostname over HTTPS. SSL Binding requires valid private certificate (.pfx) issued for the specific hostname._ 

In order to complete this step you must register your Azure application with AzureAD.  See this link:

https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal

A summary:

You must first have an application to register, then you register the application with Azure by selecting App registrations>New application registration.  You will notice next to new application registration there is an option to configure endpoints as well.  This is where we would tie the registration to the endpoint of our data retrieval function previously discussed.  You would then assign that function (application) a role via Azure Active directory.  This would give the function the appropriate permissions to access data from other Azure RGs and, if you configured everything correctly, would also ensure secure data transfer via HTTPS via the certificate that you generated and bound to the same function that you just gave permissions.   

____ 

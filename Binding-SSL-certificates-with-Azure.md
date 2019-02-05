# Introduction

## In this article we will discuss binding an SSL to a domain using Azure.

The quick:

Depending on your tier of hosting you may already have an option to automatically bind an SSL to your app, see this link:

https://docs.microsoft.com/en-us/cli/azure/webapp/config/ssl?view=azure-cli-latest#az-webapp-config-ssl-bind

This is a link that will issue you a free certificate and key:

https://certbot.eff.org/

The long:

In our instance the objective is to bind the SSL certificate to the endpoint of the function that will transfer data from an authorized admin to the back end database that stores the files in Azure.  This will ensure that the data is secure during the transfer process and that no malicious parties are attempting to access our data on either end.  First we will need to create a function in Azure, in production this would be the primary function for transferring the data.  He is an example function:

   ![](https://portal.azure.com/#blade/WebsitesExtension/FunctionsIFrameBlade/id/%2Fsubscriptions%2F9f4dcf43-aa06-457b-b975-f0216baef20d%2FresourceGroups%2Fad440-api-dev-rg%2Fproviders%2FMicrosoft.Web%2Fsites%2Fad440devfunction)



#Binding Static web pages stored in Blobs in Azure with custom domains

Note: before all of this you must have a DNS!  Please see ([here] (https://github.com/MerryFairyTalesAD440/Builds/wiki/Binding-SSL-certificates-with-Azure)) for more information.

In our instance we are unable to bind a custom domain to our static web page because the page is called via an azure function and the code for it is stored in a blob.  See ([this] (https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website)) documentation from Azure for more information.  In order to bind an SSL cert to our page then we must use the CDN (content delivery network).  See ([this] (https://docs.microsoft.com/en-us/azure/storage/blobs/storage-https-custom-domain-cdn)) from Azure.

Browse to your endpoint (in our case the blob storage that contains our web content in the $web directory).  You will need to associate your custom domain with this endpoint, use the CDN profile page in Azure.  Once in the CDN profile page browse to custom domain.  There you will find your endpoint, this will be what you point to when altering your custom domains CNAME to point to a particular endpoint.  If you are using a custom domain (as we are) make sure you select put the domain and sub domain of your website in the appropriate field.  Then select _add_.   

Now you will need to create a CNAME in your custom domains host configuration (see you custom domains host documentation for info on how to do that).  Once you have created your CNAME use the endpoint you found in your CDN profile page>custom domain and place that in the _points to_ section of your hosting websites configuration settings.

You have now mapped your endpoint to the your custom domain using CDN.

Next we will add HTTPS to our custom domain which is very similar to what we have done above. 
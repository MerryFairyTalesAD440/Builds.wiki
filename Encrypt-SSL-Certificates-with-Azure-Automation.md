# How to Encrypt SSL Certificates with Azure Automation

1. Log into the Microsoft Azure portal

2. You can use the search box to find “Automation account”

3. Add a name, subscription, resource group and location. As you can see on the picture
below, I’ve used “automation” both for the name and the resource group field

4. Then wait until the implementations that you have started are completed, and you will have
at your disposal an Azure Automation account and we’ll be ready to move on.


# GetSSL-LetsEncrypt  1.4.3 (script)

1. Install script via powershell 

> Install-Script -Name GetSSL-LetsEncrypt -RequiredVersion 1.4.3

This script can also be deployed automatically. 

here is the link: https://www.powershellgallery.com/packages/GetSSL-LetsEncrypt/1.4.3/


[Here](http://encamina.com/articulos_tecnicos/english/How_to_generate_Lets_Encrypt_SSL_Certificates_with_Azure_Automation.pdf) is a very detailed steps to getting this done. 



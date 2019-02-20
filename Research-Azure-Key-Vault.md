## Estimated time: ~ 3 hours
## Time spent: ~ 7 hours

https://docs.microsoft.com/en-us/azure/key-vault/key-vault-whatis

Azure Key Vault is a tool for securely storing and accessing secrets. A secret is anything that you want to tightly control access to, such as API keys, passwords, or certificates.

Three main methods for authentication with Key Vault:

1. Using managed identities for Azure resources (Recommended and Best Practice) 
2. Using Service Principal and Certificate
3. Using Service Principal and Secret(not preferred option) 

https://docs.microsoft.com/en-us/azure/key-vault/quick-create-portal
Can set and retrieve secrets using CLI, Powershell, Portal, .NET, and Node.js.
Once you have permission to access the Key Vault, you can use the following commands in Azure CLI to set a key and check its value:
* az keyvault secret set --vault-name "Contoso-Vault2" --name "ExamplePassword" --value "hVFkk965BuUv"
* az keyvault secret show --name "ExamplePassword" --vault-name "Contoso-Vault2"

https://docs.microsoft.com/en-us/azure/key-vault/key-vault-group-permissions-for-apps
Access to Key vault can be given to AAD groups.

https://docs.microsoft.com/en-us/azure/key-vault/tutorial-net-create-vault-azure-web-app#open-and-edit-the-solution
The above link shows example code to have in a webapp to retrieve secrets.

https://docs.microsoft.com/en-us/azure/key-vault/key-vault-key-rotation-log-monitoring
The provided link is for further along after a Key Vault is set up with the proper authorization and app access.

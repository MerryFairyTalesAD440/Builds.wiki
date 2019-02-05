
# Created Travis CI pipeline to Azure Storage

# Create Travis pipeline to upload to azure storage. 

## Time Est. : ~5 hours
## Time Actual: ~12 hours

I connected Travis CI to [a repo on my personal github](https://github.com/cjshaw/cloud-prac-storage-2349).  My process to start was a little all over the place.  I'd never personally done this and there's not consistent documentation on connecting to Azure except for Azure Web Apps.

I found some of the "official" Azure python libraries on [github.com/azure](https://github.com/Azure/azure-storage-python) that would hook into Travis CI but the setup.py wasn't available in the root.  I wasn't sure how to point Travis CI to the particular folder in the .travis.yml so I ended up using another library that added more functionality and used the same libraries at [github.com/Azure/azure-multiapi-storage-python](github.com/Azure/azure-multiapi-storage-python) where the setup.py was exposed in the root.

Once I was able to install the azure libraries, I found a [quick start guide on Microsoft's website](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python).  From there I was easily able to edit the [Python script](https://github.com/cjshaw/cloud-prac-storage-2349/blob/master/script.py) to only upload to azure.

I then went back and revoked access to the hard coded keys I was using to connect to Azure storage.  I then hid the username and access key in Travis CI environmental variables and edited the [.travis.yml](https://github.com/cjshaw/cloud-prac-storage-2349/blob/master/.travis.yml) accordingly.

### NOTE: Currently I am only uploading a single file to BLOB storage.  If we decide to go with file(which makes sense), I can easily use the same Python libraries to use Azure File Storage instead. 

### Likewise, I'm assuming I need to edit the script to upload all new files and probably ignore replacing files?  This I'm not sure on this and will follow up in class today and edit the script accordingly.
# MS Azure Blob Storage

Can be used to store any kind of data and access it from anywhere over the API call.

In Azure data lake, each piece of data is called "blob", they can be viewed [here](https://portal.azure.com/?l=en.en-us#view/Microsoft_Azure_Storage/ContainerMenuBlade/~/overview/storageAccountId/%2Fsubscriptions%2F4b270983-6ef4-466b-add5-7ba80df978e3%2FresourceGroups%2Fblob-storage-all-data%2Fproviders%2FMicrosoft.Storage%2FstorageAccounts%2Fopenedualldata/path/alldatastorage/etag/%220x8DAACCE42DEB5F3%22/defaultEncryptionScope/%24account-encryption-key/denyEncryptionScopeOverride~/false/defaultId//publicAccessVal/None)


## Accessing data using SAS managed key (pure REST API)

[Full API Specification](https://learn.microsoft.com/en-us/rest/api/storageservices/blob-service-rest-api)

The key needs to be obtained from Mascha

- list blobs (e.g. files):

```bash
curl -X GET -H "x-ms-version:2021-08-06" -H "x-ms-date:$(date -Ru | sed 's/\+0000/GMT/')" 'https://openedualldata.blob.core.windows.net/alldatastorage?restype=container&comp=list&<key_from_mascha>'
```

- create a new blob (e.g. files):

```bash
curl -X PUT -H "x-ms-version:2021-08-06" -H "x-ms-date:$(date -Ru | sed 's/\+0000/GMT/')" -H "Content-Type:image/jpg" -F "image=@DSC08114.JPG" -H "x-ms-blob-type:BlockBlob" 'https://openedualldata.blob.core.windows.net/alldatastorage/DSC08114.JPG?<key_from_mascha>'
```

## Using azure-cli

For those who registered in our common Azure Cloud

- [Install the cli](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)

- [Sign in](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli)

- [Accessing blobs over the cli](https://learn.microsoft.com/en-us/cli/azure/storage/blob?view=azure-cli-latest)

Example: list blobs

```bash
az storage account show-connection-string --name openedualldata
az storage blob list -c alldatastorage --connection-string "<connection string>"
```

## Using SDKs

These are libraries which one install, depending on the preferred programming language. I can create further description on demand for example for Python or for Go

# Master VM

For now all other ingrastructer will be set up in one ´docker-compose´ on a Master VM. Also there you can run any of your services.
The machine now is very small, once you feel it does not keep up, let me know, I will enlarge it.

## Connecting over ssh

- Send mascha your public [ssh key](https://www.ssh.com/academy/ssh/keygen)

- run `ssh azureuser@4.231.57.204`

# Postgres

This is our own postgres database. To connect to it use your favotite database viewer and connect using the following settings:

```bash
host: 4.231.57.204
port: 2345
user: postgres
pw: vfifif
db: openedub
```

# Ontology tools

The most useful what I have found so far is this comment: https://stackoverflow.com/a/29386030/7635884
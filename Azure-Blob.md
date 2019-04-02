# Using Azure Blob with PAI

User could mount Azure Blob as external storage within job container, for both input and output.
And also, please be awaring the [Limitations](#Limitations).

Table of Content.

1. [Prerequisites](#Prerequisites)
1. [How it works](#How-it-works)
1. [Example and explanation](#Example-and-explanation)
1. [Limitations](#Limitations)
1. [FAQ](#FAQ)

## Prerequisites

1. Job image should have [azure-storage-fuse](https://github.com/Azure/azure-storage-fuse) installed.
1. Azure storage account credentials, i.e., AZURE_STORAGE_ACCOUNT and AZURE_STORAGE_ACCESS_KEY. Please refer to the page [storage account manage](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-manage).

## How it works

Everything is done within job container:

1. Run some scripts mounting Azure Blob as a [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) file system in the container.
2. Now, Azure Blob cound be read from the `mount point` in the container. Any update under the `mount point` would be write back to Azure Blob.

## Example and explanation

Please replace `YOUR_AZURE_STORAGE_ACCOUNT`. `YOUR_AZURE_STORAGE_ACCESS_KEY` and `YOUR_BLOB_CONTAINER_NAME` with your own.

```json
{
  "jobName": "azure-blob-read-write-demo",
  "image": "ubuntu:16.04",
  "taskRoles": [
    {
      "name": "mount",
      "taskNumber": 1,
      "cpuNumber": 1,
      "memoryMB": 32768,
      "command": "apt-get update && apt-get install apt-transport-https wget -y && wget https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb && dpkg -i packages-microsoft-prod.deb && apt-get update && apt-get install blobfuse fuse -y && mkdir -p /azblob /mnt/blobfusetmp && export AZURE_STORAGE_ACCOUNT=YOUR_AZURE_STORAGE_ACCOUNT && export AZURE_STORAGE_ACCESS_KEY=YOUR_AZURE_STORAGE_ACCESS_KEY && blobfuse /azblob -o attr_timeout=240 -o entry_timeout=240 -o negative_timeout=120 --container-name=YOUR_BLOB_CONTAINER_NAME --tmp-path=/mnt/blobfusetmp --file-cache-timeout-in-seconds=120 && sleep infinity"
    }
  ]
}
```

The `command` scripts include 3 parts:

1. Install azure-storage-fuse: `apt-get update && apt-get install apt-transport-https wget -y && wget https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb && dpkg -i packages-microsoft-prod.deb && apt-get update && apt-get install blobfuse fuse -y`
1. Mkdir and mount Azure Blob: `mkdir -p /azblob /mnt/blobfusetmp && export AZURE_STORAGE_ACCOUNT=YOUR_AZURE_STORAGE_ACCOUNT && export AZURE_STORAGE_ACCESS_KEY=YOUR_AZURE_STORAGE_ACCESS_KEY && blobfuse /azblob -o attr_timeout=240 -o entry_timeout=240 -o negative_timeout=120 --container-name=YOUR_BLOB_CONTAINER_NAME --tmp-path=/mnt/blobfusetmp --file-cache-timeout-in-seconds=120`
1. Run user task: `sleep infinity`

Refer to the [Install azure-storage-fuse](#https://github.com/Azure/azure-storage-fuse/wiki/1.-Installation) and [Mount Azure Blob](#https://github.com/Azure/azure-storage-fuse#usage) for more details.

## Limitations

Please care the size of your blob! Job would crash if the `--tmp-path` can't hold the whole blob.

Refer to the [azure-storage-fuse limitations](#https://github.com/Azure/azure-storage-fuse#current-limitations).

## FAQ

### 1. Why is the file open/close slow?

When open/close the mounted blob, the whole blob would be download under `--tmp-path`, it takes time.

### 2. Why is it slow even open the blob file the second time? It's not using the cache.

The cache have a life period, it's only kept for `--file-cache-timeout-in-seconds` after the file has be closed. For better performance, you could chanage it to a very large value.

### 3. When would my file be updated to Azure Blob?

The file `close` would block until it's uploaded to Azure Blob.

# UPLOADING TO BUCKET 

## How to upload a big file

### Via GSUTILS

if GSUTILS is not installed, then follow these steps:

- follow these [steps](https://cloud.google.com/storage/docs/gsutil_install#deb) to install GSUTILS
- After entering `gcloud init`, they will ask: `Do you want to configure Google Compute Engine (https://cloud.google.com/compute) settings (Y/n).`
Just hit `n`

if it is installed, just do:

`gsutil cp [LOCAL_OBJECT_LOCATION] gs://[DESTINATION_BUCKET_NAME]/`

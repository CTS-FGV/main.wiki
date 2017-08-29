## Uploading to Bucket

### Via GSUTILS

if GSUTILS is not installed, start here:

-  [install](https://cloud.google.com/storage/docs/gsutil_install#deb) GSUTILS
- after entering `gcloud init`, they will ask: `Do you want to configure Google Compute Engine (https://cloud.google.com/compute) settings (Y/n).`
Just hit `n`

if it is installed, just do:

`gsutil cp [LOCAL_OBJECT_LOCATION] gs://[DESTINATION_BUCKET_NAME]/`

if your file is very large (>150M), try a parallel upload:

`gsutil -o GSUtil:parallel_composite_upload_threshold=150M cp [LOCAL_OBJECT_LOCATION] gs://[DESTINATION_BUCKET_NAME]/`

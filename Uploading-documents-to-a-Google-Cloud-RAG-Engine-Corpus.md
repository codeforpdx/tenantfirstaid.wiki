First, when logged in to [Google Cloud Console](https://console.cloud.google.com/) as a user in the `tenantfirstaid.com` organization, navigate to the Google Cloud Storage Buckets page ([found here](https://console.cloud.google.com/storage/browser?authuser=1&project=tenantfirstaid&prefix=&forceOnBucketsSortingFiltering=true&bucketType=live)). For TFA, the bucket is called "tenantfirstaid".

<img alt="Screenshot 2026-02-20 at 4 29 58 PM" src="https://github.com/user-attachments/assets/652183a2-07f0-4c75-a098-a46d99b74e24" />

Find the bucket you want to upload to and click to access it. Then, click the "Upload" dropdown and select "Upload Files" to upload new documents.

<img alt="Screenshot 2025-09-01 193458" src="https://github.com/user-attachments/assets/a00e9432-98f8-4335-be8d-89f813a0e270" />

Now navigate to the RAG Engine page, [found here](https://console.cloud.google.com/vertex-ai/rag/corpus?authuser=1&project=tenantfirstaid). Click the corpus you want to add to (for TFA, called "tenantfirstaid").

<img alt="image" src="https://github.com/user-attachments/assets/77c677e0-d866-4083-87c2-670797b2c927" />

Now click the "Import Data" button to add the file you just uploaded, and use the "Import from Google Cloud Storage" option. That's it!"

<img alt="image" src="https://github.com/user-attachments/assets/27d8d617-25d0-4156-9837-d52ecc0dcd74" />

To update cloud app to serve any new documents, we'll also need to update the relevant metadata.jsonl file which adds metadata to our documents.

The JSONL file should have the following example structure referencing 2 files in the bucket:

```JSONL
{"id": "ors090", "content": {"mimeType": "text/plain", "uri": "gs://<bucket_name>/ORS090.txt"}, "structData": {"city": "null", "state": "or"}}
{"id": "pcc3001", "content": {"mimeType": "text/plain", "uri": "gs://<bucket_name>/PCC30.01.txt"}, "structData": {"city": "portland", "state": "or"}}
```

For every new document uploaded, add another line to JSONL. The "mineType" should follow the specific file type like "text/plain" for TXT files. "structData" serves as metadata for the Data Store

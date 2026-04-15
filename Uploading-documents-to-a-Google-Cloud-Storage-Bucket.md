First, when logged in to [Google Cloud Console](https://console.cloud.google.com/) as a user in the `tenantfirstaid.com` organization, navigate to the Google Cloud Storage Buckets page ([found here](https://console.cloud.google.com/storage/browser?authuser=1&project=tenantfirstaid&prefix=&forceOnBucketsSortingFiltering=true&bucketType=live)). For TFA, the bucket is called "tenantfirstaid".

<img alt="Screenshot 2026-02-20 at 4 29 58 PM" src="https://github.com/user-attachments/assets/652183a2-07f0-4c75-a098-a46d99b74e24" />

Find the bucket you want to upload to and click to access it. Then, click the "Upload" dropdown and select "Upload Files" to upload new documents.

<img alt="Screenshot 2025-09-01 193458" src="https://github.com/user-attachments/assets/a00e9432-98f8-4335-be8d-89f813a0e270" />

| ⚠️ Beware of [mojibake](https://en.wikipedia.org/wiki/Mojibake) - ensure that the files are clean ASCII files |
| --- |
| What the encoding is: â€™ is the UTF-8 byte sequence for the Unicode right single quotation mark (', U+2019) being misread as Windows-1252/Latin-1. So hours' → hoursâ€™, landlord's → landlordâ€™s, etc. The curly apostrophes in the source document got double-encoded somewhere in the pipeline.|
| Why it would cause RAG to fail on this rule:
The mojibake only corrupts the apostrophes, so the key words — "fifth day", "rental period", "week-to-week" — are all plain ASCII and still present. Semantic retrieval would likely still surface this passage. However, once retrieved, the LLM receiving garbled text like landlordâ€™s intention alongside a rule about specific days could: (a) Treat the passage as low-confidence or corrupted and hedge rather than apply the rule firmly (b) Have the passage score lower in retrieval because the embedding of garbled text differs from a clean query |
| The stronger explanation is probably that the garbled text erodes the LLM's confidence in the retrieved passage, causing it to hedge ("consult a lawyer") rather than apply the fifth-day rule definitively — which is exactly the behavior a STOPGAP in the system prompt is designed to correct. |


Now navigate to the RAG Engine page, [found here](https://console.cloud.google.com/vertex-ai/rag/corpus?authuser=1&project=tenantfirstaid). Click the corpus you want to add to (for TFA, called "tenantfirstaid").

<img alt="image" src="https://github.com/user-attachments/assets/77c677e0-d866-4083-87c2-670797b2c927" />

Now click the "Import Data" button to add the file you just uploaded, and use the "Import from Google Cloud Storage" option. That's it!"

<img alt="image" src="https://github.com/user-attachments/assets/27d8d617-25d0-4156-9837-d52ecc0dcd74" />

The current system relies on a structured JSONL file, metadata.jsonl, to add metadata such as "city" and "state" to our documents (see example below). It follows the format documented in: https://docs.cloud.google.com/generative-ai-app-builder/docs/prepare-data#storage-unstructured

```JSONL
{"id":"ORS090","structData":{"city":"null","state":"or"},"content":{"mimeType":"text/plain","uri":"gs://<source_bucket>/ORS090.txt"}}
{"id":"ORS105","structData":{"city":"null","state":"or"},"content":{"mimeType":"text/plain","uri":"gs://<source_bucket>/ORS105.txt"}}
{"id":"PCC30_01","structData":{"city":"portland","state":"or"},"content":{"mimeType":"text/plain","uri":"gs://<source_bucket>/PCC30.01.txt"}}
```
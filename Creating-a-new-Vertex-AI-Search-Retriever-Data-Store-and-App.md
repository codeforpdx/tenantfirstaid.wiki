To create a new data store for Tenant First Aid, we'll need to create a new data store on Google Cloud and a new app to connect it to.

Step 0: Go to Tenant First Aid's Google Cloud console: https://console.cloud.google.com/welcome?project=tenantfirstaid (requires Google Cloud access, see maintainers)

Step 1: Upload documents to Google Cloud storage.

Step 1.5: Locate AI Applications in Search bar
<img alt="image" src="https://github.com/user-attachments/assets/5340d79c-7112-4936-9146-97be9ab91391" />

Step 2: Navigate to Apps from AI Applications and click create app.

<img alt="image" src="https://github.com/user-attachments/assets/8b95c5a0-4459-486b-9851-5dbb1e3392f1" />

Step 3: Select Type as Custom search (general).

<img alt="image" src="https://github.com/user-attachments/assets/e4d8d7c4-a5bc-43b8-91cc-4b4b97201340" />

Step 4: Enable Enterprise edition features and Generative Response features. Name the app city-state-law-search-{year}-edition with the company name as codePDX. Keep location as global for Multi-region.

<img alt="image" src="https://github.com/user-attachments/assets/6d2b8f07-6a69-433d-b13a-fb760fd62b44" />

Step 5: For a new store click create new store (otherwise select the store you've created before/earlier).

<img alt="image" src="https://github.com/user-attachments/assets/52d1b241-36c3-46b8-ad39-714c67a12c99" />

Step 6:
Select Cloud Storage
<img alt="image" src="https://github.com/user-attachments/assets/b02f5798-91b2-4ee9-b9aa-1f3f2ad01522" />

Step 7:
Select Documents with Metadata (RAG) for stored PDF/TXT files from Google Cloud Storage. We currently have them stored inside gs://tenantfirstaid. The specific file to target is gs://tenantfirstaid/metadata.jsonl which contains the metadata for our reference documents. The JSONL file is stored in the same bucket as the reference documents.

For synchronization frequency, set to One time
<img alt="image" src="https://github.com/user-attachments/assets/dc1a006d-fea7-4b43-97a1-f98630d39d60" />

Step 8:
Configure the datastore by naming the data store as city-state-law-data-{year}-edition. Note that in the Document processing options, the default document parser can be selected. If the Digital Parser/OCR Parser is selected, the Enabled advanced chunking configuration can be configured. We want Digital Parser and disable Enabled advanced chunking configuration.
<img alt="image" src="https://github.com/user-attachments/assets/812265dc-25df-4a81-bbbc-aa6ac4b99e61" />

Step 9: Set pricing to general pricing for the Data Store and hit create.

After continuing, a new data store should be created, where we can now select pricing for the Google Cloud app.

Step 10:
If newly created from this process, the new data store should be auto-selected. Otherwise, select the data store meant for the app.
<img alt="image" src="https://github.com/user-attachments/assets/dbec2803-096c-4f21-b8b1-ef3469ebbbf7" />

Step 11: Continue and select general pricing for the app and hit create.

After this, a new app will be created with the data store. It would take some time (5-15 min) for the file from Google Cloud to load into your new application.
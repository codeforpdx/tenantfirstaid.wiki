To create a new data store for Tenant First Aid, we'll need to create a new data store on Google Cloud

Step 0: Go to Tenant First Aid's Google Cloud console: https://console.cloud.google.com/welcome?project=tenantfirstaid (requires Google Cloud access, see maintainers)

Step 0.5: Upload documents to Google Cloud storage.

Step 1: Navigate to Data Stores from AI Applications and click create data store.
<img alt="image" src="https://github.com/user-attachments/assets/52d1b241-36c3-46b8-ad39-714c67a12c99" />

Step 2: Locate AI Applications in Search bar
<img alt="image" src="https://github.com/user-attachments/assets/5340d79c-7112-4936-9146-97be9ab91391" />

Step 3:
Create a new datastore from Cloud Storage
<img alt="image" src="https://github.com/user-attachments/assets/b02f5798-91b2-4ee9-b9aa-1f3f2ad01522" />

Step 4:
Select Documents for stored PDF/TXT files from Google Cloud Storage. We currently have them stored inside gs://tenantfirstaid
For synchronization frequency, set to One time
<img alt="image" src="https://github.com/user-attachments/assets/f3473d4b-3e9a-49fd-bc40-6f8a52aee3aa" />

Step 4:
Configure the datastore by naming the data store as city-state-law-data-{year}-edition. Note that in the Document processing options, the default document parser can be selected. If the Digital Parser/OCR Parser is selected, the Enabled advanced chunking configuration can be configured. We want Digital Parser and disable Enabled advanced chunking configuration.
<img alt="image" src="https://github.com/user-attachments/assets/54a669c7-8f0e-4eb1-ba03-567a8385ad34" />

Step 5: Set pricing to general pricing and hit create.

After continuing, a new data store should be created.
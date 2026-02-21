To create a new retrieval tool for Tenant First Aid, we'll need to create a new app on Google Cloud

Step 0: Go to Tenant First Aid's Google Cloud console: https://console.cloud.google.com/welcome?project=tenantfirstaid (requires Google Cloud access, see maintainers)

Step 1: Locate AI Applications in Search bar
<img alt="image" src="https://github.com/user-attachments/assets/5340d79c-7112-4936-9146-97be9ab91391" />

Step 2:
<img alt="image" src="https://github.com/user-attachments/assets/2b51db86-d586-4334-9961-8f8154aeab44" />

Step 3:
Create a custom search app
<img alt="image" src="https://github.com/user-attachments/assets/0e364ff5-8ec7-44cb-82a4-43f8b249674a" />

Step 4:
Fill in Configurations. Enable Enterprise edition features and Generative Responses. App name should be "city-state-law-search-{year}-edition", company name with "CodePDX", keep location of app to "global".
<img alt="image" src="https://github.com/user-attachments/assets/18d41e31-6b4a-4474-b440-b8774d7983e5" />

Step 5:
Create a new datastore from Cloud Storage
<img alt="image" src="https://github.com/user-attachments/assets/b02f5798-91b2-4ee9-b9aa-1f3f2ad01522" />

Step 6:
Select Documents for stored PDF/TXT files from Google Cloud Storage. We currently have them stored inside gs://tenantfirstaid
For synchronization frequency, set to One time
<img alt="image" src="https://github.com/user-attachments/assets/f3473d4b-3e9a-49fd-bc40-6f8a52aee3aa" />

Step 7:
Configure the datastore by naming the data store as city-state-law-data-{year}-edition. Note that in the Document processing options, the default document parser can be selected. If Digital Parser/OCR Parser is selected, Enabled advanced chunking configuration can be configurable.
<img alt="image" src="https://github.com/user-attachments/assets/54a669c7-8f0e-4eb1-ba03-567a8385ad34" />

Step 8:
Select newly created data store as the data store for the application.
<img alt="image" src="https://github.com/user-attachments/assets/5ddd115b-1def-490f-9e9e-5a33269fe858" />


Step 9:
Configure app to general pricing
<img alt="image" src="https://github.com/user-attachments/assets/974b0f93-9e50-4048-8d6f-654b5b4d2b55" />

After pricing is selected, your app will be created!
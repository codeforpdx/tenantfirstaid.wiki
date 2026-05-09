To create a new data store for Tenant First Aid, we'll need to create a new data store on Google Cloud and a new app to connect it to.

```mermaid
erDiagram
    DATA-STORE }|--|{ CLOUD-STORAGE : indexes
    DATA-STORE }|--|{ GOOGLE-AI-APPLICATION-APP : connects
    VERTEX-AI-SEARCH-RETRIEVER }|..|| DATA-STORE : uses
    CLOUD-STORAGE ||--|{ TXT-DOCUMENTS : contains
    CLOUD-STORAGE ||--|{ PDF-DOCUMENTS : contains
    CLOUD-STORAGE ||--|{ JSONL-METADATA : contains
```

# (Step 0) Google Cloud Console
Go to Tenant First Aid's [Google Cloud Console](https://console.cloud.google.com/welcome?project=tenantfirstaid): (requires Google Cloud access, see maintainers)

# (Step 1) Upload docs
[Upload documents](../Uploading-documents-to-a-Google-Cloud-RAG-Engine-Corpus) to Google Cloud storage.

# (Step 2) AI Application menu
Locate AI Applications in Search bar
<img alt="image" src="https://github.com/user-attachments/assets/5340d79c-7112-4936-9146-97be9ab91391" />

# (Step 3) Create App
Navigate to Apps from AI Applications and click create app.
<img alt="image" src="https://github.com/user-attachments/assets/8b95c5a0-4459-486b-9851-5dbb1e3392f1" />

## (Step 3a) Select App Type 
Select Type as Custom search (general) for file-based RAG, Site search with AI mode for web-based RAG (i.e. website indexing) 
<img alt="image" src="https://github.com/user-attachments/assets/e4d8d7c4-a5bc-43b8-91cc-4b4b97201340" />

## (Step 3b) Configure App 
| field | value | changable later | comment |
| --- | --- | --- | --- |
| Enterprise edition features | enable | yes | |
| Generative Responses | enable | yes | |
| Name | `city-state-law-search-{mmddyyyy}-edition` or `name-of-asset-{mmddyyyy}` | no | replace {mmddyyyy} with the appropriate value |
| Company Name | `CodePDX` | no | |
| Location | `global` | no | `global` == Multi-region |

<img alt="image" src="https://github.com/user-attachments/assets/6d2b8f07-6a69-433d-b13a-fb760fd62b44" />

## (Step 3c) Create new data store
For a new store click create new store (otherwise select the store you've created before/earlier).

<img alt="image" src="https://github.com/user-attachments/assets/52d1b241-36c3-46b8-ad39-714c67a12c99" />

### (Step 3ci) Select data store type
Select Cloud Storage (for file-based store, make sure you create a new bucket with the documents for the datastore to avoid contamination, the name of the bucket should be tenantfirstaid-{mmddyyyy}, where mmddyyyy should be replace with the appropriate date) or Website Content (for web-based store)
<img alt="image" src="https://github.com/user-attachments/assets/b02f5798-91b2-4ee9-b9aa-1f3f2ad01522" />

### (Step 3cii) Configure data store

File-based:

| field | value | changable later | comment |
| --- | --- | --- | --- |
| Unstructured Data Import (Document Search & RAG) | Documents with Metadata (RAG) | no | Metadata is stored inside `gs://tenantfirstaid-{mmddyyyy}`. The specific file to target is gs://tenantfirstaid-{mmddyyyy}/metadata.jsonl which contains the metadata for our reference documents. The JSONL file is stored in the same bucket as the reference documents. |
| Synchronization frequency | One time | no | |

<img alt="image" src="https://github.com/user-attachments/assets/dc1a006d-fea7-4b43-97a1-f98630d39d60" />

Web-based:

| field | value | changable later | comment |
| --- | --- | --- | --- |
| Specify URL patterns to index | base-url-path/* | no | |

<img alt="image" src="https://github.com/user-attachments/assets/79611673-0862-4e22-870a-3d6a380db3aa" />

### (Step 3ciii) More data store configuration
| field | value | changable later | comment |
| --- | --- | --- | --- |
| Your data store name | `city-state-law-data-{mmddyyyy}-edition` or `name-of-asset-{year}` | no | replace {mmddyyyy} with the appropriate value |
| Document processing options/Document Parser **(file-based only)** | Digital Parser | yes | |
| Document processing options/Enable advanced chunking configuration **(file-based only)** | unchecked | no | As shown in Document chunking, this option is not changeable if disabled, you'll have to recreate the data store if you wish to enable Document chunking|

<img alt="image" src="https://github.com/user-attachments/assets/812265dc-25df-4a81-bbbc-aa6ac4b99e61" />

### (Step 3civ) Data store pricing
Set pricing to general pricing for the Data Store and hit create.

After continuing, a new data store should be created, where we can now select pricing for the Google Cloud app.

## (Step 3d) Select data store
If newly created from this process, the new data store should be auto-selected. Otherwise, select the data store meant for the app.
<img alt="image" src="https://github.com/user-attachments/assets/dbec2803-096c-4f21-b8b1-ef3469ebbbf7" />

## (Step 3e) App pricing
Continue and select general pricing for the app and hit create.

After this, a new app will be created with the data store. It would take some time (5-15 min) for the files from Google Cloud to load into your new application. If the total size of the files is large, it may take a bit longer than the current estimate, which is based on the existing 8 reference documents.
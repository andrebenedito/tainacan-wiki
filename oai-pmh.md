# Interoperability (OAI-PMH)

**OAI-PMH** (Open Archives Initiative Protocol for Metadata Harvesting) is a standard used by aggregators, libraries and repositories to harvest metadata from other collections. With it, an external service can read the public items of your Tainacan repository without accessing the panel.

Since version 1.2, Tainacan's support for the protocol has been rebuilt.

## Address

The endpoint is in the REST API of the site:

```
https://yoursite.org/wp-json/tainacan/v2/oai/
```

## Available verbs

Each request to the endpoint uses a verb, passed in the `verb` parameter:

| Verb | What it returns |
|------|-----------------|
| `?verb=Identify` | Information about the repository |
| `?verb=ListMetadataFormats` | The available metadata formats |
| `?verb=ListSets` | The sets in which the records are grouped |
| `?verb=ListRecords` | The records (items) with their metadata |
| `?verb=GetRecord` | A specific record |

Example: `https://yoursite.org/wp-json/tainacan/v2/oai/?verb=Identify`

> Note: There is no option to turn OAI-PMH on or off on the Settings Page. The `?verb=Identify` response shows the e-mail of the site administrator (the one set in the general WordPress settings). If this address should not be public, change it to an institutional e-mail before announcing the endpoint.

## Metadata format

Records are delivered in the `oai_dc` format (simple Dublin Core), following the **mapping to Dublin Core** set up in each collection. So, for the metadata to come out correctly, map the collection metadata to Dublin Core in the [metadata](/metadata) settings.

> Note: Before giving the address to an aggregator, open `?verb=ListRecords&metadataPrefix=oai_dc` in the browser to check which items and metadata are being exposed.

## Importing from another repository

The reverse path, bringing into Tainacan the records of another OAI-PMH repository, is done with the OAI-PMH importer, in Repository → Importers. See [OAI-PMH Importer](/importers.md#oai-pmh-importer) (in Portuguese).

![Available importers, with OAI-PMH highlighted](/_assets/images/oai-pmh-acesso-importador-en.png)

![OAI-PMH Importer screen, with the URL Source link, Target Collection and Records to import fields](/_assets/images/oai-pmh-importador-en.png)

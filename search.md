# Search and Advanced Search

Tainacan items lists, in the admin panel, on the public pages and in the [Faceted Search](/blocks-items#faceted-search) block, offer three ways to find items, which can be combined:

- The **text search**, in the search field above the list;
- The **advanced search**, which builds criteria with specific metadata;
- The **[filters](/filters)**, set up for each collection or for the repository.

## Text search

Type a term in the search field and press Enter. By default, Tainacan looks for the term in the title, in the description and in all text metadata of the items. This behavior can be adjusted on the [Settings Page](/settings-page), in the "Search and performance" section, and is explained in detail in [Search Engine](/pt-br/search-engine.md) (in Portuguese).

![Items list search field, with the term "gato" typed](/_assets/images/busca-campo-de-busca-en.png)

### Whole phrase or each word

- Since version 0.19.2, the text search looks for the **whole phrase** typed. When searching for `house of flour`, for example, only items with this exact sequence of words appear.
- Since version 1.3, the **"Search each word separately by default"** option, in Settings → Search and performance, makes the search consider each word separately: items with any of them appear. Even with this option on, putting the term in quotes (`"house of flour"`) searches for the exact phrase.

### Search as you type

With the **"Search as you type"** option on in Settings → Search and performance, the results are updated while the term is typed, with no need to press Enter. Terms with fewer than two characters are only searched with Enter. The option is off by default.

![Items list already filtered while the term is typed](/_assets/images/busca-pesquise-enquanto-digita-en.png)

### Sorting by relevance

Since version 1.5, while there is a term in the search field and no other sorting has been chosen, the results are sorted by **relevance**, and the "Relevance" option appears in the list sorting. The order is:

1. Whole phrase in the title;
2. All words in the title;
3. Any of the words in the title;
4. Phrase in the description;
5. The other results, by creation date.

This behavior is on by default and can be turned off in Settings → Search and performance, with the "Order textual search results by relevance" option. The automatic choice of relevance is not saved as the user's sorting preference.

### Searching the content of documents

When the "PDF content extraction" option is on in the Settings, the text extracted from PDF documents also enters the text search. See [PDF Indexing](/indexing-pdf).

## Advanced search

The advanced search lets you combine criteria on specific metadata, such as "Author contains Silva" and "Date is after 1950".

1. In the items list, click "Advanced search", next to the search field;
2. Choose a metadatum, a comparison operator and the value to search for;
3. To add more criteria, click "Add another search criterion";

![Advanced search open, with the criterion Câmera, Contains, Canon](/_assets/images/busca-avancada-en.png)
4. Click "Apply" to see the results. The criteria remain visible in the advanced search panel, where they can be changed or removed. In the admin panel, "Close search" undoes the advanced search.

![Advanced search result, with the criterion in the panel above the list](/_assets/images/busca-avancada-resultado-en.png)

### "Has value" and "Has no value" operators

Since version 1.0.1, besides comparing values (equal, contains, greater than, etc.), you can use the **"Has value"** and **"Has no value"** operators. They find the items that have, or do not have, some value filled in a metadatum. They are useful to review cataloging, for example, to list the items that still have no date.

### Which metadata appear in the advanced search

Each metadatum has the **"Offer on advanced search"** option on its edition screen (see [Metadata](/metadata)). Since version 1.0, it lets you choose which metadata appear in the advanced search. Since version 1.3, it has three values:

- **"By default"**: the metadatum already appears as a criterion, ready to fill in, when the advanced search is opened;
- **"Optional"**: the metadatum is available in the list to be chosen. This is the default value;
- **"Never"**: the metadatum does not appear in the advanced search.

Predefined criteria left empty are not applied. Opening and closing the advanced search without filling in anything does not change the results.

> Note: Compound metadata do not appear in the advanced search, only their child metadata.

> Note: The advanced search can be hidden by user role (see [Admin Appearance](/admin-appearance)) and, in the Faceted Search block, with the "Hide advanced search" option.

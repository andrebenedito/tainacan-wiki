# Releases

Here we present links and details about the released versions of the Tainacan plugin. We recommend always using the most recent version.

## Versions 0.20 to 1.5

Since version 0.20, what is new in each version is described on the pages of this wiki, always marked "since version…". The full notes are in the [blog release posts](https://tainacan.org/en/category/releases-en/ ":ignore") and in the [releases published on GitHub](https://github.com/tainacan/tainacan/releases ":ignore"). Summary of the main ones (some linked pages are only in Portuguese):

| Version | Main new features |
|--------|----------------------|
| 0.20 | [GeoCoordinate metadatum](/metadata.md#geocoordinate-geolocation) and [Map view mode](/pt-br/view-modes.md), [conditional sections](/metadata-sections.md#conditional-sections), sections as steps in [Item Submission](/item-submission.md), Query Loop block variations |
| 0.21.5 | More metadata and view modes in the items list block, thumbnail size and cropping in the gallery |
| 0.21.7 | [Mosaic mode](/pt-br/view-modes.md), [Intersection filters and horizontal filters](/filters.md) |
| 0.21.12 | Item ["Publication data"](/items.md) (author and slug), status selector at the top of the form, `special_item_author` and `special_item_slug` columns in the [importer](/importers.md) |
| 0.21.14 | ["Pending"](/items.md) status and specific [capabilities](/capabilities.md) for private items |
| 1.0 | [New admin panel](/pt-br/admin-panel.md), [Settings Page](/settings-page.md), [Admin Appearance](/admin-appearance.md) by role, "My items", Items Related to This block, Processes page |
| 1.0.1 | "Has value" and "Has no value" operators in the [advanced search](/pt-br/search.md) |
| 1.0.2 | Command palette and accessibility improvements |
| 1.1 | Redesigned [Activities](/activities.md), multivalued metadata as a list, term hierarchy in the item, disabling blocks |
| 1.2 | [Editing extracted content and AI alternative text](/files-upload-and-edition.md), redesigned [OAI-PMH](/pt-br/oai-pmh.md), term cover page |
| 1.3 | New [filter](/filters.md) and [advanced search](/pt-br/search.md) options, input type of the Selection metadatum |
| 1.4 | New features in the [media gallery](/blocks-item.md), more reliable processes, more security |
| 1.5 | Formatted text, "Require document", sorting by relevance, logs migration from the panel |
| 1.5.2 | Official [OAI-PMH importer](/pt-br/importers.md#importador-oai-pmh), "Search as you type" in the [search](/pt-br/search.md), drag and drop of the document in the item form |

## Tainacan Beta 0.19

### Post

Release post: [https://tainacan.org/blog/2022/08/23/tainacan-beta-0-19-secao-de-metadados-bloco-de-galeria-de-midia-do-item-e-muitas-muitas-melhorias/](https://tainacan.org/blog/2022/08/23/tainacan-beta-0-19-secao-de-metadados-bloco-de-galeria-de-midia-do-item-e-muitas-muitas-melhorias/ ":ignore")

### Version Summary

#### New features

- [Metadata Sections](/metadata-sections.md);
- [Item Media Gallery Block](/blocks-item.md#item-media-gallery);

#### Improvements

- Refactored Advanced Search;
- Reorganized Item Editing Screen;
- Redesigned Update Button and Status;
- Metadata-focused Navigation Mode;
- Required Metadata Filter;
- Redistributed Collection Settings Screen;
- Metadata Description and Placeholders;
- Relationships between Draft Items;
- Filters that Start Disabled;
- New Image Size: `tainacan-large-full`;
- Masonry View Mode with Larger Images;
- Image Size Option in Blocks;
- Updated carousel and zoom gallery libraries;
- Replaced the _tooltips_ library;
- Updated the library that shows embedded PDF documents;
- Many responsiveness improvements to the item editing page on small screens;
- Compound metadatum displayed inside relationships;
- More prominence for the alternative text field of the thumbnail image;
- Sort button in the metadata and filters list;
- A label showing which of the attachments is the document;
- Fixed header in the Activities, Processes and Capabilities lists, and
- Several bug fixes.

#### For Developers

- New _hooks_ (filters) for the [_backend_](/dev/filters.md#backend-filters) and [_frontend_](/dev/filters.md#frontend-filters);
- New _template tags_ for the metadata section;
- [Settings](/dev/admin-ui-options.md) to change the Admin;
- Form hook specific to metadata types;
- Form hook in the user role form;

### Release Date

- August 23, 2022

---

## Tainacan Beta 0.18

### Post

Release post: [https://tainacan.org/blog/2021/06/07/tainacan-beta-0-18-relatorios-sobre-o-acervo-nova-galeria-de-midias-e-melhorias-na-lista-de-itens/](https://tainacan.org/blog/2021/06/07/tainacan-beta-0-18-relatorios-sobre-o-acervo-nova-galeria-de-midias-e-melhorias-na-lista-de-itens/ ":ignore")

### Version Summary

#### New features

- Tainacan Reports Page, with charts and statistics about the collection and the management of the repository;
- New attachments modal with zoom and the option to show the title, description and caption of files (to be used by themes);
- Icons by document type for items without a thumbnail;
- Progressive image loading with a blur effect;
- Text and type filtering on the metadata and filters screens;
- Replacing an item's Document via the CSV importer;
- Option to clear an item via the CSV importer;
- Option to add a link to the created item at the end of the item submission block;

#### Improvements

- Option to create all metadata on the importer mapping screen;
- Pagination in the checkbox input search, both in the filter and in the taxonomy metadatum;
- Many efficiency improvements to the importer and the exporter;
- Better look for the metadata screen, showing more relevant information without opening it for editing;
- Collections are created with comments disabled by default;
- Better display of embeds (and fixed conflicts with WordPress CSS);
- Better label for the comments status in the collection;

#### Bug Fixes

- We fixed several CSS conflicts with external libraries;
- We created a filter to list pages where the JavaScript and CSS of the Tainacan blocks should not be loaded;

### Release Date

- June 7, 2021

---

## Tainacan Beta 0.17

### Version Summary

#### New features

- Item submission (deposit) flow by users who are not logged in (Item Submission Block)
- Filters by Document type and Thumbnail;
- Smarter Collections filter (includes facets);
- List View Mode
- Changing the order and title of attachments;
- Embedded URL metadata type (for now via plugin);
- Error warning popup for system requests;
- Button to enter fullscreen mode starting from a specific item;
- Option for a fixed filters bar with scroll in the items list (requires updating the Tainacan Interface theme);

#### Improvements

- New taxonomy input with checkboxes;
- Improvements in adding new and existing terms in taxonomy metadata;
- Improvements in adding new items in relationship metadata;
- Filters start collapsed if they have no values for the current facet;
- Option to point term links to the items list filtered by certain collections (taxonomy metadatum setting);
- Option to never show the thumbnail if your collection does not usually have images;
- SHIFT selection in the admin items lists.
- New thumbnail size options for items in carousel blocks;
- Themes can now implement item-by-item navigation on their pages based on queries passed when clicking the item in the list;
- Adjustments to fullscreen mode, including an instructions modal for keyboard navigation;
- Pagination in the exposers and exposing only selected items;
- Compatibility with WordPress 5.5 (including some adaptations of the blocks to the new features);
- Alternative description of thumbnails to allow alt tags (accessibility in the items list);

#### Bug Fixes

- Making the `manage_collection_x` capability also allow changing the collection settings, not only its metadata, items, etc;
- Errors running some bulk operations;
- Thumbnails of PDF covers with transparency now have a white background instead of black;
- Hides the "Select all items" button when there is only one page;
- The search block redirect was not working in themes that do not support Tainacan;
- Prevents the collection from breaking if a registered metadata type is no longer present;
- The numeric metadatum was taking the value 0 as "empty";
- Metadata inherited from a parent collection were being created in the reverse order of the parent collection;
- Adding relationship metadata via taginput was limited to 100 items and removed some values when duplicated;
- Prevents auto-focus of the filters modal if it is a side panel;
- Embedded links such as Tweets and Pages in URL documents had a huge margin below them;
- Inherited taxonomy filters making the wrong request;
- Bulk edition to change status causing errors;

### Release Date

- Mid November 2020.

---

## Tainacan Beta 0.16.1

### Post

Release post: https://tainacan.org/blog/2020/05/28/tainacan-beta-0-16-1/

### Version Summary

#### Improvements

- The items CSV Importer now follows the order in which metadata are given when the option to create metadata automatically is used;
- Prevents closing the filters panel with 'ESC' if the hide/show filters button was hidden;
- Loads the items list JS and CSS only once (because of the faceted search Gutenberg block);

#### Fixes

- Bulk edition was not working with the "Replace values" option for taxonomies;
- Removing values from multivalued metadata via bulk edition removed the wrong values when the metadatum was of the taxonomy type;
- Correctly disables activity logs for metadata when running the importer while new items are being added;
- The term items list was not showing title and description in the Table and Records view modes;
- The `wp.primitives is undefined` error prevented the Tainacan Gutenberg blocks icon from appearing;
- Several translation or typing fixes in strings related to the new features;
- CSS adjustments for filters and cards that were misaligned in Google Chrome;

### Release Date

May 28, 2020

---

## Tainacan Beta 0.16

### Post

Version announcement: https://tainacan.org/blog/2020/05/19/tainacan-beta-0-16-metadado-tipo-composto-e-usuario-bloco-da-busca-facetada-suporte-ao-wordpress-5-4/

### Version Summary

#### New features

- **Compound Metadata**;
- **Items List Block** (the Faceted Search);
- WordPress User metadata type;
- Bulk action to copy metadata values;
- Compatibility with WordPress 5.4;
- Error popup in the item editing form;

#### Improvements

- Changes to the collection header interface: all icons now have labels and a new background color;
- Better accessibility: the font size scale should now be more proportional across all elements: inputs, icons, labels, etc;
- Infinite scroll in all autocompletes and tag inputs;
- Shows not only the name of the collection that uses the Taxonomy, but also the Metadatum;
- When a metadatum or term editing form is opened, the screen automatically scrolls to it.
- When the mouse approaches the bottom of the screen in the items list for one second, the pagination bar appears. When it approaches the top, if hidden, the search bar appears. When any change is applied to the list, the scroll automatically goes back to the top of the control bar.
- Shows a lock icon in the metadata and filters list when they are private.
- Improved Collection Editing Form: prevents setting empty pages as main page and offers a smarter selection of view modes.
- Shows the date and time for exported files.

#### Fixes

- Error with repository-level filters when viewed on a collection page (in installations with several collections);
- ~~Metadata created automatically via the importer now follow the order of the source file;~~
- Gutenberg blocks that had errors when their content was edited via modal;
- When changing page in the items list and going back to the previous page, the search page number was not kept.
- Adding new terms was not blocked when the taxonomy setting did not allow it but the metadatum setting did.
- Fixed problems loading the attachments list when the item document is of the Text or Link type.
- User roles created by Tainacan now always start with the minimum capabilities to access the WordPress dashboard.

#### For Developers

- The long-awaited reorganization of the project file structure, which should now be clearer for anyone who wants to contribute code.
- Many parameters available for theme developers who want to adapt the Items List to their theme, including:
  - CSS variables to customize colors, fonts and sizes;
  - Template variables to show or hide many elements, and change the default behavior of some areas such as the filters panel;
- New scheme to register third-party filter and metadata types, including vue components, without changing the core code, only via plugins.

#### Release Date

- May 19, 2020

---

## Tainacan Beta 0.15.1

### Post

[Tainacan Beta 0.15.1 – Importante Correção de Erro na Criação de Taxonomias](https://tainacan.org/blog/2020/02/20/tainacan-beta-0-15-1-importante-correcao-de-erro-na-criacao-de-taxonomias/) (in Portuguese)

### Version Summary

#### Fix

Fixed an error when creating a new taxonomy, where the metadata using it had their status changed to "automatic draft", which completely changed their visibility and general behavior.

#### Release Date

February 20, 2020

---

## Tainacan Beta 0.15

### Post

[Tainacan Beta 0.15 – Permissões e Funções de Usuários, Melhor Performance e Edição em Massa Refatorada](https://tainacan.org/blog/2020/02/13/tainacan-beta-0-15-permissoes-e-funcoes-de-usuarios-melhor-performance-e-edicao-em-massa-refatorada/) (in Portuguese)

### Version Summary

#### New features

- New User Capabilities scheme;
- Screens to manage user roles and specific capabilities of the repository or of collections;

#### Improvements

- Bulk Edition run as a Background process;
- More efficient Database requests;
- Information added to the log file for bulk edition processes, such as the total of processed items;
- Only valid special fields shown in the metadata mapping list of the CSV importer;

#### Fixes

- Fixed the listing order of the Terms Carousel block;
- API security improvements, preventing private metadata and filters from being shown to users who are not logged in;

#### Release Date

February 12, 2020

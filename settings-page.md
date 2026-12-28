# Settings Page

The Plugin Settings Page was introduced in version `1.0.0` to offer users powerful configurations over the plugin's default behavior. If you are an Administrator or have the `manage_options` capability, you can access it via "Tainacan Admin" -> "Other" -> "Settings". Some of these options were already available previously via PHP constants that had to be defined in servers file such as `wp-config.php`. In this document will cover each of the available options by section. 

![Screenshot of the plugin settings page](/_assets/images/settings-page-1-en.png ':class=alignwide')

> [!NOTE]
> These are options that affect the entire plugin and affect all users. You may also be looking for [per-user-role Admin Appearance settings](admin-appearance.md), [Collection-level settings](collections.md) or even [theme-specific settings](theme.md) that your theme may offer.

## 1. Search and Performance

This section contains options that may impact your server's response time and performance. Some options may be disabled by your server settings, so use with caution.

### Available Settings:

**Search results per page**
- **Description**: By default every paginated search in Tainacan has a maximum results number. While you'll see many listings in the UI displaying 12 items/collections/taxonomies per page, you can usually increase that value either via UI or via URL. However even via URL and API requests, this number will never be greater than the one defined in this settings. For example, in the Exposers modal (*View as...* button), links are split in pages based on this value.
- **Default**: 96 items
- **Impact**: Larger numbers should be avoided as they impact server load time
- **Note**: This setting can be overridden by the `TAINACAN_API_MAX_ITEMS_PER_PAGE` constant
- **Collection items per page**: Since version 1.2, each collection can set, in its settings, how many items are shown per page (default 12), up to the limit set here.

**PDF content**
- **Description**: When enabled, Tainacan will try to index textual content from PDF files in search results. The indexing happens when the item is updated and it depends on certain server settings to work well. To know more about PDF indexing, check [this page](./indexing-pdf.md).
- **Default**: Disabled
- **Impact**: Increases search accuracy but also server load
- **Note**: This setting can be overridden by the `TAINACAN_INDEX_PDF_CONTENT` constant. Since version 1.2, the extracted text can be corrected and extracted again in the item form; see [Upload and edit files](files-upload-and-edition.md).

**Fields for textual search**
- **Description**: Enable search on every metadata field. When using the textual search input that exists in items lists, we look into every textual metadata that the item may have. This extends on the default WordPress behavior and thus costs in terms of performance. Disabling will make textual searched look only into core title and description fields.
- **Default**: Enabled
- **Impact**: If disabled, only title and description will be considered, which may improve search performance
- **Note**: This setting can be overridden by the `TAINACAN_DISABLE_DEFAULT_SEARCH_ENGINE` constant

**Search each word separately by default** (since version 1.3)
- **Description**: By default, the textual search looks for the whole phrase typed. With this option, it considers each word separately and shows items that have any of them. Terms in quotes are still searched as an exact phrase. See [Search and Advanced Search](search.md).
- **Default**: Disabled
- **Note**: This setting can be overridden by the `TAINACAN_SEARCH_EACH_WORD_BY_DEFAULT` constant

**Order textual search results by relevance** (since version 1.5)
- **Description**: While there is a term in the search field and no other sorting has been chosen, results appear by relevance: first those with the phrase in the title, then all the words in the title, any word in the title, the phrase in the description and, last, the others.
- **Default**: Enabled

**Prevent videos from preloading** (since version 1.4)
- **Description**: Prevents the videos of item pages from starting to download before the visitor clicks to watch, saving server bandwidth.

**Filters dynamic values**
- **Description**: Whenever a filter is applied in the faceted search you'll noticed that other filters are reloaded and their facets (options) are narrowed down. This behavior helps refining the search but can slow down the results. Disable it to keep all filter options available, even if selecting them may result in empty searches.
- **Default**: Enabled
- **Impact**: If disabled, this can increase search results speed significantly
- **Note**: This setting can be overridden by the `TAINACAN_FACETS_DISABLE_FILTER_ITEMS` constant

**Facets count**
- **Description**: Defines if filters in the faceted search should display a number aside each facet (value option). The value indicate how many items have that value but is also heavy to be calculated before a search is applied.
- **Default**: Enabled
- **Impact**: If disabled, this can increase search results speed, as facets count are heavy to process
- **Note**: This setting can be overridden by the `TAINACAN_FACETS_DISABLE_COUNT_ITEMS` constant

## 2. Theme Default Templates

This section contains options related to [theme compatibility](./theme.md). If your theme doesn't implement its own versions of [Tainacan templates](./tainacan-pages.md), you can enable some options that will override WordPress default templates. Keep in mind that the plugin does not know anything of the classes, container sizes and aesthetics of your theme, so it does some effort to be generic while still offering the features that are expected in this pages. Extra customization might require at least some knowledge of CSS.

### Available Settings:

**Item page**
- **Description**: Replace WordPress post-like template with basic item information
- **Default**: Enabled
- **Features**: Inserts basic item information including the item document within the media gallery, custom metadata, and attachments
- **Note**: This setting can be overridden by the `TAINACAN_DISABLE_ITEM_THE_CONTENT_FILTER` constant

**Collection items page**
- **Description**: Replace WordPress blog-like template with a faceted search
- **Default**: Disabled
- **Features**: Displays the faceted search in the collection items page, including filters and custom view modes
- **Note**: This setting can be overridden by the `TAINACAN_ENABLE_COLLECTION_THE_CONTENT_FILTER` constant

**Taxonomy term items page**
- **Description**: Replace WordPress blog-like template with a faceted search
- **Default**: Disabled
- **Features**: Displays the faceted search in the taxonomy term items page, including filters and custom view modes
- **Note**: This setting can be overridden by the `TAINACAN_ENABLE_TAXONOMY_TERM_THE_CONTENT_FILTER` constant

**Repository items page**
- **Description**: Replace WordPress blog-like template with a faceted search
- **Default**: Disabled
- **Features**: Displays the faceted search in the repository items page, including filters and custom view modes
- **Note**: This setting can be overridden by the `TAINACAN_ENABLE_REPOSITORY_THE_CONTENT_FILTER` constant

**Taxonomy terms page**
- **Description**: Replace WordPress post-like template with a basic terms list
- **Default**: Enabled
- **Features**: Displays taxonomy terms list with links to child terms and their items, plus basic sorting and search options
- **Note**: This setting can be overridden by the `TAINACAN_DISABLE_TAXONOMY_THE_CONTENT_FILTER` constant

## 3. Default Theme Items List Options

This section contains options that will be used as defaults for items lists in collection and repository pages. **These settings might be overridden on multiple levels by user preferences, collection settings or theme options.**

### Available Settings:

**View mode**
- **Description**: Default view mode for displaying items
- **Default**: Masonry
- **Note**: Only available if multiple view modes are enabled
- **Options**: Depends on registered view modes (excludes full-screen modes)

**Enabled view modes**
- **Description**: Which view modes are available for users to choose from
- **Default**: All registered view modes (plugins and themes may register their own)
- **Note**: Users can select multiple view modes to enable

**Order by**
- **Description**: Default sorting criteria for items
- **Default**: Creation date
- **Options**: 
  - Title
  - Creation date
  - Modification date

**Query parameters in item links** (since version 1.0.1)
- **Description**: With the option "Include query parameters in item links from faceted search", the links to items carry in their address the filters, sorting and pagination of the current search. This lets the navigation between items (previous/next) follow the search. When it is off, links are cleaner, but the navigation between items follows the creation date.

**Order**
- **Description**: Default sorting direction for items
- **Default**: Descending
- **Options**:
  - Ascending
  - Descending

## Other sections added after version 1.0

The Settings Page gained new options in each version. In version 1.5, the sections are: Search and performance; Input fields; Theme default templates; Default theme items list options; Repository and term item lists; Gutenberg blocks; and Item Submission Forms with reCAPTCHA. Since version 1.4.1, the "Sections" list leads straight to each of them.

### Other options in Search and performance

- **Search as you type**: updates the textual search results while the visitor types, without waiting for Enter. Terms with fewer than two characters are only searched with Enter;
- **Extracted content character limit**: the maximum number of characters kept from the content extracted or edited from documents, for the search.

### Input fields

- **Formatted text** (since version 1.5): the option "Allow formatted text in text inputs" enables bold, italic, lists and links. Then it must be turned on in each Long Text metadatum and in the core description (see [Metadata](metadata.md)). The HTML of these fields is included in the textual search;
- **Datepicker years before** and **Datepicker years after** (since version 1.4.1): set how many years back (default -200) and forward (default 50) the date picker offers. For historical collections, use a large negative number.

### Repository and term item lists

Since version 1.4, this section sets, for the item lists of the repository and of taxonomy terms (public and in the admin):

- **Core title display** and **Core description display**: "By default", "Optional" or "Never";
- **Core title on advanced search** and **Core description on advanced search**: "By default", "Optional" or "Never";
- **Hide items thumbnail on lists**: never shows the thumbnail in these lists and hides the view modes that depend on it.

Each collection keeps its own settings.

### Gutenberg blocks

Since version 1.1, the option **"Enabled Tainacan blocks"** lets you turn off the blocks you do not use, and three options control the variations of the Query Loop block (for collection items, for collections and for taxonomies). This makes the editor lighter and the block list simpler. See [Gutenberg Blocks](gutenberg-blocks.md).

## 4. Item Submission Forms with reCAPTCHA

This section allows you to configure Google reCAPTCHA for increased security when using the [Item's Submission block](./blocks-item.md#item-submission-form). Previous to version `1.0.0` this section was accessible via a Submenu of the Tainacan Admin menu and it is now moved to this page.

### Available Settings:

**Google reCAPTCHA Site Key**
- **Description**: Your Google reCAPTCHA site key
- **Purpose**: Used for client-side reCAPTCHA validation
- **Note**: Required for reCAPTCHA functionality

**Google reCAPTCHA Secret Key**
- **Description**: Your Google reCAPTCHA secret key
- **Purpose**: Used for server-side reCAPTCHA validation
- **Note**: Required for reCAPTCHA functionality

## Extra settings

If you are using other plugins or theme, it may be the case that you see extra settings in this page. That is because developers can register options via the Tainacan Settings Page API. To learn about how that works, read the [developer documentation](dev/creating-options-in-the-settings-page.md).

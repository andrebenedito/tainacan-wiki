# View Modes

**View modes** define how an items list is shown: as a table, as cards, as a mosaic, on a map, etc. They are available in the items lists of the admin panel, on the public pages of collections and of the repository, and in the [Faceted Search](/blocks-items#faceted-search) block. Visitors can switch modes with the selector above the list.

![The "Visualization" menu open in the admin items list, with the available modes](/_assets/images/modos-de-visualizacao-menu-en.png)

## Available modes

| Mode | How it shows the items |
|------|------------------------|
| **Table** | One row per item, with the metadata in columns |
| **Cards** | Cards with thumbnail, title, description and some metadata |
| **Records** | Records with the thumbnail and the list of displayed metadata |
| **List** | A list with thumbnail and metadata |
| **Thumbnails** | A grid of thumbnails, with the title of each item |
| **Masonry** | Thumbnails in columns, keeping the proportion of each image, like a wall |
| **Mosaic** | Thumbnails in justified strips, with heights that adjust to fill each row. Works best with landscape images (since version 0.21.7) |
| **Map** | Items marked on a map, from a [GeoCoordinate](/metadata#geocoordinate-geolocation) metadatum (since version 0.20) |
| **Slides** | Items in full screen, one at a time, showing the item document, like a slideshow |

Themes and plugins can register other modes. The [Extra View Modes](/plugin-extra-view-modes) plugin, for example, offers additional modes.

Items list in Cards mode:

![Items list in Cards mode](/_assets/images/modo-cartoes-en.png)

Items list in Mosaic mode:

![Items list in Mosaic mode](/_assets/images/modo-mosaico-en.png)

> Note: Since version 0.21.7, the "Mosaic" mode is part of Tainacan. Those who used the experimental mosaic mode of the extra modes plugin still have the old links working.

## Choosing the modes of a collection

The admin panel has its own modes, such as Table, Cards, Thumbnails and Mosaic. The full screen "Slides" mode exists only on the public pages. For the public pages:

1. Open the collection settings;
2. Under "Items list options", in the "Items view modes in the public list" field, check under "Enabled view modes" the modes visitors can use;
3. Choose the mode marked as "Default", which opens first;
4. Click "Finish".

For the repository and term lists, the default modes are set on the [Settings Page](/settings-page), in the "Default Theme Items List Options" section.

## Map mode

For the Map mode to show the items:

- The collection must have at least one enabled GeoCoordinate metadatum;
- This metadatum must be set to "By default" in "Display on listing", or be chosen with the metadata button in the search bar;
- On the public site, the Map mode must be enabled in the collection settings.

Items without a location appear faded in the side list. The results are paginated, and the number of items per page can be adjusted below the list.

## Displayed metadata

The modes that show metadata (Table, Records, Cards, etc.) use the "Display on listing" setting of each [metadatum](/metadata). Other metadata can be chosen with the button above the list: "Displayed metadata" on the public pages and "Metadata" in the admin panel. In the admin panel, this button is disabled in the Cards and Mosaic modes, which always show the same fields.

## Image loading (BlurHash)

While the thumbnails load, the Masonry and Mosaic modes show a blurred preview of each image (a technique called BlurHash). In very large collections, this can make the list slower. Since version 1.4, you can turn this feature off by setting the `TAINACAN_DISABLE_BLURHASH` constant to `true` in the `wp-config.php` file.

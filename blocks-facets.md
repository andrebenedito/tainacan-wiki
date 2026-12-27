# Facets Blocks

**Facets** are a good way to offer a view of your items through filtering. In Tainacan, we call a _facet_ a list of items filtered by some metadatum value. For example, if a collection has a _Music Genre_ metadatum, its items may have values such as "Rock", "MPB", "Funk", "Alternative Rock"... If there is a _Nationality_ metadatum, the possible values will probably be "Argentinian", "Brazilian", "Chilean"... And when we create a filter for these metadata, we see how many items have each of these attributes. These are _facets of the items list_.

For Taxonomy metadata, this gains a new dimension, since terms (the possible values of this metadatum) have an image, a description and a [special page of their own in Tainacan](/tainacan-pages#term-item-pages), which lists all items that have that term. This makes it possible to create "Exhibitions" or "Virtual Collections", which bring together items from more than one collection with attributes in common through a taxonomy.

To show this kind of list, we use facet blocks, which, besides the link to the filtered list, show how many items each facet has.

> [!NOTE] Note that Facets Blocks are different from [Terms Blocks](/blocks-terms), because not every facet needs to come from a Taxonomy. I can have a facet that shows, for example, items by a date attribute such as _Year of Creation_. In this case the facet names would be "1999", "2001", "2005"... Another important difference is that in Terms Blocks we can show terms that have no item associated with them yet. In facets, we only show those already used by some item.

Tainacan currently offers one facet block:

1. [Facets List](#facets-list)

---------

## Facets List

### Initial Block Settings

To start, click "Select facets" and choose the source to search for metadata. You can search both repository-level metadata and those of a specific collection. Then the metadata of that source are listed. Now choose from which of them the related facets should be loaded. If you choose a Taxonomy metadatum, the images set for the terms appear and, with the "Link term facets to term page" option on, the links lead to the [Term Items List](/tainacan-pages#term-item-pages). Otherwise, there are no images and the links lead to a filtered version of the [Collection Items List](/tainacan-pages#collection-item-pages) or of the [Repository Items List](/tainacan-pages#repository-items-page).

![Initial Block Settings](/_assets/gifs/blocks-facets-list-1-en.gif)

With the facets loaded, we can make some settings available in the side panel while the block is active.

![List of Facets Block settings](/_assets/images/blocks_facets_list_1-en.png ':size=200 :class=alignright')

### General Facets Settings

By default, only 12 facets are loaded in your block. To load more facets at a time, increase the **Maximum number of facets** in the side panel. You can also turn on the **Display load more** option, which places a button with an arrow right below the list; it makes a new request and adds to the current list (note that although it is shown in the editor, this button only works in the published or previewed document). If you want to offer a simple text search, enable the **Display search bar** option.

<div style="max-width: calc(100% - 240px);">

![Setting up how facets are loaded](/_assets/gifs/blocks-facets-list-2-en.gif)

</div>

For facets from Taxonomy metadata, facets of any term that is a value in some item are loaded. You may want, though, to show only facets of terms that are **children of a specific term**, or only root terms, those that **are not children of any other term**. To set this up, use the **Select parent term** button in the side panel.

### Facets Display Options

This block offers three view modes. In all of them you can choose whether to show the item count next to the facet name.

<!-- tabs:start -->

#### ** Facets Grid **

The default mode is the facets grid, which shows the thumbnails of facets (185px _x_ 185px) related to taxonomy terms, with their names and number of items below. In this mode, you can choose the label style, place the name inside the image, set the number of columns and increase the space between facets. Remember that the more spacing, the fewer facets fit per line.

![Setting up the block in grid mode](/_assets/gifs/blocks-facets-list-3-en.gif)

#### ** Facets List **

The facets list gives a simpler view, with smaller thumbnails (54px _x_ 54px) and the names beside them. In this mode, the "Image" option lets you hide the thumbnail, which is ideal for facets without images.

![Setting up the block in list mode](/_assets/gifs/blocks-facets-list-4-en.gif)

#### ** Facets Cloud **

Finally, the facets block has a special mode, inspired by the _tag clouds_ often seen on blogs. With it, the facets list is shown centered and each facet has a font size adjusted according to how many items are associated with it. So facets with many items get proportionally more prominence. This ratio can be adjusted in the side panel, in the **Growth rate for facets according to items count.** option.

![Setting up the block in cloud mode](/_assets/gifs/blocks-facets-list-5-en.gif)

<!-- tabs:end -->

# Items Blocks

Items blocks are a way to show a preview or a highlight of your collection, without exposing the user to all the complexity of the [Items List with Faceted Search](/tainacan-pages#collection-item-pages). There are currently 4 blocks related to Tainacan items:

1. The [Collection Items List](#collection-items-list) _(Dynamic)_
2. The [Items Carousel](#items-carousel)
3. The [Tainacan Search Bar](#search-bar)
4. The [Faceted Search](#faceted-search) _(The Complete Items List)_

---

## Collection Items List

This is one of the most important blocks Tainacan offers. With it you set up an "Items Search" to be displayed. What do we mean by a search? Instead of selecting items one by one, you set which parameters will filter a list of items. That is why we call this block a "dynamic" list of items: if new items are added to that list, your block stays up to date. See below:

### Initial Block Settings

![Selecting the collection in the block](/_assets/gifs/blocks-collection-items-1-en.gif)

Right after inserting the block, I click "Configure a search". This process starts by choosing which specific collection I will search items from. Once that choice is made, I see my items list, the same one I see in the _Tainacan Admin Panel_. The items I see in this list are the ones my block will fetch. Here I can change, for example: **filters, sorting, number of items fetched, and even apply a simple text search**. Then I click "Use this search": this information is saved in my block settings and the list is rendered. The block also offers the "Select Items" option, to choose the items one by one.

![List of settings related to the Collection Header](/_assets/images/blocks_collection_items_1-en.png ':size=200 :class=alignright')

With the items loaded, we can make a series of settings available in the sidebar while the block is active.

### Collection Header

The first option lets you decorate your block a little, adding a header of your collection at the start of the list. It should look like the one you see on the items page, but a smaller version, with the collection thumbnail in the middle, the header image on the right and the collection name on the left. You can set the background color of the header and of the text, and choose whether to show a "Collection" label before its name.

### Tainacan Search Bar

If you are offering a preview of your items list but do not want to stop the user from exploring it a little more, you can offer a search bar in the block itself. This bar filters the items shown, always loading at most the number set for the search. Remember that the filters applied before stay applied in this list, so you can restrict what is shown. The bar also lets you switch the chosen sorting direction between _ascending_ and _descending_ and change pages if your search returns more items.

![Header and Search Bar in the block](/_assets/gifs/blocks-collection-items-2-en.gif)

### Items Display Settings

Finally, you can choose the maximum number of items shown. The default in Tainacan lists is always 12. Below it, more settings are available, directly related to the **items view mode**. Yes, in blocks we also have different ways of viewing the loaded items list. You can change this in the block itself, in the top toolbar. This block offers three modes of its own, described below, and a fourth button, "Tainacan View Modes", which uses the view modes of the plugin:

<!-- tabs:start -->

#### ** Grid View **

The default mode is the items grid, which shows the item thumbnails (185px _x_ 185px) with their titles below. In this mode, you can set whether the item title is shown, whether you want more space between items, and the "Maximum number of columns on a wide screen". Remember that the larger the spacing, the fewer items fit in each row.

![Setting up the block in grid mode](/_assets/gifs/blocks-collection-items-3-en.gif)

#### ** List View **

The items list gives a simpler view, with smaller thumbnails (54px _x_ 54px) and the titles beside them. In this mode, you can choose not to show the thumbnail, ideal for collections without images.

![Setting up the block in list mode](/_assets/gifs/blocks-collection-items-4-en.gif)

#### ** Mosaic View **

Since [Tainacan 0.14 :link:](https://tainacan.org/blog/2019/11/22/tainacan-beta-0-14-e-tainacan-interface-1-6-novo-modo-mosaico-do-bloco-de-itens-e-suporte-ao-wordpress-5-3/ ":ignore") (post in Portuguese), we also offer the mosaic mode. This mode has several extra settings. It is ideal for those who want to give a more "artistic" view of their collection list. The composition built by the mosaic is more irregular and freely crops the images to build several **groups of item grids**. In it, titles appear only when hovering over the item, but they can be hidden in the same way as in grid mode, as can the spacing between items.

![Setting up the block in mosaic mode](/_assets/gifs/blocks-collection-items-5-en.gif)

In addition, in mosaic mode, you can set the following details:

- The block height, in the "Container height (px)" option of the sidebar or by resizing the block;
- The "Group Grid Dimensions", used to build each group of the block (larger grids mean more items per group, and so more, smaller images);
- The "Group Grid Density", that is, the number of items per column in each group;

These details affect how tiled your mosaic will look. Remember that the more items, the denser the composition.

![More settings of the block in mosaic mode](/_assets/gifs/blocks-collection-items-6-en.gif)

One last detail: when cropping the images to fit them into their grids, the mosaic always centers the image, vertically and horizontally. You may not want this and prefer, for example, that the images always show their top (imagine a collection of busts of several people). For this, there is the _Item focal point for background image_ option.

<!-- tabs:end -->

---

## Items Carousel

The line breaks created by the [Collection Items List](#collection-items-list) block may not please everyone. To present several items in a sequence and give your post a more "dynamic" feel, the carousel block may be ideal.

### Initial Block Settings

![Selecting the collection in the block](/_assets/gifs/blocks-items-carousel-1-en.gif)

In the editor, this block appears as "Tainacan Collection's Items Carousel". In the same way as in the settings of the [Collection Items List](#initial-block-settings) block, you can configure a search to show your items in the carousel. This way, they are fetched dynamically according to the search, sorting and filtering parameters you set. But this block also lets you hand-pick which items you want to show. Note that the options are exclusive: you use one strategy or the other. With manual selection, you add items through the modal and remove them in the list itself, by clicking the "X" button that appears above the added item.

With the items loaded, you may notice that the carousel does not move. In fact, it is only activated in the published version or in the preview of the post or page. Here in the editor, you will see an ordinary list with scrolling. Now we can make a series of settings available in the sidebar while the block is active.

### Collection Header

![Seeing the carousel in action in the theme](/_assets/gifs/blocks-items-carousel-2-en.gif)

![List of Items Carousel settings](/_assets/images/blocks_items_carousel_1-en.png ':size=200 :class=alignright')

The first option lets you decorate your block a little, adding a header of your collection at the start of the list. It should look like the one you see on the items page, but a smaller version, with the collection thumbnail in the middle, the header image on the right and the collection name on the left. You can set the background color of the header and of the text, and choose whether to show a "Collection" label before its name.

### Carousel Options

As in other blocks, you can choose whether to show the item titles below the thumbnail, with the "Hide title" option, which is on by default. The other options of the carousel are related to how it plays. They are:

- "Loop slides" - when it reaches the end of the list, the carousel goes back to the start;
- "Auto play" - play the carousel automatically;
- "Seconds before sliding to the next": the interval between each item change;
- Arrows: how the carousel navigation arrows are placed;

<br>

---

## Search Bar

This block is a little different from the previous ones. Instead of showing a preview of the complete items list, it takes you to the list. Think of it as a shortcut to the list, with a text search. The block basically offers a search bar in your post. The interesting part is that you can set up this bar in several ways.

### Initial Search Bar Settings

Setting up the block is simple: just click "Select search source" and choose where your search will go: the repository items list or the items list of a specific collection.

![Selecting the search source in the block](/_assets/gifs/blocks-search-bar-1-en.gif)

### Bar Alignment

At the top of the block, next to the usual block width and placement options, there are three alignment options, which refer to the alignment of the bar inside the block. By default, the bar is centered, but it can be aligned left or right.

### Bar Styles

In the sidebar, under the Styles tab, there are 3 styles that can be applied.

- The Default style offers a simple bar with a gray border and white background;
- The Alternate style starts with no border and a light transparent background. It is smaller at first and grows when you hover over the bar or click it. When active, a white border is shown;
- Finally, the modest "Stylish" style starts with only an icon and a wide rounded button, which expands to show the search field;

![Styles and alignment of the search bar](/_assets/gifs/blocks-search-bar-2-en.gif)

### General Bar Options

Once the style is chosen, you can set how wide the bar will be in its expanded version (the value is a percentage). We can also change the label shown inside the bar to something more specific, such as "Type here to search for paintings...".

But we do not need to stop there. As in the [Collection Items List](#collection-items-list) and [Items Carousel](#items-carousel) blocks, in this block you can show a collection header. You can set the height and background color of the header, and the color and size of the text. The height appears once the header is turned on. Note that by combining different styles and alignments, your bar and header will change somewhat:

![Collection Header settings](/_assets/gifs/blocks-search-bar-3-en.gif)

> [!WARNING]
> The Search Bar is one of the few blocks that does not allow more than one of its kind in the document. Once one is created, the option to insert a new one is disabled.

---

## Faceted Search

The **Faceted Search** is the most complex block the plugin offers. With it you show, on any page or post, the complete Items List as seen on the Tainacan [Items Pages](/tainacan-pages#collection-item-pages), including applying filters, using the advanced search, switching view modes and sorting, and pagination. It is a practical way to offer all these features on a page if you are using a theme that does not support the special pages the plugin registers, or if you want to customize the rest of the template a lot. It is also a more versatile alternative to the `shortcode` that was suggested before to render this list. See below:

### Initial Block Settings

![Selecting the collection in the block](/_assets/gifs/blocks-faceted-search-1-en.gif)

When inserting the block, I must set the search source. It can be the list of all items of the repository, the items list of a collection, or the list of items associated with a term. In the last two cases, a modal offers the available options to choose from. Once this is set, an illustrative picture appears where the List will be rendered. This is only a demonstration, because the complete list is too complex to be shown inside the editor, but you can see the results by previewing or publishing the page.

You may want to give your list more space right away, which can be done by setting the block to **Full width** or **Wide width**. Dozens of settings can be found in the sidebar. We detail them below and give three examples of results that can be achieved with these settings. In the examples, made with the Blocksy theme, the background color comes from a Group block around the Faceted Search, because the background color of the block itself did not show on the page:

<div style="display: flex; align-items: center; justify-contents: space-evenly;">
<div style="margin: 0 12px">

![Example of a configured list 1](/_assets/images/blocks-faceted-search-2-en.png)

</div>
<div style="margin: 0 12px">

![Example of a configured list 2](/_assets/images/blocks-faceted-search-3-en.png)

</div>
<div>

![Example of a configured list 3](/_assets/images/blocks-faceted-search-4-en.png)

</div>
</div>

<!-- tabs:start -->

#### ** Search Control Area **

The search control area is the horizontal bar above the filters region and the items list itself. Since the many controls available there may be too much for what you want to show in this block, most options let you hide some of these controls:

- **Hide search input**: hides the text search bar and the advanced search link together.
- **Hide advanced search**: does not show the advanced search link.
- **Hide "Displayed metadata" button**: hides the "Displayed metadata" button. Note that this button is only visible in the list if the current view mode allows it, such as Table and Records.
- **Hide sorting area**: hides the _dropdowns_ related to the sorting direction and to the metadatum by which the list is sorted.
- **Hide "Sort By" button**: hides only the _dropdown_ listing the different metadata by which the search is sorted.
- **Show inline View Mode options**: instead of a _dropdown_ with the view mode options, this setting shows only icons side by side for the user to choose from.
- **Show fullscreen Slides with other View Modes**: by default this mode is listed as a button next to the view options. With this setting, this distinction no longer exists.
- **Hide "View as..." button**: hides the "View as..." button, also called the exposers or alternative links button. This button opens a modal with options to share and access the items list in different formats.
- **Forced default view mode**: unlike collections, items lists of terms or of the repository have a default view mode set by the system: the Mosaic. With this option you can set which will be the initial view mode.
- **Forced enabled view modes**: in collections, these options come from the collection settings, and in terms and the repository, from the system. Here some view modes can be fully enabled or disabled for your theme. If only one mode stays active, it will be the default and no button to select the view mode will be offered.
- **Show "Filters" button inside the Search Control**: shows the button to show or hide filters inside the search control bar itself.

#### ** Filters Area **

The filters area is, by default, a sidebar next to the items list. These options let you change some of its behavior.

- **Hide Filters**: hides the bar completely, with no way to access it in this block.
- **Hide "Hide Filters" button**: does not offer the user the option to hide the filters bar.
- **Start with Filters hidden**: the filters panel starts hidden, but can still be opened with the "Show/hide filters" button;
- **Filters as a Modal**: shows the filters as a full screen modal instead of a sidebar, on top of the items list.

#### ** Pagination Area **

Pagination is essential to keep the search light when there are very long lists of results. By default, it is controlled in the bar below the items list, showing 12 items at a time, unless the user sets it differently.

- **Hide pagination area**: hides the pagination controls completely, so only one page can be seen in this block, the first one.
- **Hide "Items per Page" button**: hides the button where you select how many items per page are shown.
- **Hide "Go to Page" button**: hides the button that lets you easily jump from one page to another.
- **Default number of items per page**: useful especially if some of the controls above were hidden; here you can set the number of items per page that is loaded, forcing this value over the one set by the user.

#### ** Colors and Sizes **

Besides the behavior and presence of certain elements in the block, you can also set the color of several interface components, and other aesthetic settings:

- **Base font size**: by default, all interface elements are scaled from a _16px_ font. This option lets you raise or lower this value to improve the readability of your list.
- **Filters Area Width (%)**: the filters panel takes at most _20%_ of the items list (and at least _154px_). This setting lets you change this value, giving more or less space to the filters.
- **Background color**: the background color of the items list as a whole;
- **Link and Active Main color**: in the interface, links and some icons are colored to show their active state. By default this color is the Tainacan _Turquoise Blue_, but themes can set other colors. With this setting you can override this value;
- **Tooltips background color**: the link color is usually too dark for tooltips (the little balloons with tips or content summaries). In this setting you can choose a lighter color for this purpose. This also affects the "Hide Filters" button.
- **Input Background color**: the color that appears in the background of text fields and other interface elements related to data entry. By default it is the same as the background and can be changed to a more prominent color.
- **Input Text color**: the color of the content of text fields and other interface elements related to data entry.
- **Input Border color**: the border color of text fields, checkboxes and similar.
- **Label Text color**: the color of field labels in the interface, such as the filter names.
- **Headings Text color**: the color of headings, that is, the main labels, such as the item names and the header of the filters section.
- **General Info Text color**: by default this color is a gray used for secondary information in the interface. For example, the values of less important metadata and the icons of the search control buttons.
- **Item Background color**: the color of each item unit in the list; by default it is the same as the background color.
- **Item Hover Background color**: the color of each item unit in the list when the mouse is over it.
- **Item Heading Hover Background color**: some items have a highlight color for the header of their view mode (such as cards, for example). In these cases, this is the color that appears in this region of the item when the mouse is over it.

<!-- tabs:end -->

> [!WARNING]
> The Faceted Search is one of the blocks that does not allow more than one of its kind in the document. Once one is created, the option to insert a new one is disabled. This is because any search adds parameters to the site URL that would cause conflicts between different lists.

---

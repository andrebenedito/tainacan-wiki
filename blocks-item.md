# Item Blocks

Item blocks are blocks related to submitting or displaying a single item. There are currently 2 blocks of this kind:

1. The [Item Media Gallery](#item-media-gallery)
2. The [Item Submission Form](#item-submission-form)

---

## Item Media Gallery

[Released in version 0.19](https://tainacan.org/?p=10616 ":ignore"), this block offers a way to show the item media on any page or post, the same way they are shown on an item page in themes that support Tainacan. In short, it is a gallery with the main Document and the Attachments of the item, shown in a carousel with zoom and navigation features.

### Initial Block Settings

In the editor, the block appears as "Tainacan Item Media Gallery". As soon as you insert the block, you need to select which item will be shown. To do this, click "Select item", first choose the collection where it will be searched and then the item itself, and confirm with "Create gallery from this item". Once selected, the block loads the media gallery. To keep this block from weighing down the editing, its carousel navigation and zoom lightbox features are disabled in the editor. To see them in action, you need to publish or preview the page.

![Setting up the item media gallery block](/_assets/gifs/blocks-item-gallery-1-en.gif)

### Block Settings

In the side panel of the block editor, there is a series of settings to change the look and behavior of the gallery. See details about some of these options below.

![Setting up options of the item media gallery block](/_assets/gifs/blocks-item-gallery-2-en.gif)

<!-- tabs:start -->

#### ** Media item sources **

Here you decide whether the block should show the Document, the Attachments or both together. This way, you can have more than one of these blocks on the page if you want to show these elements in different ways.

#### ** Layout elements **

The media gallery can work in different modes. If set to show only the thumbnails carousel, clicking them opens the lightbox. If set to show both the main slider and the thumbnails carousel, the thumbnails help navigate the main slider, and clicking the main slider opens the lightbox. If your files are mostly documents such as PDFs or audio, and a zoom lightbox makes no sense for your gallery, you can disable the feature in this section.

#### ** Main slider settings **

Here you can set:

- The size of the main slider navigation arrows;
- The maximum height of the main slider (relative to the screen size);
- The maximum width of the main slider (relative to the area where the block is inserted);
- The option to hide the file name in the slider;
- The option to hide the file caption in the slider;
- The option to hide the file description in the slider;
- Whether to show the media download button;

#### ** Thumbnails settings **

Here you can set:

- The maximum width of the thumbnails carousel (relative to the area where the block is inserted);
- The width of the thumbnails carousel items;
- The option to hide the file name in the carousel;
- The option to hide the file caption in the carousel;
- The option to hide the file description in the carousel;

#### ** Lightbox settings **

Here you can set:

- The color scheme of the lightbox where the image zoom is shown (light or dark);
- The option to hide the file name in the lightbox;
- The option to hide the file caption in the lightbox;
- The option to hide the file description in the lightbox;

<!-- tabs:end -->

### What's new in the gallery

- **Thumbnail size and cropping** (since version 0.21.5): the gallery can load images uncropped or in other sizes, with the "Thumbnails have fixed height" option. On the public theme pages, this depends on the theme settings (such as those of the Blocksy integration plugin);
- **Fullscreen for URL documents** (since version 1.3): with the "Allow fullscreen on forced iframe" option, URL documents shown in an iframe can be opened in fullscreen;
- **PDF cover instead of the reader** (since version 1.4): the "Show PDF cover instead of embedded reader" option shows a preview image of the PDF, instead of loading the reader on the page;
- **"Expand" button** (since version 1.4): it appears next to the download button and opens the image or the PDF cover in the enlarged viewer. Videos, audio and embedded content keep their own controls;
- **Thumbnails layout** (since version 1.4): in the thumbnails settings, the "Layout" option offers Carousel (default), Grid or List. This also applies to the items gallery block.

## Item Submission Form

In Tainacan version 0.17, a new item submission feature was introduced, made possible by this block and some collection settings. To understand how it works, we recommend reading the page that covers the subject as a whole: [Item Submission](/item-submission).

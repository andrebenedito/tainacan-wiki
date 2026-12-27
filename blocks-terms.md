# Terms Blocks

If your repository has taxonomies with several terms, it may be a good idea to present them on the home page or in a post introducing the collection. For these situations, it is worth using a terms block. Tainacan currently offers two of them:

1. The [Terms Carousel](#terms-carousel)
2. The [Terms List](#terms-list) _(Static)_

Also see a similar block:

- [Facets List](/blocks-facets#facets-list);

---

## Terms Carousel

To present several terms in sequence and give your publication a more "dynamic" feel, the Terms Carousel block is ideal.

### Initial Block Settings

![Selecting the terms in the block](/_assets/gifs/blocks-terms-carousel-1-en.gif)

To start, choose the Taxonomy from which the terms will be loaded. Then choose the terms that will be added to the block. You add terms through the modal and remove them in the list itself, by clicking the "X" button that appears above the inserted term.

With the terms loaded, you may notice that the carousel does not move. It is actually only activated in the published version or the preview of the post or page. Here in the editor, you will see a regular list with a scroll. Note that clicking a term takes you to the [Term Items List](/tainacan-pages#term-item-pages). Now we can make a series of settings available in the side panel while the block is active.

### Term View Modes

![Seeing the carousel in action in the theme](/_assets/gifs/blocks-terms-carousel-2-en.gif)

By default, the Terms Carousel, like the [Collections Carousel](/blocks-collections#collections-carousel), looks quite different from the [Items Carousel](/blocks-items#items-carousel), because three images appear in each carousel unit. These images are from Items: actually, the first three items in the list of this term. This way the block gives you a preview of what that list is like. If, instead of the **Items's grid**, you want to show the term **Thumbnail**, just switch it in the block settings in the editor sidebar.

### Carousel Options

As in other blocks, you can choose whether or not to show the term name below the image. The other carousel options are about playback. They are:

- "Loop slides" - When the end of the list is reached, the carousel goes back to the beginning;
- "Auto play" - Play the carousel automatically;
- The interval, in seconds, between each term change;
- Arrows position: how the carousel navigation arrows should be placed;

<br>

---

## Terms List

With the Terms List block, you manually select which terms you want to show in a list that wraps into lines.

> [!WARNING]
> One drawback is that this is a **static block**. This means that the selected terms (name and image) are saved in the block settings in the post, and are not updated if you change the term settings. Suppose you chose some terms, saved your post and, a few days later, changed the name or the image of one of those terms. When you go back to the block, these changes will not be reflected, and you will need to repeat the selection. So we recommend using it with care and, if possible, using the [Terms Carousel](#terms-carousel) block instead.

### Initial Block Settings

To start, choose the Taxonomy from which the terms will be loaded. Then choose the terms that will be added to the block. You add terms through the modal and remove them in the list itself, by clicking the "X" button that appears above the inserted term. Clicking a term takes you to the [Term Items List](/tainacan-pages#term-item-pages).

With the terms loaded, we can make some settings available in the side panel while the block is active.

![Initial Block Settings](/_assets/gifs/blocks-terms-list-1-en.gif)

### Terms Display Settings

This block offers two view modes, available on the block top bar:

<!-- tabs:start -->

#### ** Terms Grid **

The default mode is the terms grid, which shows the term images (185px _x_ 185px) with their names below. In this mode, you can set whether the term name should be shown.

#### ** Terms List **

The terms list gives a simpler view, with smaller images (54px _x_ 54px) and the names beside them. In this mode, the "Image" option lets you hide the image, which is ideal for terms without images. It only appears in list mode.

<!-- tabs:end -->

# Files upload and edition

Although it can be a URL to an external source, a Tainacan item usually has its Document set as a file, such as an image, video, audio or PDF, stored in the WordPress database. It can also have attachments - also files - that give more information about the item. On this page we cover some processes for submitting these files, adding items in bulk from files and editing images directly in the _WordPress_ dashboard;

## Understanding the submission flow

All files used in Tainacan can also be seen in the _WordPress Media Library_, but there are differences between the upload flow of the media library and that of Tainacan itself. The image below helps us understand a bit of what happens behind the scenes:

![Differences in the file upload flow](/_assets/images/uploads-en.png  ':class=alignwide')

When you upload a file directly to the _WordPress Media Library_, it is stored in the _WordPress_ uploads folder structure, following a folder system like the one shown, where files are organized by date. This organization can be changed in _WordPress_ itself or with plugins.

> [!NOTE]
> When you add a Document or Attachment to a Tainacan item, however, uploading it in the media modal opened by Tainacan stores the file in another structure, which uses the IDs of the current collection and item. Because of this, when you open a media modal from the Tainacan item editing screen, **it only shows files linked to the item and the option to upload new ones**.

This way we can ensure, for example, privacy control of the files (which can still be improved, as [explained in this article](/optimization#hardening-wordpress)). Note that private items have a different prefix: \_x\_.

> [!WARNING]
> This organization means that one file cannot be used by two items, for example. This matters, though, because without this restriction their privacy could not be guaranteed, since one item could be public and the other private.

So:

1. For a file to be used by an item, it must be uploaded specifically to that item.
2. A file uploaded directly to the _WordPress Media Library_ can only be referenced in the item through its public link, but it will not "belong" to the item;

People often want to use files uploaded to the media library in items, because this area is right at hand when you enter the WordPress admin. Also, uploading many files item by item can be tedious. There are two ways to solve this, which we mention further on: [adding items in bulk from files](#bulk-adding-files) and [importing files and attachments via CSV](/importers#import-files-and-attachments);

## WordPress Media Library

As mentioned, all files used in Tainacan are stored in the _WordPress Media Library_, where files that are images can also be edited.

### Upload images

1. Go to the _WordPress_ _dashboard_;

2. In the left sidebar, click _"Media"_ and then _"Library"_;

3. On the _"Media Library"_ screen, click _"Add Media File"_ in the upper left corner;

4. Drag or select the _image_ you want to add.

   ![Upload an image to the library](/_assets/gifs/inserindo-imagens-biblioteca-en.gif)

### Edit images

1. Go to the _WordPress_ dashboard;

2. In the left sidebar, click `Media` and then `Library`;

3. Select the image you want to edit;

4. Click `Edit Image`;

5. Make the edits you want, with the buttons at the top of the image:

   **"Crop"**: drag over the image to choose the area, or fill in the **"Crop Image"** fields, and click **"Apply Crop"**;

   **"Scale"**: opens **"Scale Image"**, to change the width and height;

   **"Image Rotation"**: opens a menu with the options to rotate 90° left, rotate 90° right, **"Rotate 180°"**, **"Flip vertical"** and **"Flip horizontal"**.

6. Click **"Save Edits"**. If you change your mind, use **"Undo"** or **"Cancel Editing"**.

![Edit an image in the library](/_assets/gifs/editando-imagens-biblioteca-en.gif)

---

## Content extracted from the document

When the "PDF content extraction" option is on in the Settings (see [PDF Indexing](/indexing-pdf.md)), Tainacan extracts the text of the item document for search. Since version 1.2, this text can be checked and corrected. To do this, also turn on the "Document content editing" option in the collection settings, under "Item edition form options". Then:

1. In the item editing form, click the **"Document content"** button, next to the icons to edit and remove the document;
2. In the window that opens, correct the extracted text and save;
3. If you prefer, use the window button to request a new extraction and check the result.

> Note: The extraction does not do character recognition (OCR). PDFs that are only scanned images may have no text extracted.

## Alternative text generated with AI

Since version 1.2, Tainacan can generate the alternative text (alt) of images with artificial intelligence, using WordPress's own AI plugin. You need:

- WordPress 7.0 or higher, with the AI plugin installed;
- An AI connector with a model able to read images, set up in "Settings" → "Connections";
- Alternative text generation turned on in "Settings" → "AI", in WordPress.

With this, in the item form, below the "Alternative text" field, the **"Generate with AI"** button appears. Documents and attachments have the same option in the WordPress media library.

!>**Warning**: The image is sent to the server that runs the AI model, even if the item is private. We recommend not using this feature on private items or items with sensitive content.

## Add an image to an item

Images can be added directly to the item, without first adding them to the Media Library. There are three ways to do this:

- **Add the image to each item individually;**
- **Add images in sequence to a set of items;**
- **Add images in bulk.**

Adding images individually is best when there are few items to receive images. Adding images in sequence suits a set of items, from two up to all items on the same page. Adding images in bulk is meant for a large number of items.

### Add an image individually

1. Go to the _WordPress_ dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click _"Tainacan"_;

   ![Go to the dashboard](/_assets/images/051-en.png)

3. Select a collection;

4. Select the _item_ you want and click _"Edit item"_;

   ![Go to the dashboard](/_assets/images/selecione_a_imagem-en.png)

5. Click _"File"_. This button only appears when the _item_ has no document yet; if it already has one, click the pencil icon over the document to replace it;

   ![Go to the dashboard](/_assets/images/138-en.png)

6. Select an _image_ that is already in the _Media Library_ or upload an _image_ from your computer;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/M24K-V_FmMw" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

7. Click _"Select file"_;

   At the _bottom of the page_, a progress bar shows:

   * The last time the changes were saved.

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/Eshy6yVO8Nw" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

8. In the lower right corner of the screen, click:

![Go to the dashboard](/_assets/images/141-en.png)

- **"Send to trash"**, to send the _item_ to the trash;
- **"Finish"**, to confirm the changes made to the item.

> Note: to change the _status_ of the _item_ (for example, to _"Draft"_), use the _"Status"_ menu at the top of the form.

### Add images in sequence

1. Go to the WordPress _dashboard_;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click _"Tainacan"_;

   ![Go to the dashboard](/_assets/images/051-en.png)

3. Select a _collection_;

4. Click the _checkboxes_ of the _items_ you want to edit;

   I. All items on the page can be selected by clicking "Select all items on page".

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/SWJlSRaveZ4" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

5. Click "Actions for the selection" and then "Edit selected items in sequence";

   ![Go to the dashboard](/_assets/images/143-en.png)

6. Click "File" (or the pencil icon, if the item already has a document);

   ![Go to the dashboard](/_assets/images/138-en.png)

7. Select an image that is already in the Media Library or upload an image from your computer;

8. Click "Select file";

   I. At the bottom of the page, a progress bar shows:

   i. The current item and the total number of items;

   ii. The last time the changes were saved;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/M24K-V_FmMw"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

9. In the lower right corner of the screen, click:

   I. "Previous", to go back to the previous item;

   II. "Next", to go to the following item.

   Changes are saved automatically, as the progress bar at the bottom shows.

   ![Go to the dashboard](/_assets/images/144-en.png)

### Bulk adding files

> [!TIP] See [Import files and attachments](/importers#import-files-and-attachments) to learn how to add images in bulk.

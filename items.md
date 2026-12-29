# Items

**Items** are the actual content of the Tainacan repository, represented by paintings, films, books and so on. In Tainacan, items are organized into **collections**, and each collection has a set of metadata, configured according to the characteristics of the items that will be part of it.

> In WordPress terms, each item is a "post", and its post type represents its collection

An item is the set of a document (media, text or URL), metadata and, possibly, attached documents.

<!-- tabs:start -->

#### ** Create **
## Create Items

1. Go to the *WordPress* dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![Open the WordPress dashboard and select Tainacan in the side menu](/_assets/images/abrir-tainacan-en.png)

3. In the "Collections" section, click "Items list" on the card of the collection you want;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

4. Click "Add new", in the upper left corner, and select the option you want:

   ● Click "Add one item" to submit a single item;

   ![“Add new” menu open, with “Add one item” indicated](/_assets/images/Criar_Itens_Adicionar_novo-en.png)

   ● Click "Bulk add items" to add items in a batch. See Bulk Actions to learn more;

   ● Click "Import items" to add a large batch of items. See Bulk Actions to learn more;

5. Choose the kind of media that will make up the item:

   ● **"File"**: Upload a file such as images, audio, text files, videos, etc., from your computer, or select one from the WordPress media library. See the WordPress article on file compatibility to learn more;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/LSNu9qV-htM" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

   ● **"Text"**: A field for plain text, without formatting;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/v_wOBFRtb1Y" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

   ● **"URL"**: Lets you embed multimedia links from many sites, such as YouTube, Vimeo, etc.;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/fh5KLS70Z-o" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

   > Note: If the collection is set to require a document (since version 1.5), the item can be saved as a draft without a document, but it can only be published with a file, text or URL actually filled in. Choosing only the document type is not enough. See Collections to learn more.

   > Note: Since version 1.5.2, you can also drag a file from your computer and drop it on the document area, empty or already filled. While the file is over the area, the message "Drop the file here to set it as the item document." appears, and a bar shows the upload progress. If the item already has a document, Tainacan asks before replacing it, and the previous file stays in the attachments. If you drop several files, only the first one becomes the document. This feature only appears when the "File" document type is enabled in the collection.

   ![Document area with the message to drop the file there to set it as the item document](/_assets/images/area-do-documento-arrastar-e-soltar-en.png)

6. Set a thumbnail for the item

   > Note: Main documents in PDF, image, video and URL formats generate their own thumbnail automatically.

   > Note: Even in these cases, you can change the thumbnail normally.
   >
   > i. Click the "pencil icon" on the square that shows the thumbnail;
   >
   > ii. Select the file from the media library or upload it from your computer.

7. Set the status of the item:

   > Note: Since version 0.21.12, the status selector is in the upper right corner of the form, above the document, and briefly explains what each status means. In a new item, the selector shows "Automatic draft" and is locked: the status is chosen in the "Ready to create this item?" window, which opens when you click "Create item" (see step 10). After the item is created, the status can be changed in this selector.

   ● **"Published"**: The item can be seen by everyone;

   > ○ Note: The visibility of the item to the outside public is defined by the collection status.

   ● **"Private"**: The item is visible only to whoever created it and to those allowed to view other people's private items. See User Capabilities to learn more;

   ● **"Pending"**: The item is not published yet, not even privately, and has no URL of its own. It indicates that the item is ready to be reviewed and published by someone allowed to do so. Available since version 0.21.14.

   > Note: Unlike a draft, a pending item can only be saved with all required metadata filled in.

   > Note: Users who can edit items, but cannot publish them, can save their own items as draft or pending. Publishing requires the "Publish items" capability. To edit or delete private items, there are the specific capabilities "Edit private items" and "Delete private items", separate from the capability to edit other people's items. See User Capabilities to learn more.

   > Note: In the collection items list, pending items appear in the "Pending" tab.

   ![Item form with the status options open: Published, Private, Pending and Draft](/_assets/images/Criar_Itens_Status_item-en.png)

8. Set whether the item can receive comments;

   a. You can only allow comments on items if the feature is enabled in the collection settings;

   b. Comments can be managed in the comments section of the WordPress dashboard. Learn more in the WordPress documentation;

   ![Item creation form with the “Allow comments” option highlighted](/_assets/images/Criar_Itens_Permitir_Comentarios-en.png)

   > Note: Since version 0.21.12, the form can show the "Publication data" section (its label can be changed in the collection settings), with the item author, the slug (the part of the URL that identifies the item), the status and the comments option. This section only appears if the collection administrator turns on at least one of the options "Allow changing the item slug", "Allow changing the item author" or "Allow enabling comments on items", under "Item edition form options", in the collection settings. When you change the author, a warning is shown and the change only applies after it is confirmed. Warning: the original author may lose permission to edit the item.

9. Fill in the fields available in the metadata section:

   a. Each collection offers a set of metadata to fill in, according to the metadata settings of the repository and of the collection. See Metadata and Collections to learn more;

   b. Metadata set as "required" do not let the item be saved as draft or published if they are not filled in. See Metadata and Collections to learn more.

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/o8--OSPVm1Y" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

10. To finish creating the item, choose one of the options below:

    ● **"Create item"**: Opens the "Ready to create this item?" window, where you choose the status ("Published", "Private", "Pending" or "Draft") and confirm with "Create item". Remember that the visibility of the item is also restricted by the collection status;

    ● **"Discard"**: Creating the item is stopped, and the filled fields are not saved.

    ![Footer of the item creation form, with the “Discard” and “Create item” buttons](/_assets/images/Criar_Itens_Descastar_Rascunho_Salvar-en.png)

    ![Window asking if everything is ready to create the item, with the status choice](/_assets/images/janela-tudo-pronto-para-criar-item-en.png)

    > Note: Up to version 0.21.11, the footer had the "Publish" and "Save as draft" options. Since version 0.21.12, the status is chosen in the confirmation window and, afterwards, in the selector at the top of the form (see step 7).

#### ** Edit **
## Edit Items

1. Go to the WordPress dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![Open the WordPress dashboard and select Tainacan in the side menu](/_assets/images/abrir-tainacan-en.png)

3. In the "Collections" section, click "Items list" on the card of the collection you want;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

4. Click the "pencil icon" next to the information of the item you want to edit:

   ● You can use filters or the search field to find the item;

   ● All fields of the item can be changed, including the document, attachments and thumbnail;

   ● Items cannot be moved from one collection to another

   ![Items list with the pencil icon of an item highlighted](/_assets/images/Editar_Itens_Selecionar_Lapis-en.png)

5. To finish editing the item, choose one of the footer options:

   ● **"Finish"**: The changes to the item are saved and the form is closed;

   ● **"Send to trash"**: The item is sent to the trash.

   > Note: To change the item status (for example, back to "Draft"), use the status selector in the upper right corner of the form. Up to version 0.21.11, the footer had the "Update", "Send to trash" and "Return to draft" options.

   ![Item form with the “Send to trash” and “Finish” buttons highlighted](/_assets/images/Editar_itens_lixeira_rascunho_atualizar-en.png)

#### ** Delete **
## Delete Items

1. Go to the WordPress dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![Open the WordPress dashboard and select Tainacan in the side menu](/_assets/images/abrir-tainacan-en.png)

3. In the "Collections" section, click "Items list" on the card of the collection you want;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

4. Click the "trash icon" next to the information of the item you want to delete:

   ● You can use filters or the search field to find the item;

   > Note: Deleting the item also deletes its document, metadata values and attachments.

   !>**Warning**: Delete the item only if you are sure there will be no serious loss of information. See Activity Log to learn more.

   ![Items list with the trash icon of an item highlighted](/_assets/images/Editar_Itens_Selecionar_Lixeira-en.png)

### Restore items from the trash

When you delete an item from a collection in Tainacan, it is sent to the trash. Before deleting an item permanently, you can restore it from the trash. To restore items from the trash in bulk, see the Bulk Actions section.

1. Files sent to the trash are available in the collection's *"Trash"* tab;

   ![Collection “Trash” tab highlighted, with an arrow pointing to the deleted item](/_assets/images/Restaurar_Item_da_Lixeira-en.png)

2. Click the arrow to the left of the *"trash icon"* of each item you want to restore. When you restore an item from the trash, it goes back to its previous status, *published* or *private*.

   ![Item in the trash with the restore arrow highlighted](/_assets/images/Restaurar_botão-en.png)

### Delete permanently

When you delete an item from a collection in Tainacan, it is sent to the trash. Before deleting an item permanently, you can restore it from the trash. To permanently delete items in the trash in bulk, see the Bulk Actions section.

1. Files sent to the trash are available in the collection's *"Trash"* tab;

   ![Collection “Trash” tab highlighted, with an arrow pointing to the deleted item](/_assets/images/Deletar_Item_da_Lixeira-en.png)

2. Click the *"trash icon"* to the right of the item information. Once an item is permanently deleted, it cannot be recovered.

   ![Item in the trash with the permanent delete icon highlighted](/_assets/images/Deletar_Permanente_Item-en.png)

<!-- tabs:end -->

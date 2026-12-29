# Bulk Actions

Tainacan lets you run bulk actions. You can create, edit, import and delete items in bulk with a few clicks.

## Bulk Create Items

Bulk creating items is different from importing items from a ".csv" file. Unlike the latter, which is done in the Tainacan importers section, bulk creation is done directly from the collection admin panel, by uploading the main documents that will make up the collection.

> Note: If you have a structured and treated items base in a spreadsheet, consider using the "CSV Importer".

> Note: What sets "Bulk add items" apart from "Add one item" is how the main document is defined. In the latter, filling in the metadata does not depend on a document linked to the item. In the former, the metadata are filled in from the upload of the set of main documents.

!>**Warning**: By default, Tainacan uses the file name as the item's main "Title".

1. Go to the *WordPress* dashboard;

    ![WordPress dashboard with the left sidebar highlighted](/_assets/images/Painel_Adm_WordPress-en.png)

2. In the left sidebar, click Tainacan;

    ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/Painel_Acesso_Tainacan-en.png)

3. In the "Collections" section, click "Items list" on the card of the collection where you want to create the items;

    ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

4. Click "Add new" and select the "Bulk add items" option;

    ![“Add new” button menu open, with the “Bulk add items” option indicated](/_assets/images/Adicionar_novo_Itens_Massa-en.png)

5. Click or drag the media of the items you want to create to the "Documents upload" field;

    ![“Bulk add items” screen, with the “Documents upload” field highlighted](/_assets/images/Itens_em_masas_Envio_arquivos-en.png)

6. The selected files are uploaded automatically, and the upload progress can be followed in real time. At the end, the message "Process completed" appears. Each uploaded file already creates an item, with draft status until it is edited;

    ![Bulk upload finished, with arrows pointing to the “Process completed” notice and to each uploaded file](/_assets/images/Itensemmassaconcluidouploadarquivos-en.png)

    > [!TIP] New media files can be added at any time on this same screen while documents are being uploaded;

7. When the process is complete, you can:

    a. **"Sequence edit items"** to edit each media individually in sequence. See Edit Items in Sequence;

    b. **"Bulk edit items"** to edit information common to all files uploaded in this operation. See Bulk Edit Items;

    c. **"Cancel"** to end the operation. Media files whose upload is already complete remain available in the WordPress "Media Library".

!>Warning: All values entered via bulk edition are assigned to all items created in bulk.

![Footer of the bulk upload screen with the “Sequence edit items” and “Bulk edit items” buttons highlighted](/_assets/images/Itensemmassacomandosfinais-en.png)

### Bulk Edit Items

1. In the "Collections" section, click "Items list" on the card of the collection that holds the items you want to edit;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

2. Click the checkbox (to the left of the item thumbnails) of each one you want to edit, or click "Select all items on page";

   ● If you want, you can also select all items of the collection. To do this, first click "Select all items on page" and then click "Select all N items" (the number changes with the selection). This option only appears when there are more items than fit on the page.

   ![Items list with two items checked in the selection boxes](/_assets/images/Acoes_em_Massa_Editar_Itens_selecao-en.png)

   ![Option to select all items of the collection](/_assets/images/Acoes_em_massa_selecionar_todos-en.png)

  3. On the right, click "Actions for the selection";

     ![Items list with the “Actions for the selection” button highlighted](/_assets/images/Acoes_em_massa_Acoes_para_selecao-en.png)

  4. Select "Bulk edit selected items";

     ![“Actions for the selection” menu open, with “Bulk edit selected items” indicated](/_assets/images/editaritensselecionadosemmassa-en.png)

  5. Select the metadatum you want to edit in the window that opens;

     ![“Bulk edit items” window, with the metadata selector highlighted](/_assets/images/Acoes_em_massa_selecionar_metadado-en.png)

6. Then select an action. The actions offered depend on the metadatum: a metadatum with the "Allow multiple values" setting enabled offers all the actions below; a single-value metadatum offers only "Set new value", "Clear values" and "Copy value from". Once chosen, the metadatum and the action are locked; to change them, cancel the criterion:

   ○ **"Add value"**: To add a new value to a metadatum with the "Allow multiple values" setting enabled;

   ![Bulk edit with the “Add value” action and the new value filled in](/_assets/images/Acoes_em_massa_adicionar_valor-en.png)

   ○ **"Set new value"**: To add a new value to the metadatum.

   I. If the selected items have values, they are replaced by the new value;

   ![Bulk edit with the “Set new value” action and the chosen value](/_assets/images/Acoes_em_massa_atribuir_novo_valor-en.png)

   ○ **"Replace value"**: To change an existing value to another one;

   I. A field to select the value to be replaced is shown, and another field is shown to enter the new value.

   ![Bulk edit with the “Replace value” action, with the old and the new value](/_assets/images/Acoes_em_massa_substituir_valor-en.png)

   ○ **"Remove a value"**: To remove a specific value from a metadatum with the "Allow multiple values" setting enabled;

   I. A field to select the value to be removed is shown on the right.

   ![Bulk edit with the “Remove a value” action and the term to remove](/_assets/images/Acoes_em_massa_remover_um_valor-en.png)

   ○ **"Clear values"**: To remove all values of a metadatum;

   ![Bulk edit with the “Clear values” action on the Description metadata](/_assets/images/Acoes_em_massa_limpar_valores-en.png)

   ○ **"Copy value from"**: To copy the values from another metadatum of the item. This action only appears when the collection has another metadatum of the same type;

   I. A field is shown to select the metadatum the value will be copied from. Note that the source and target metadata types must be the same. The following table shows the restrictions between metadata settings for copying.

   ![Bulk edit with the “Copy value from” action and the source metadata](/_assets/images/Acoes_em_massa_copiar_valor-en.png)

   | Target metadatum                  | Source metadatum                   | Can be copied |
   | --------------------------------- | --------------------------------- | ----------------- |
   | Single                           | Single                           | Yes               |
   | Multiple                          | Single                           | Yes               |
   | Single                           | Multiple                          | No               |
   | Multiple                          | Multiple                          | Yes               |
   | Any                          | Compound                          | No               |
   | Single                           | Single child (compound metadatum) | Yes               |
   | Multiple                          | Single child (compound metadatum) | Yes               |
   | Single child (compound metadatum) | Single                           | No               |
   | Single child (compound metadatum) | Multiple                          | No               |

7. When you finish setting up the change, click the confirm button (the check mark in a circle, on the right) to add the criterion to the queue. It does not run the action yet;

   ● Or click the "cancel icon", next to it, to discard the criterion;

   ● To make more than one change at once, click "New bulk edit criterion" and repeat steps 5 to 7;

   ![Bulk edit with the button that confirms the criterion highlighted](/_assets/images/Acoes_em_massa_botao_play-en.png)

8. Click "Apply to N items" (the number changes with the selection) to run the changes. The edition is added to the processes queue, and the "View processes" link shows its progress.

   ![Bulk edit with the “Apply to 2 items” button highlighted](/_assets/images/Acoes_em_massa_botao_concluir-en.png)

   > **Note**: Besides metadata, bulk edition lets you change the following settings of each item:
   >
   > **"Status"**: You can change this setting to: "Published", "Private", "Pending", "Draft" and "Trash";
   >
   > **"Authorship"**: You can change the author of the items;
   >
   > **"Allow comments"**: You can change this setting to: "Open" and "Closed".

-----

## Bulk Delete Items

1. In the "Collections" section, click "Items list" on the card of the collection that holds the items you want to delete;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

2. Click the checkbox (to the left of the item thumbnails) of each one you want to delete, or click "Select all items on page";

   ● If you want, you can also select all items of the collection. To do this, first click "Select all items on page" and then click "Select all N items" (the number changes with the selection). This option only appears when there are more items than fit on the page.

   ![Items list with two items checked in the selection boxes](/_assets/images/Acoes_em_Massa_Editar_Itens_selecao-en.png)

3. On the right, click "Actions for the selection";

   ![Items list with the “Actions for the selection” button highlighted](/_assets/images/Acoes_em_massa_Acoes_para_selecao-en.png)

4. Select "Send to trash" to delete the selected items;

   ○ A confirmation window is shown; confirm the operation.

   ![“Actions for the selection” menu open, with “Send to trash” indicated](/_assets/images/Acoes_em_massa_enviar_lixeira-en.png)

   ![Confirmation window for sending to the trash](/_assets/images/Acoes_em_massa_enviar_lixeira_confirmacao-en.png)

### Bulk delete permanently or restore items from the trash

1. Files sent to the trash are available in the collection's "Trash" tab;

   ![Items list with the “Trash” tab highlighted](/_assets/images/Acoes_em_massa_itens_no_lixo-en.png)

2. Click the checkbox (to the left of the item thumbnails) of each one you want to delete permanently, or click "Select all items on page";

   ○ If you want, you can also select all items in the trash. To do this, first click "Select all items on page" and then click "Select all N items" (the number changes with the selection). This option only appears when there are more items than fit on the page.

   ![Trash items checked in the selection boxes](/_assets/images/Acoes_em_massa_selecao_itens_lixeira-en.png)

3. On the right, click "Actions for the selection";

   ![Collection trash with the “Actions for the selection” button highlighted](/_assets/images/Acoes_em_massa_Lixeira_Acoes_para_selecao-en.png)

  4. Click "Delete permanently" to delete the items irreversibly;

     !>**Warning**: Once an item is permanently deleted, it cannot be recovered.

     ![“Actions for the selection” menu in the trash, with “Delete permanently” indicated](/_assets/images/Acoes_em_massa_Deletar_permanentemente-en.png)

     A warning window asks for confirmation. Confirm to delete, or click "Cancel" to give up.

     ![Confirmation window for the permanent deletion](/_assets/images/Acoes_em_massa_Deletar_permanentemente_confirmacao-en.png)

  5. Or click "Restore from trash" to restore the selected items to the collection.

     ![“Actions for the selection” menu in the trash, with “Restore from trash” indicated](/_assets/images/Acoes_em_massa_Restaurar_do_Lixo-en.png)

-----

## Edit Items in Sequence

1. In the "Collections" section, click "Items list" on the card of the collection whose items you want to edit;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

2. Click the checkbox (to the left of the item thumbnails) of each one you want to edit, or click "Select all items on page";

   ● If you want, you can also select all items of the collection. To do this, first click "Select all items on page" and then click "Select all N items" (the number changes with the selection). This option only appears when there are more items than fit on the page.

   ![Items list with three items checked in the selection boxes](/_assets/images/Acoes_em_massa_selecao_itens-en.png)

3. On the right, click "Actions for the selection";

   ![Items list with the “Actions for the selection” button highlighted](/_assets/images/Acoes_em_massa_Acoes_para_selecao-en.png)

4. Select "Edit selected items in sequence";

   ![Option to edit the selected items in sequence](/_assets/images/Acoes_em_massa_editar_em_sequencia-en.png)

5. Edit the fields you want. Changes are saved automatically when you leave each field;

   ![Editing an item in sequence, with an arrow pointing to the changed Title field](/_assets/images/Acoes_em_massa_editar_metadados-en.png)

  6. At the bottom of the page, a progress bar shows:

     ○ The current item and the total number of items;

     ○ The last time the changes were saved;

     ![Editing in sequence with the “Sequence editing: Item 1 of 3” notice highlighted in the footer](/_assets/images/Acoes_em_massa_barra_progresso-en.png)

7. When you finish changing the item shown, click **"Next"** to move to the following item (from the second item on, **"Previous"** goes back to the previous item). Since changes are already saved, there is no update button;

   ○ To leave the item as a draft, change the **"Status"** field to "Draft". The other options are "Published", "Private" and "Pending".

   ![Editing in sequence with the status selector and the “Next” button highlighted](/_assets/images/Acoes_em_massa_concluir_alteracoes-en.png)

8. On the last item, click "Finish" to go back to the items list.

   ![Last item of the editing in sequence, with the “Finish” button highlighted](/_assets/images/Acoes_em_massa_atualizar_concluir-en.png)

   > Note: By default, when sequence editing starts, the item metadata appear collapsed. To expand the metadata and see the filled values of each item, there are two ways: use the link above the metadata list, which expands or collapses all of them, or click one metadatum at a time.

## Import items

Import many items with pre-set metadata and filled values with the [.csv Importer](/importers#csv-importer-items).

------

## Import Taxonomies

Create taxonomies with controlled vocabularies and hierarchical values using the [Vocabulary Importer](/importers#csv-vocabulary-importer-taxonomies).

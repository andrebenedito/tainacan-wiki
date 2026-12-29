# Importers

Importers are the features that let you speed up the creation and update of items in Tainacan collections, or import an existing controlled vocabulary.

## CSV Importer (Items)

The CSV Importer lets users import items into a collection directly from a *.csv* file.

> [!TIP] See also how to [import Taxonomies](#csv-vocabulary-importer-taxonomies) to create controlled vocabularies or import thesauri.

### CSV parameters

The file to upload must be a standard *.csv*, where each row holds the information of one item and each column holds the values of one specific metadatum. In addition, the first row must contain the column headings.

**Example:**

| Metadata Column 1 | Metadata Column 2 | Metadata Column 3 |
| ----------------- | ----------------- | ----------------- |
| Metadata Value 1  | Metadata Value 2  | Metadata Value 3  |
| Metadata Value 1  | Metadata Value 2  | Metadata Value 3  |

When you start the import process, you must choose the encoding in which the *.csv* file was saved (usually UTF-8), the column separator character and the cell enclosure character. These options are set when you create the *.csv* file in a spreadsheet program (such as Microsoft Excel or LibreOffice Calc, for example).

In this section you also enter the character (or characters) used to separate multiple values within a single cell (we recommend the double pipe: "`||`").

After you configure the importer and select the target collection, the *.csv* file is uploaded and you can map the columns of the *.csv* to the metadata of the target collection.

If a metadatum was not created in the collection beforehand, you can create and map it on this same screen, or choose the option "Create metadatum" in the mapper. If you select this option, Tainacan will create the metadatum automatically when the importer runs.

> See how to [create metadata automatically](#create-metadata-automatically) in the section below to learn how to tell Tainacan the type and attributes of the metadata to create.

#### Special Columns

Each column of the *.csv* file must be mapped to a metadatum in the target collection. However, there are special columns that can be used to set other aspects of the item. For example, the item status can be set to "public", "draft" or "private".

The special columns that can be used are:

a. **`special_item_id`**: the ID of the item in the Tainacan database.

○ The `special_item_id` of an item is generated automatically by Tainacan when the item is created;

○ Each `special_item_id` in Tainacan is unique. Even when items are duplicated or cloned, a new `special_item_id` is generated;

○ The `special_item_id` of an item cannot be changed;

○ To update an existing item through the importer, this column must be in the *.csv* file, filled in with the IDs of the items you want to change. The "Repeated Item" option on the *.csv* importer screen must be set to "Update". To skip an item of the *.csv* file during the import, set this option to "Ignore".

b. **`special_item_status`**: the status of the item. Possible values are:

○ **`draft`**;

○ **`private`**;

○ **`publish`** (public);

○ **`pending`**;

○ **`trash`**.

c. **`special_document`**: lets you enter the item document. See [Import files and attachments](#import-files-and-attachments);

d. **`special_attachments`, `special_attachments|REPLACE`, `special_attachments|APPEND`**: lets you enter the attachments.

> [!TIP] See [Import files and attachments](#import-files-and-attachments);

e. **`special_comment_status`**: lets you set whether the items can receive comments. Possible values are:

○ **`open`** (open for comments);

○ **`closed`** (closed for comments).

f. **`special_item_author`** (since version 0.21.12): the author of the item, by WordPress username (login);

g. **`special_item_slug`** (since version 0.21.12): the slug of the item, the part of the address (URL) that identifies it. If the value already exists, Tainacan adds "-2", "-3" and so on.

> **Note**: If the "Allow comments" option is not enabled in the collection settings, users will not be able to comment on an item, even if it was imported with the value `open` in this special column.

**Example**:

| special_item_id | Metadata Column 1 | Metadata Column 2 | special_item_status | special_document                  | special_atachments                 |
| --------------- | ----------------- | ----------------- | ------------------- | --------------------------------- | ---------------------------------- |
| 001             | Metadata Value 1  | Metadata Value 2  | publish             | url:http://example.com/abcd       | file:http://yoursite.com/attachment1.frmt |
| 002             | Metadata Value 1  | Metadata Value 2  | draft               | file:http://yoursite.com/item2.frmt | url:http://example.com/abcd      |
| 003             | Metadata Value 1  | Metadata Value 2  | private             | text:sample text                  | file:http://yoursite.com/attachment3.frmt |

#### Import files and attachments

If you also have files to import that are related to the items of your *.csv* file, you can use some special columns for that.

Use `special_document` to set the document of your item, and `special_attachments` to add one or more attachments.

The values for `special_document` can be:

a. **`url`;**

b. **`file`;**

c. **`text`.**

**Example**:

```
name, special_document
A file, An image, An audio, file:http://example.com/image.jpg | file:http://example.com/doc.pdf
A youtube video, An external object, url:http://youtube.com/?w=123456
A text,text:This is a sample text
```

> **Note**: Since version 0.21.12, direct links to Google Drive files are also accepted as URLs. The file must be accessible to anyone with the link.

The values for `special_attachments` are just a list of files. If you want to add many attachments, use the separator character you set in the "multivalued cell separator" option of your *.csv* file. In both cases you can point to a file with a URL, or just with the file name. To point to the file name, you must set this option so that Tainacan finds the files on your server. You can upload them directly (via FTP, for example) and Tainacan will add them to your items.

**Example**:

```
name, special_attachments
An image,http://example.com/image.jpg
Several images,http://example.com/image.jpg%7C%7Chttp://example.com/image2.jpg%7C%7Chttp://example.com/image3.jpg
Images uploaded via FTP,myfolder/image.jpg||myfolder/image2.jpg
```

`special_attachments` has two variations, when the special column `special_item_id` is present:

- `special_attachments|REPLACE`: replaces the existing attachments with the list of files given in the _.csv_;
- `special_attachments|APPEND`: the default option, adds the files to the item attachments;

---

#### Create metadata automatically

When you map the columns found in the *.csv* file to the metadata of the target collection, you can select the "Create metadatum" option, and the importer will create the metadatum automatically while it processes the *.csv* file.

By default, the metadatum created is of type "Text" and "public", but you can tell Tainacan the type and other options of the metadatum at the beginning of the *.csv* file.

In the first row, where you set the name of each column, you can add some information that the importer will use to create the metadatum.

Each piece of information about the metadatum must be separated by the character "`|`".

The first piece of information must be the metadatum name, followed by the metadata type.

The metadata types currently supported natively are:

- `text` - Text
- `textarea` - Long Text
- `taxonomy` - Taxonomy: when this type is used, a new taxonomy is created.
- `date` - Date: values must be entered in the format YYYY-MM-DD (2018-01-01).
- `numeric` - Numeric
- `selectbox` - Selectbox
- `user` - User
- `relationship` - Relationship: values must be the ID of the related item.
- `compound([*metadatum name*|*metadatum type*,...])` - Compound metadatum: the list of metadata that make up the compound metadatum must be given between the parentheses, with the same syntax used for simple metadata

**For example**:

```
Name,Subject|taxonomy,Date of creation|date, "Rating|compound(Description|text,Score|numeric)
```

#### Taxonomy metadata information

If one of the columns of your CSV has values for a taxonomy metadatum and this taxonomy has a hierarchy, you can enter the hierarchy with the `>>` sign.

**For example**:

```
name, Category
Item name,Parent Category>>Child Category>>Grandchild Category
```

> This notation only works if the column is mapped to a Taxonomy metadatum, or if you are using the "Create metadata automatically" technique explained above and marking this column as a Taxonomy metadatum.

You can also use the Vocabulary Importer and, in a second step, import the items. If you follow this path, the hierarchy will already be in place, and your items *.csv* will not need to represent it completely. Just enter the term of the last level. In this case, the example above would be only:

```
name, Category
Item name,Grandchild Category
```

#### Instructions for Metadata

After the metadata type, you can also give other instructions:

- `multiple` - Multiple: for metadata that allow multiple values;
- `required` - Required: for required metadata;
- `display_yes` - Display in list: show the metadatum in the view;
- `display_no` - Do not display in list: hide the metadatum in the view;
- `display_never` - Never display the metadatum in the view;
- `status_public` - Public status: metadatum visible to everyone;
- `status_private` - Private status: metadatum visible only to editors;
- `collection_key_yes` - Set the values of this metadatum as unique: the values of this metadatum are not repeated in items of this collection.

**Example of several instructions combined**:

```
Name,Subject|taxonomy|multiple|required,Registration Number|numeric|required|collection_key_yes|status_private
```

### Import CSV to Tainacan

1. Go to the _WordPress_ dashboard;

   ![WordPress dashboard with the left sidebar highlighted](/_assets/images/Painel_Adm_WordPress-en.png)

2. In the left sidebar, click Tainacan;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/Painel_Acesso_Tainacan-en.png)

3. Go to the "Importers" section;

   ![Tainacan home screen with “Importers” highlighted in the side menu](/_assets/images/Acesso_Importadores-en.png)

4. In the "Available Importers" section, select "CSV";

   ![Available importers, with the CSV importer highlighted](/_assets/images/Acesso_Importador_CSV-en.png)

5. Upload the *.csv* file in the "Source file" field;

   ![CSV importer with the “Source file” field highlighted](/_assets/images/Importador_Seleção_Arquivo_CSV-en.png)

6. Select or create a "Target Collection" to indicate where the items will be created;

    \*.If you choose to create a new blank collection, when you finish the collection you will be taken back to the importer.

   ![CSV importer with an arrow pointing to the “Target Collection” field](/_assets/images/Importador_Seleção_Colecao-en.png)

7. Set the following fields according to the settings of your *.csv* file:

   a. **"CSV Delimiter"**: the character that separates values;

   b. **"Multivalued metadata delimiter"**: the character that separates values within the same cell;

   c. **"Enclosure"**: the character that encloses all values within the same cell;

   d. **"File Encoding"**: the encoding of the text values of the file (the default is "Automatic"; the file is usually in UTF-8, make sure the *.csv* file is encoded according to the options available in the importer);

   e. **"Empty value"**: the expression used in the *.csv* file to mark metadata that will be cleared when items that already exist in a collection are updated. The default expression is [empty value].

   ![CSV importer with the import parameters highlighted](/_assets/images/Importador_Parametros_Importacao-en.png)

8. Set these fields according to your import preferences:

   a. **"Repeated Item"**: sets what Tainacan does when it finds identical items in the import process. Select "Update" so that the item receives the values of the *.csv* file, or select "Ignore" so that the item already in the collection is not changed;

   b. **"Server path"**: the importer lets many items be added to a collection directly from a *.csv* file. See [Import files and attachments](#import-files-and-attachments) to learn how to set up your *.csv* file correctly.

   I. As the documentation explains, enter the URL in the server path field.

   ![CSV importer with the import parameters highlighted](/_assets/images/Importador_Parametros_Importacao-en.png)

9. Click "Next";

   > Note: Since version 1.4, the uploaded *.csv* file is deleted from the server automatically when the import process ends or fails.

   ![Filled CSV importer, with the “Next” button highlighted](/_assets/images/Importador_CSV_Proximo-en.png)

10. On the "Metadata Mapping" screen you can match the metadata set up in the *.csv* with the collection metadata;

    ![CSV Metadata Mapping, with the file columns and the metadata selectors highlighted](/_assets/images/Importador_CSV_Tela_Mapeamento-en.png)

11. Select the metadata found in the *.csv* (on the left) and their match in the target collection (on the right) in Tainacan;

    <iframe
        width="560"
        height="513" 
        src="https://www.youtube.com/embed/201a_2snaVQ" title="YouTube video player"
        frameborder="0"
        allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen>
    </iframe>

    ● If a metadatum does not exist yet in the collection, select "Create metadatum", or "Create repository metadata" so that it applies to every collection.

     ○ Or, if you want to create all of them at once, click "Set every metadata to be created".

    ![CSV Metadata Mapping with “Set every metadata to be created” highlighted](/_assets/images/Marcar_todos_os_metadados_para_serem_criados-en.png)

12. To create new metadata in the collection, select "Add more metadata". See [Metadata](/metadata.md) to learn more about creating metadata and the existing metadata types;

    !>**Attention**: In this process, metadata of the *.csv* file will not be created if they are not matched to a metadatum in the target collection.

    !>**Attention**: The information of each metadatum in each item depends on the creation of the matching metadatum in this process.

    !>**Attention**: Once created, the metadata type cannot be changed. For example, you cannot change a "Text" metadatum to "Long Text", or "Numeric" to "Date".

    § See [General characteristics of metadata](/metadata.md) to learn more.

13. When you are done, click "Run" to start the import process;

    ![Filled CSV Metadata Mapping, with the “Run” button highlighted](/_assets/images/Importador_CSV_Mapeamento_Executar_Importacao-en.png)

14. You will be taken to the "Processes" screen, where you can follow the progress of the import process. This screen shows all the import processes already run in this installation, from the most recent to the oldest. When the process is complete, open the process row with the arrow to see the log file and, in case of errors, the error log file;

    ![Processes screen with the completed CSV Importer process highlighted](/_assets/images/Importador_CSV_Atividades_Processos-en.png)

15. Once the import process has finished successfully, go to the target collection and check whether the metadata, items and values are as expected.

## CSV Vocabulary Importer (Taxonomies)

This importer lets users add terms to a taxonomy. It is useful for importing controlled vocabularies into a Tainacan installation.

---

### How to set up the CSV

The file format for vocabulary import is *.csv* - comma separated values.

For each term you can enter the term name and its definition, for example:

```
Term 1,Definition of term 1
Term 2,Definition of term 2
Term 3,Definition of term 3
```

You can also enter the hierarchy. To do this, leave the cells on the left empty to show the hierarchy level of these terms.

The spreadsheet should look like this example:

|        |                      |                         |                                         |
| ------ | -------------------- | ----------------------- | --------------------------------------- |
| Term 1 | Definition of Term 1 |                         |                                         |
| Term 2 | Definition of Term 2 |                         |                                         |
|        | 1st Child of Term 2  | Definition of this term |                                         |
|        | 2nd Child of Term 2  | Definition of this term |                                         |
|        |                      | 1st Grandchild of Child 2 | Definition of the 1st Grandchild of Child 2 |
| Term 3 | Definition of Term 3 |                         |                                         |
| Term 4 | Definition of Term 4 |                         |                                         |

This same spreadsheet, saved in *.csv* format, should look like this example:

```
Term 1,Definition of Term 1,,
Term 2,Definition of Term 2,,
,1st Child of Term 2,Definition of this term,
,2nd Child of Term 2,Definition of this term,
,,1st Grandchild of Child 2,Definition of the 1st Grandchild of Child 2
Term 3,Definition of Term 3,,
Term 4,Definition of Term 4,,
```

> [!WARNING] Do not leave blank lines in the file. An empty line is read as a formatting error ("incorrect formatted csv") and stops the import.

### Upload the CSV to Tainacan

Once you have finished your *.csv* file with the terms you want, follow these steps:

1. Go to the _WordPress_ dashboard;

   ![WordPress dashboard with the left sidebar highlighted](/_assets/images/Painel_Adm_WordPress-en.png)

2. In the left sidebar, click Tainacan;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/Painel_Acesso_Tainacan-en.png)

3. Go to the "Importers" section;

   ![Tainacan home screen with “Importers” highlighted in the side menu](/_assets/images/Acesso_Importadores-en.png)

4. In the "Available Importers" section, select "Vocabulary CSV";

   ![Available importers, with the Vocabulary CSV importer highlighted](/_assets/images/Acesso_Importador_Vocabulario_CSV-en.png)

5. Set the "CSV Delimiter" field according to the delimiter character of your *.csv* file;

   ![Vocabulary CSV importer with an arrow pointing to the “CSV Delimiter” field](/_assets/images/Importador_Vocabulario_CSV_parametros-en.png)

6. Select the *.csv* file to upload;

   ![Vocabulary CSV importer with an arrow pointing to the uploaded file](/_assets/images/Importador_Vocabulario_CSV_selecao_arquivo-en.png)

7. Create or choose the target taxonomy. See [Taxonomies](/taxonomies.md) to learn more;

   ![Vocabulary CSV importer with an arrow pointing to the “Target taxonomy” field](/_assets/images/Importador_Vocabulario_CSV_selecao_taxonomia_destino-en.png)

8. Click "Run";

   ![Filled Vocabulary CSV importer, with the “Run” button highlighted](/_assets/images/Importador_Vocabulario_CSV_Executar-en.png)

9. You will be taken to the "Processes" screen, where you can follow the progress of the import process. This screen shows all the import processes already run in this installation, from the most recent to the oldest. When the process is complete, open the process row with the arrow to see the log file and, in case of errors, the error log file;

10. Once the vocabulary import process has finished successfully, go to the "Taxonomies" section and check whether the taxonomy and its terms were imported as expected.

## OAI-PMH Importer

Since version 1.5.2, the **OAI-PMH** importer is no longer experimental. It brings into a Tainacan collection the records of another repository that offers the [OAI-PMH](/oai-pmh.md) protocol, such as DSpace, Omeka or another Tainacan installation. Each record becomes an item of the chosen collection.

1. In Repository → Importers, choose **OAI-PMH** ("Import items from an OAI-PMH data source");
2. Choose the target collection, as in the CSV importer, and enter, in the "URL Source link" field, the base URL of the OAI-PMH data provider, starting with `http://` or `https://`;
3. In **"Records to import"**, choose:
   - **"One set"**: imports only one set. Fill in **"Set spec"** with the value of the `set` argument of a `ListRecords` address, or paste an address that contains `set=`;
   - **"The whole repository"**: imports all records. Each set becomes a term of an "OAI-PMH sets" taxonomy, stored in a multiple-value metadatum of the collection;
4. On the mapping screen, match the 15 Dublin Core elements and the "OAI-PMH identifier" to the collection metadata. The "Create metadatum" button creates a multiple-value text metadatum named after the Dublin Core element;
5. Start the import. Its progress appears in Processes.

> Note: Repeated values of a Dublin Core element are kept when the target metadatum accepts multiple values. In a single-value metadatum, the first value is kept and the others are recorded in the import log. Deleted records and records without Dublin Core are skipped.

> Note: Each item keeps its OAI identifier and the run that created it, so that pages read again do not create duplicates. The importer only accepts the `oai_dc` format, does not create one collection per set, does not update items on a second run and does not filter by date.

## Test Importer

The Test Importer is a useful tool for users who want to try Tainacan features, either to learn what it can do or to follow a pre-release test script. With it, we can quickly create collections with generic items, metadata and filters.

Unlike the CSV importers, we are not really importing data from an external source, but letting Tainacan create all of it. So the settings are quite simple:

1. Go to the _WordPress_ dashboard;

   ![WordPress dashboard with the left sidebar highlighted](/_assets/images/Painel_Adm_WordPress-en.png)

2. In the left sidebar, click Tainacan;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/Painel_Acesso_Tainacan-en.png)

3. Go to the "Importers" section;

   ![Tainacan home screen with “Importers” highlighted in the side menu](/_assets/images/Acesso_Importadores-en.png)

4. In the "Available Importers" section, select "Test";

   ![Available importers, with the Test importer highlighted](/_assets/images/Acesso_Importador_Teste-en.png)

5. Fill in the first fields as you like. If a second collection is created, relationship metadata can link their items;

   ![Test importer with the collection fields highlighted](/_assets/images/Importador_Teste_Parametros-en.png)

6. If you want to import images for your items, check "Add random images from flickr" (the images come from the LoremFlickr service). In this case, you can set specific dimensions ("height" x "width") or leave 0 so that they are random. You can also set a search term to filter the image content;

   a. Although varied, the images provided by LoremFlickr are quite small. This means that, even without parameters, they may come small and behave unexpectedly in some view modes, if these expect larger crops than the minimum created by the importer.

   ![Test importer with the Flickr image options highlighted](/_assets/images/Importador_Teste_Parametros_LoremFLickr-en.png)

7. Run the import by clicking "Run";

   ![Filled Test importer, with the “Run” button highlighted](/_assets/images/Importador_Teste_Executar_Importacao-en.png)

8. Once the import process has finished successfully, go to the created collections and check whether the metadata, items and values are as expected.

# Taxonomies

*Taxonomies* can be created and used to classify *items*. They work as *controlled vocabularies* that help both in data entry and in precise retrieval.

> In WordPress language, they are *custom taxonomies*. See the [WordPress documentation](https://wordpress.org/support/article/taxonomies/) to learn more.

Each *taxonomy* has a set of *terms*. For example, a *genre taxonomy* can have *terms* such as *drama* and *comedy*.

*Terms* can have a hierarchy, which means that when you search for *items* with terms that have *child terms* (for example, *Samba*), the results include *items* with any of the *child terms*. For example, *Samba de Gafieira* and *Samba Maxixe*.

*Terms* can have a *description*, an *icon* or an *image* that represents them, and can also be linked to an existing concept in an ontology. *Terms* have their own *URL* on the site, with a page listing all the *items* related to them, including from different *collections*, so they behave as if they were a *collection*.

> *Taxonomies* can be shared by several *collections* in the repository.

> *Taxonomies* must be set up in a *metadatum* to be used in *collections*. See [Create Metadata](/metadata#create-metadata) to learn how.

## Create Taxonomies

1. Go to the WordPress dashboard;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click Tainacan;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Click *"Taxonomies"*;

   ![Tainacan home screen with “Taxonomies” highlighted on the Repository card](/_assets/images/093-en.png)

4. Click *"New Taxonomy"*;

   ![Taxonomies list with the “New Taxonomy” button highlighted](/_assets/images/094-en.png)

5. Fill in the fields you want. The *terms* are on the same screen, in the *"Terms"* area:

   ![Taxonomy creation form, with name, description, slug, status and the Terms area](/_assets/images/095-en.png)

   a) **"Name"**: name of the *taxonomy*;

   b) **"Description"**: description of the *taxonomy*;

   c) **"Slug"**: the *slug* field lets you change the end of the *URL* of the *taxonomy*. By default, it is created from the *taxonomy* name, but it can be edited in this field;

   d) **"Allow new terms"**: lets new terms be added to the *taxonomy* when *items* are submitted;

   e) **"Status"**: *privacy setting of the taxonomy*, with the values:

   	i. **"Public"**: the *taxonomy* can be seen by visitors of the repository;

   	ii. **"Private"**: the *taxonomy* can be seen only by editors of the repository;

   	iii. **"Pending"**: the *taxonomy* awaits review before being published;

   f) **"Allow terms hierarchy"**: lets you organize the *terms* in levels, with a *parent term* and *child terms*;

   g) **"Enabled for post types"**: lets you enable this *Taxonomy* for other WordPress post types ("Posts", "Pages", "Patterns" and "Collections").

   > Note: a deleted *taxonomy* goes to the *"Trash"* tab of the list of taxonomies. There, it and its *terms* are no longer applied to *items* and can be permanently deleted.

6. Then, in the "Terms" area, click "New Term"

   ![Editing the Categorias taxonomy with the Terms area highlighted](/_assets/images/096-en.png)

### Create Terms

1. Click "New Term". To create several at once, use "Multiple terms";

![Editing the taxonomy with the “New Term” button highlighted](/_assets/images/097-en.png)

2. Fill in the following fields for each *term* to be created:

![“Create a new term” window, with name, image, description, parent term and cover page](/_assets/images/098-en.png)

a. **"Image"**: you can add an image that appears when the *term* of a *taxonomy* is viewed, depending on the settings and on the theme. The default Tainacan theme shows this image on the *taxonomy term* page;

b. **"Name"**: name of the *term* that will be part of the *taxonomy*;

c. **"Description"**: description of the *term* that will be part of the *taxonomy*;

d. **"Parent Term"**: sets the hierarchical level of the *term* in relation to the others of the same *taxonomy*.

3. Click "Save" to finish creating the *term*.

Repeat to *add new terms*, clicking "New Term" again. *Taxonomies* can also be created with the *vocabulary importer*. See [CSV Vocabulary Importer](/importers#csv-vocabulary-importer-taxonomies) to learn more.

## Terms on the item page

Since version 1.1, when the taxonomy is hierarchical, the terms of an item appear on the item page as a nested list, showing the hierarchy. For this, set the "HTML formatting" option to "List" in the taxonomy metadatum (see [Metadata](/metadata)).

## Term cover page

Since version 1.2, like collections, each term can have a **cover page**. When it is set, the term link opens a page built in the block editor, instead of the term items list.

## Taxonomies applied to collections (experimental)

Since version 1.0, you can use a taxonomy to classify the collections themselves, for example by institution or by theme:

1. In the list of taxonomies, create a taxonomy and, in the **"Enabled for post types"** field, check "Collections". Prefer taxonomies without hierarchy;
2. Add the terms;
3. In the settings of each collection, a new section appears with the terms of this taxonomy. Choose the terms of the collection and save;
4. In the collections list of the panel, a filter lets you show only the collections linked to a term.

!> **Attention**: This feature is still experimental.

## Edit taxonomies

1. Go to the WordPress dashboard;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Click "Taxonomies";

   ![Tainacan home screen with “Taxonomies” highlighted on the Repository card](/_assets/images/093-en.png)

4. Click the *taxonomy* you want in the *list of taxonomies*:

	a. Change the fields you want;

	b. In the "Terms" area, on the same screen, you can *add*, *edit* or *delete* terms of this *taxonomy*.

### Edit terms

1. Go to the WordPress dashboard;

![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Click "Taxonomies";

![Tainacan home screen with “Taxonomies” highlighted on the Repository card](/_assets/images/093-en.png)

4. Click the *taxonomy* you want in the *list of taxonomies*;

5. Find the *term* in the "Terms" area;

![Editing the Categorias taxonomy with the Terms area highlighted](/_assets/images/096-en.png)

6. In the *list of terms*, hover over the term you want and click the *pencil icon* on the right to open the edition fields of this *term*;

![Terms list with the pencil icon of a term highlighted](/_assets/images/099-en.png)

7. Change the fields you want;

![Terms list with the pencil icon of a term highlighted](/_assets/images/099-en.png)

8. Click:

	a. "Cancel", to cancel the edition of the *term*;

	b. "View Term", to see the *term* in the theme;

	c. "Save", to finish editing the term.

## Delete taxonomies

1. Go to the WordPress dashboard;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Click "Taxonomies";

   ![Tainacan home screen with “Taxonomies” highlighted on the Repository card](/_assets/images/093-en.png)

4. Click the *trash icon* on the right of the *taxonomy* you want to delete;

![Taxonomies list with the trash icon of a taxonomy highlighted](/_assets/images/102-en.png)

!> **Attention**: a warning is shown to confirm this action. *Deleting the taxonomy* also *deletes the information* in *metadata*, *items* and *collections* that use this *taxonomy*. Delete the *taxonomy* only if you are sure there will be no serious loss of information. See [Activities](/activities) to learn more.

### Delete terms

1. Go to the WordPress dashboard;

![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Click "Taxonomies";

![Tainacan home screen with “Taxonomies” highlighted on the Repository card](/_assets/images/093-en.png)

4. Click the *taxonomy* you want in the *list of taxonomies*;

5. In the "Terms" area, hover over the *term* you want to delete and click the *trash icon* on the right;

![Terms list with the trash icon of a term highlighted](/_assets/images/101-en.png)

!> **Attention**: a warning is shown to confirm this action. *Deleting the term* also *deletes this value* in *metadata*, *items* and *collections* that use this *taxonomy*.

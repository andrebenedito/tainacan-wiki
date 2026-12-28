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

   ![Access the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click Tainacan;

   ![Access the dashboard](/_assets/images/051-en.png)

3. Click *"Taxonomies"*;

4. Click *"New Taxonomy"*;

5. In the *"Taxonomy"* tab, fill in the fields you want:

   a) **"Name"**: name of the *taxonomy*;

   b) **"Description"**: description of the *taxonomy*;

   c) **"Slug"**: the *slug* field lets you change the end of the *URL* of the *taxonomy*. By default, it is created from the *taxonomy* name, but it can be edited in this field;

   d) **"Allow new terms"**: lets new terms be added to the *taxonomy* when *items* are submitted;

   e) **"Status"**: *privacy setting of the taxonomy*, with the values:

   	i. **"Public"**: the *taxonomy* can be seen by visitors of the repository;

   	ii. **"Private"**: the *taxonomy* can be seen only by editors of the repository;

   	iii. **"Draft"**: the *taxonomy* can be seen only by its author;

   	iv. **"Trash"**: the *taxonomy* and its *terms* will no longer be applied to your *items* and can be permanently deleted;

   	v. **"Enabled for post types"**: lets you enable this *Taxonomy* for other post types in WordPress.

6. Then click the "Terms" tab and click "Create New Term"

### Create Terms

1. Click "Create New Term";

2. Fill in the following fields for each *term* to be created:

a. **"Header Image"**: you can add an image that appears when the *term* of a *taxonomy* is viewed, depending on the settings and on the theme. The default Tainacan theme shows the header image on the *taxonomy term* page;

b. **"Name"**: name of the *term* that will be part of the *taxonomy*;

c. **"Description"**: description of the *term* that will be part of the *taxonomy*;

d. **"Parent Term"**: sets the hierarchical level of the *term* in relation to the others of the same *taxonomy*.

3. Click "Save" to finish creating the *term*.

Repeat to *add new terms*, clicking "Create New Term" again. *Taxonomies* can also be created with the *vocabulary importer*. See [CSV Vocabulary Importer](/importers#csv-vocabulary-importer-taxonomies) to learn more.

## Edit taxonomies

1. Go to the WordPress dashboard;

   ![Access the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![Access the dashboard](/_assets/images/051-en.png)

3. Click "Taxonomies";

4. Click the *taxonomy* you want in the *list of taxonomies*:

	a. Change the fields you want in the *Taxonomy tab*;

	b. In the *Terms tab* you can *add*, *edit* or *delete* terms of this *taxonomy*.

### Edit terms

1. Go to the WordPress dashboard;

![Access the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

![Access the dashboard](/_assets/images/051-en.png)

3. Click "Taxonomies";

4. Click the *taxonomy* you want in the *list of taxonomies*;

5. Click the "Terms" tab;

6. In the *list of terms*, select the one to edit and click the *pencil icon* on the right to open the edition fields of this *term*;

7. Change the fields you want;

8. Click:

	a. "Cancel", to cancel the edition of the *term*;

	b. "View Term", to see the *term* in the theme;

	c. "Save", to finish editing the term.

## Delete taxonomies

1. Go to the WordPress dashboard;

   ![Access the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

   ![Access the dashboard](/_assets/images/051-en.png)

3. Click "Taxonomies";

4. Click the *trash icon* on the right of the *taxonomy* you want to delete;

!> **Attention**: a warning is shown to confirm this action. *Deleting the taxonomy* also *deletes the information* in *metadata*, *items* and *collections* that use this *taxonomy*. Delete the *taxonomy* only if you are sure there will be no serious loss of information. See [Activities](/activities) to learn more.

### Delete terms

1. Go to the WordPress dashboard;

![Access the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Tainacan";

![Access the dashboard](/_assets/images/051-en.png)

3. Click "Taxonomies";

4. Click the *trash icon* on the right of the *term* you want to delete;

!> **Attention**: a warning is shown to confirm this action. *Deleting the term* also *deletes this value* in *metadata*, *items* and *collections* that use this *taxonomy*.

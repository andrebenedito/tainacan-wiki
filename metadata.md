# Metadata

In Tainacan, _“items”_ are organized through _“collections”_, and each _“collection”_ can have specific _“metadata”_ or share _“metadata”_ with others. _“Metadata”_ are used to describe _“items”_, so they can be found later.

> _“Metadata”_ define the characteristics, parameters and specifics of the information entered along with the digital document when _“items”_ are added to _“collections”_. They are similar, for example, to the settings of the fields of a _“form”_, or to the fields of a museum _“record card”_.

Each _“metadatum”_ has a set of possible settings: is it a _“required metadatum”_? Are its _“values”_ _unique_ for each _“item”_ (a registration number, for example)? Does it accept _“multiple values”_ (several authors, for example)?

In this article, we describe:

- The [general characteristics of metadata](#general-characteristics-of-metadata), shared by all types;
- How to create metadata, either at [repository level](#create-metadata) or at [collection level](#create-metadata-at-collection-level);
- The [metadata types](#metadata-types) and their particularities;
- How to [edit existing metadata](#edit-metadata);
- How to [delete metadata](#delete-metadata);

In other articles, you can also find relevant information such as:

- How to organize long lists of metadata with [Metadata Sections](/metadata-sections);
- How to edit several metadata at once with [Bulk Actions](/bulk-actions);
- It is also possible to import and export _“predefined metadata”_. [See Importers](/importers);

---

## General characteristics of metadata

- By default, all _“collections”_ have the _“Title”_ and _“Description”_ _“metadata”_, which cannot be deleted but can be _“edited”_ or _“disabled”_. These _“metadata”_ are used in some lists inside Tainacan to represent the _“item”_;
- _“Inherited metadata”_ can be _“enabled”_ or _“disabled”_. This decides whether they are available to be filled in when a new _“item”_ is added and whether they (and their data) are shown when _“collections”_ and _“items”_ are viewed;
- **_“Repository level metadata”_ are inherited by all _“collections”_** in the repository, and are marked with “_inherited_” next to their name;
- It is not possible to change the _“Metadata Type”_ after creation. For example, changing a _“metadatum”_ of type _“Text”_ to _“Textarea”_, or _“Numeric”_ to _“Date”_;
- _“Metadata”_ that were not inherited from the repository can be deleted, and show a _“trash icon”_ next to them. See [Delete metadata](#delete-metadata) to learn more.

Tainacan does not have a _“default metadata model”_, but different _“metadata types”_ that can be chosen to meet the user's needs while building their digital collection. Choosing the right _“metadata type”_ helps when filling in the information and, consequently, in retrieving _“items”_ more precisely.

_“Metadata”_ can be created automatically during bulk data import, or manually when the _“collection”_ is created in the _“admin panel”_.

## Create Metadata

_“Metadata”_ can be created manually at _“repository”_ or _“collection”_ level. _“Metadata”_ created at _“repository”_ level are inherited by all _“collections”_.

_“Repository”_ level _“metadata”_ should be planned for global information, that is, information shared by at least a large part of the repository. For example: _“Registration Number”, “File type”, “Item registration date”, “Conservation State”_, etc.

New _“collections”_ can also be created with a _“predefined metadata”_ model, or imported from external sources. _“Collections”_ created with _“predefined metadata”_ come with a set of _“preset metadata”_ when they are created, and can be managed in the same way as other _“collections”_.

Since version 0.6 of the plugin, there is an option to create _“collections”_ with a set of _“metadata”_ based on the _“Dublin Core”_ model.

New sets of _“metadata”_ can be developed according to the individual needs of each installation, and/or added to Tainacan. See [Plugin Development](/dev/) to learn more about developing Tainacan.

1. Log in to WordPress with your _“username”_ and _“password”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the _“admin panel”_, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. On the _“Repository”_ card (or in the _“Repository”_ side menu), click _“Metadata”_;

   ![Tainacan home screen with “Metadata” highlighted on the Repository card](/_assets/images/070-en.png)

4. To _“create a new metadatum”_, just click the _“metadata type”_ and it will appear last in the list on the left. You can also drag and drop, which lets you set the _“metadatum order”_ while creating it.

## Create Metadata at collection level

- _“Metadata”_ at _“collection”_ level apply only to the _“items”_ created in this _“collection”_. The metadata also apply to “child” collections of this collection;
- Create or choose the _“collection”_ where you want to _“create new metadata”_. See [Collections](/collections) to learn more;

1. Log in to WordPress with your _“username”_ and _“password”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the _“admin panel”_, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. Create a _“collection”_ as shown in [Collections](/collections);

4. Open the _“collection”_ you created and click _“Metadata”_ in the _“collection”_ side menu;

   ![Collection items list with an arrow pointing to “Metadata” in the side menu](/_assets/images/064-en.png)

5. To _“create a new metadatum”_, just click the _“metadata type”_ and it will appear last in the list on the left. You can also drag and drop, which lets you set the _“metadatum order”_ while creating it. See [Metadata types](#metadata-types) to find the most suitable _“metadatum”_ for each kind of information;

6. Each _“metadatum”_ has its own set of settings and functions. The settings open in a window. Below, we describe the general functions that can be set in almost every _“metadatum”_. See [Metadata types](#metadata-types) to learn about the settings specific to each type;

   ![Settings window of the Câmera metadata, with the main fields highlighted](/_assets/images/071-en.png)

   **“Name”**: name of the _“Metadatum”_. For example: _“Item material”_, _“Conservation state”_, etc.;

   **“Description”**: a short description, useful to describe or explain how the _“metadatum”_ should be filled in. The description can be seen by hovering over the question mark next to the _“metadatum”_ while filling it in. With the **“Description below name”** option checked, it appears right below the _“metadatum”_ name;

   ![Help tooltip with the description of the “Número de registro” metadata](/_assets/images/descricao_metadado-en.png)

   **“Placeholder”**: used by _metadata_ with a text field to give a short filling instruction. For example: _"Type the full name here..."_.

   **“Status”**: sets the privacy level of the _“metadatum”_, for sensitive information that should not be available to visitors or should be available only to a specific role. See [User Roles](/users-roles) for more details;

   ​ ■ “Public” (visible to everyone): shown along with the “item”, depending on the privacy level of this “item” and of the “collection” it belongs to;

   ​ ■ “Private” (only you and those with permission can see it): shown only to administrators, editors and moderators of the _“collection”_. See [User Roles](/users-roles) for more details.

   **“Display on listing”**: sets whether the _“metadatum”_ is shown by default in the items view:

   ​ ■ “By default”: the “metadatum” is shown by default on the “collection” view page (depending on the view mode) and in the “item” preview;

   ​ ■ “Optional” (the choice already selected on a new _“metadatum”_): the “metadatum” is not shown by default in the “collection” view, but can be selected by the user for display (depending on the view mode), and is shown in the “item” preview;

   ​ ■ “Never”: the “metadatum” is not shown in the “collection” view and does not appear as an option to select on the “collection” view page. The _“metadatum”_ is still visible on the _“item”_ page; change the _“metadatum status”_ to change its privacy level.

   **“Insertion options”**:

   ​ ■ “Required”: sets whether filling in the “metadatum” is required. The “item” cannot be submitted if the field of this “metadatum” is empty;

   ​ ■ “Allow multiple values”: sets whether the “metadatum” accepts a single value or multiple values, for example “metadata” about “Color”, “Material”, etc.;

   ​ ■ “Unique value across items”: sets that the value entered in the “metadatum” cannot be repeated in other “items” of the repository (for “metadata” created at repository level) or of the same “collection” (for “metadata” created at “collection” level).

   **“Semantic Uri”** (under “Advanced metadata options”): URL of the semantic description of the _“metadatum”_. Optional setting;

   **“HTML formatting”**: for _“metadata”_ that accept multiple values, the “List” option shows the values as a list, one below the other, instead of separated by “|” on the same line. When there is only one value, it is not shown as a list. In multivalued _“compound metadata”_, the list is the default. Available since version 1.1;

   **“Offer on advanced search”**: sets how the _“metadatum”_ appears in the advanced search. “By default” already shows it as a criterion when the advanced search is opened; “Optional” keeps it available only in the list of metadata to choose from; “Never” removes it from the advanced search. The three options exist since version 1.3;

   Depending on the _“metadata type”_, there are also specific options to set. See [Metadata types](#metadata-types) for more details.

7. After filling in and setting up the _“metadatum”_, click _“Save”_, or click _“Cancel”_ to give up. Once saved, the new _“metadatum”_ will appear as a field to fill in when adding and editing _“items”_.

## Metadata Types

Below, we describe each of the available _“metadata types”_ and their settings.

### Text

For short, free text _“metadata”_. Does not allow paragraphs;

![Field of a Text metadata in the item form](/_assets/images/066-en.png)

### Textarea

For longer, free text _“metadata”_. Allows paragraphs;

> Note: Since version 1.5, formatted text (bold, italic, lists and links) can be used. To do this, turn on “Allow formatted text in text inputs” in the Tainacan Settings (“Input fields” section) and check “Use formatted text editor” in the _“metadatum”_ itself. The same applies to the main description of the _“item”_. In the public form of the Item Submission block, the field still has no formatting.

![Field of a Textarea metadata in the item form](/_assets/images/067-en.png)

### Date

For _“metadata”_ with full dates. If you do not have the full date, we suggest choosing other types for dates, such as _“Numeric”_ or _“Text”_. This _“metadatum”_ allows retrieving _“items”_ by time ranges with two types of filters. See [Filters](/filters) to learn more;

![Field of a Date metadata, in the dd/mm/yyyy format](/_assets/images/076-en.png)

### Numeric

For _“metadata”_ that contain only numbers. This type of _“metadatum”_ allows retrieving _“items”_ by ranges. See [Filters](/filters) to learn more;

​■ **Additional settings**

​Step: you can set the amount added or subtracted when clicking the control buttons while filling in the _“metadatum”_. For example: when using a _“numeric metadatum”_ as _"Decade"_, you can set the step to 10. When filling it in, clicking the arrows will change the value 10 at a time.

<iframe    width="560"    height="513"     src="https://www.youtube.com/embed/_hRrB6wVY7k" title="YouTube video player"    frameborder="0"    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"    allowfullscreen></iframe>

### Selection

For _“metadata”_ with a small set of controlled terms. Unlike a _“taxonomy”_, the terms do not become links on the _“item”_ page and do not have a page of their own. Up to version 1.2, this type was called “Select Box”;

​■ **Additional settings**:

​The terms are added in the _“Options”_ field. To add more values, just type the term and press _“Enter”_;

​“Input type” (since version 1.3): sets how the options appear when filling in. “Select Box” (a dropdown list, the default); “Radio”, which shows radio buttons when the _“metadatum”_ accepts one value, or checkboxes when it accepts several; or “Selection buttons”, with the options shown as buttons;

<iframe    width="560"    height="513"     src="https://www.youtube.com/embed/-UoNKi7KfBw" title="YouTube video player"    frameborder="0"    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"    allowfullscreen></iframe>

!> **Attention**: To create new terms in the selection list, the user needs permission to edit the “metadatum” in question. The selection “metadatum” does not allow new terms to be created while filling it in; these terms must be set up beforehand.

### Taxonomy

_“Taxonomy metadata”_ use a previously created _“taxonomy”_. This type of _“metadatum”_ is especially useful for information structured with a _“controlled vocabulary”_, and also allows terms in a hierarchy. Below are the steps to set up a _“Taxonomy”_ metadatum.

​■ **Additional settings:**

​As said above, you first need to create a _“Taxonomy”_. It will be used when creating a _“Taxonomy Metadatum”_:

1. Create a _“taxonomy”_. See [Taxonomies](/taxonomies) to learn more;

2. Create a _“metadatum”_ of type _“Taxonomy”_. See [Create Metadata](#create-metadata) to learn more;

3. In the _“metadatum edition”_ area, select the _“taxonomy”_ that will provide the values of the _“metadatum”_;

<iframe    width="560"    height="513"     src="https://www.youtube.com/embed/bDy0FQFolAs" title="YouTube video player"    frameborder="0"    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"    allowfullscreen></iframe>

4. Choose the input type used when filling in the values of the _“metadatum”_;

![Taxonomy metadata options with the “Input type” field highlighted](/_assets/images/077-en.png)

​■ **“Tag Input” input type**:

In this input type, the user is offered only a search box. Terms can be explored by typing and searching;

<iframe    width="560"    height="513"     src="https://www.youtube.com/embed/RUaAFqM_XmE" title="YouTube video player"    frameborder="0"    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"    allowfullscreen></iframe>

■ **“Checkbox” input type:**

This input type helps the user know which terms are available to choose in a given _“Taxonomy”_. Terms can be explored in alphabetical order or by typing and searching;

<iframe    width="560"    height="513"     src="https://www.youtube.com/embed/6-3nRtvMvXQ" title="YouTube video player"    frameborder="0"    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"    allowfullscreen></iframe>

5. Check the _“Always visible options list”_ option if you are showing a checkbox or radio list and want the options list to be always visible while filling in. This option is only available for the _“Checkbox”_ input type;

![Taxonomy metadata shown as a checkbox list with the terms](/_assets/images/080-en.png)

6. If needed, turn on _“Allow new terms”_ to let new _“Taxonomy”_ terms be created when _“items”_ are added.

![Taxonomy metadata options with “Allow new terms” highlighted](/_assets/images/081-en.png)

■ **“Link filtered by current collection”** and **“Link filtered by collections”**

_“Taxonomy”_ terms become links on the _“Item”_ page. This lets the user visit a facet or a slice of the collection. For example: on the record of a gold coin, clicking the link of the term _"gold"_ takes the visitor to all _“items”_ classified with the same material. Since a _“Taxonomy”_ can be shared by different _“collections”_ in Tainacan, you can set whether the link gives access to items of other collections or only of the collection the item belongs to: _“Link filtered by current collection”_ limits the link to the collection of the _“item”_, and _“Link filtered by collections”_ lets you choose one or more collections.

![“Link filtered by collections” option with the Minhas Fotos collection chosen](/_assets/images/082-en.png)

### Relationship

_“Relationship Metadata”_ connect items of the same collection or items of different collections, that is, they use an item of a collection as their value;

​■ **Additional settings**

1. Select the _“Related Collection”_ to set where the list of _“items”_ offered when filling in the _“metadatum”_ comes from;

2. When a _“collection”_ is selected, the _“Metadata for search”_ section lets you choose the metadata of this _“collection”_ that will help find _“items”_ while filling in this _“metadatum”_;

3. Turn on the option to allow repeated items so that the same _“item”_ of the _“related collection”_ can be used as the value of the _“metadatum”_ in different _“items”_.

4. In _“Displayed related item metadata”_, choose the metadata of the _“related item”_ that should appear. This way, on the _“item”_ page, the value appears as a small record of the _“related item”_ instead of just its title. Available since version 1.1.

<iframe
      width="560"
      height="513" 
      src="https://www.youtube.com/embed/z1lc9X9GMTE" title="YouTube video player"
      frameborder="0"
      allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
</iframe>

### Compound

_“Compound Metadata”_ are those whose value cannot be represented by a single field on its own. For example, a home address can be made of _“text”_ and _“number”_ fields and even _“selection lists”_. These fields, or _“metadata”_ inside the compound, are called _“Child Metadata”_.

It is important to tell this concept apart from a [_“Metadata Section”_](/metadata-sections), whose purpose is only to organize _“grouped”_ data. **Do not use it just for visual separation**. With a _“compound metadatum”_, you can have compound multiple values, that is, a list of values made of different related sub-values.

Note that, when using them:

● A “Taxonomy” cannot be a “Child metadatum”;

● A “compound metadatum” cannot be marked as “Required” or “Unique value”. This attribute is set on the children. If the “compound metadatum”, however, is marked to accept multiple values, its children cannot be marked as “Required”;

● “Child metadata” cannot be marked as multivalued, and have no display options (“Display on listing”); these settings belong to the parent;

● “Compound metadata” are not available as an option for “Advanced Search” or “Bulk Edition”, only their children.

​■ **Additional settings:**

1. As soon as a _“compound metadatum”_ is created, an area to create its children appears below its form. Drag the desired _“metadata”_ types into this area to create children;

2. Note that ordering works among the children but, once created, the _“metadata”_ cannot be promoted to _“non-children”_.

<iframe
      width="560"
      height="513" 
      src="https://www.youtube.com/embed/x-iUm3pbOmQ" title="YouTube video player"
      frameborder="0"
      allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
</iframe>

### User

_“User”_ _“metadata”_ use a WordPress user as their value. With it you can link users to _“items”_ and give a meaning to that link, usually for management purposes.

§ If you want the field to be filled in at first with the current “Item author” (the user who created it), check the option “Set the item author as default value”.

> **Note:** Checking the option above does not fill in automatically the values of this _“metadatum”_ for _“existing”_ items. To do that, you can use the _“Copy value from”_ method of the bulk edition, copying into the _“user metadatum”_ the data of the _“Created by”_ attribute, which is the _“item author”_.

### GeoCoordinate (Geolocation)

Available since version 0.20, the _“GeoCoordinate”_ _“metadatum”_ stores geographic coordinates (latitude and longitude) and shows them on a map. It is what makes the _“Map”_ view mode available in the _“collection”_.

​■ **Additional settings:**

● **Map Tiles provider**: address of the service that provides the map. It comes filled in with OpenStreetMap, which is the recommended one;

● **Attribution**: credit shown over the map. It comes filled in with the OpenStreetMap credit;

● **Initial zoom** and **Maximum zoom** of the map, from 0 to 21.

​■ **Filling in:**

In the _“item”_ form, each _“GeoCoordinate”_ _“metadatum”_ shows a map. To mark a point, click the map or place the blue cursor and click the add button in the upper right corner. A marker can be dragged to move it or removed with the button in its corner. The _“metadatum”_ can accept multiple values (several points), except when it is a child of a _“compound metadatum”_, in which case it is the parent that can be multivalued.

​■ **Display:**

On the public _“item”_ page, the values appear on a map with markers. In the lists of the admin panel, only the coordinates appear. To use the _“Map”_ view mode, the _“metadatum”_ must be enabled and, preferably, set to “By default” in “Display on listing”.

In version 1.5, Tainacan offers eleven _“metadata”_ types: Text, Textarea, Date, Numeric, Selection, Relationship, Taxonomy, Compound, User, GeoCoordinate and URL. New types [can be developed](/dev/creating-metadata-type) according to the individual needs of each installation and/or added to the Tainacan core. See the article about [Plugin Development](/dev/) to learn more.

## Edit Metadata

As explained in the section about creating metadata, _“metadata”_ can be created both at _“repository level”_ (inherited by all collections) and at the level of a given _“collection”_. So _“metadata”_ can be edited at these two levels.

### Edit at repository level

1. Open the WordPress _“dashboard”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. On the _“Repository”_ card (or in the _“Repository”_ side menu), click _“Metadata”_ (metadata inherited by all collections);

   ![Tainacan home screen with “Metadata” highlighted on the Repository card](/_assets/images/085-en.png)

   !> **Attention**: Changes to the settings of _“repository level metadata”_ can affect data already filled in and information in items that will be or have been created in the whole repository.

4. Click the _“pencil icon”_ to the right of the _“metadatum”_ you want to edit;

   ![Repository metadata with an arrow pointing to the pencil icon of a metadata](/_assets/images/086-en.png)

5. When you finish the changes, click _“Save”_, or click _“Cancel”_ to give up;

   !> **Attention**: It is not possible to change the _“Metadata Type”_. For example, changing a _“metadatum”_ of type _“Text”_ to _“Textarea”_, or _“Numeric”_ to _“Date”_.

### Edit at collection level

1. Open the WordPress _“dashboard”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. On the card of the _“collection”_ you want to edit, click _“Items list”_;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/087-en.png)

4. Click _“Metadata”_ in the _“collection”_ side menu;

   ![Collection items list with “Metadata” highlighted in the side menu](/_assets/images/088-en.png)

5. Click the _“pencil icon”_ to edit the _“metadatum”_;

   ![Collection metadata with the pencil icon of the Câmera metadata highlighted](/_assets/images/089-en.png)

!> **Attention**: It is not possible to change the _“Metadata Type”_. For example, changing a _“metadatum”_ of type _“Text”_ to _“Textarea”_, or _“Numeric”_ to _“Date”_.

## Delete Metadata

Delete _“Repository level Metadata”_:

1. Open the WordPress _“dashboard”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. On the _“Repository”_ card (or in the _“Repository”_ side menu), click _“Metadata”_ (metadata inherited by all collections);

   ![Tainacan home screen with “Metadata” highlighted on the Repository card](/_assets/images/085-en.png)

4. Click the _“trash icon”_ to the right of the _“metadatum”_ you want to delete;

   ![Repository metadata with an arrow pointing to the trash icon of a metadata](/_assets/images/090-en.png)

!> **Attention**: When you click the _“trash icon”_, Tainacan asks whether you want to permanently delete the metadatum. Once you confirm, it leaves the list, and the interface offers no way to undo the deletion. Deleting _“repository level metadata”_ affects **all** data already filled in and information in _“items”_ already created in the whole repository. Before deleting the _“metadatum”_, it is recommended to only disable it (until you are sure the deletion will not lose information). Delete the _“metadatum”_ only if you are sure there will be no serious loss of information. See [Activities](/activities) to learn more.

### Delete _“Collection”_ level Metadata

1. Open the WordPress _“dashboard”_;

   ![WordPress login screen, with the username and password fields](/_assets/images/050-en.png)

2. In the left sidebar, click _“Tainacan”_;

   ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/051-en.png)

3. On the card of the _“collection”_ you want to edit, click _“Items list”_;

   ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/087-en.png)

4. Click _“Metadata”_ in the _“collection”_ side menu;

   ![Collection items list with “Metadata” highlighted in the side menu](/_assets/images/088-en.png)

5. Click the _“trash icon”_ to delete the _“metadatum”_;

   ![Collection metadata with the trash icon of the Câmera metadata highlighted](/_assets/images/091-en.png)

!> **Attention:** Deleting _“Collection level Metadata”_ affects the information of all _“items”_ created in this _“collection”_. On the _“Metadata”_ edition screen (at repository or collection level), you can see the _“metadata already created”_ (or inherited) in the left column. Deleting the _“metadatum”_ also deletes its values in all the _“items”_ it applies to. Before deleting the _“metadatum”_, it is recommended to only disable it (until you are sure the deletion will not lose information). To _“disable a metadatum”_, just click the switch next to the _“edit pencil”_.

![Collection metadata with the enable and disable switch of the Câmera metadata highlighted](/_assets/images/092-en.png)

# Filters

For each *collection* you can choose which of its *metadata* will be used as *filter* options for results in a faceted search when viewing the *collection*. So, the prerequisites for using *filters* in the repository are:

* Create [*Metadata*](/metadata) at *repository* or *collection* level;
* Fill in the metadata fields of [*Items*](/items);
* Then [set up Filters](#set-up-filters) at *repository* or *collection* level.

*Filters* let the user change the view of the *items* of a *collection* based on the data of the *metadatum* set up as a *filter*.

-----

## General characteristics of Filters

* All *metadata* created or inherited by the *collection* are available to create a *filter*;
* *Repository level metadata* are shown with the *Repository icon*;
* *Collection level metadata* (or metadata inherited from a collection) are shown with the *Collection icon*;

- By default, Tainacan has two independent *filters*, which can be enabled in the *filters section*. They are:
  - **"Document type"**: filters which *items* have a main document linked;
  - **"Has thumbnail"**: filters the *items* that have or do not have a thumbnail.

* The values filled in the *metadatum* of each *item* appear as options to select in each *filter*, according to the settings of its *metadata type*;
* In version 1.5, Tainacan has **eleven metadata types** by default, but new sets can be developed according to the individual needs of each installation and/or added to the Tainacan core. See the article about [Plugin Development](/dev/) to learn more.

## Filter Types

Each *metadata type* offers different *filter types*. See the options below:

### Filters available for each Metadata Type

The names below are the ones shown in the "Available Filter Types" window (version 1.5).

#### "Text", "Textarea", "Selection" and "URL":

● Select Box;

● Autocomplete;

● Tag Input;

● Checkbox List.

#### "Numeric":

● Numeric;

● Numeric Interval;

● Numeric Interval List;

● Numerics Intersection.

#### "Date":

● Date;

● Date Interval;

● Dates Intersection.

#### "Taxonomy":

● Select Box;

● Taxonomy Tag Input;

● Taxonomy Checkbox List.

#### "Relationship":

● Autocomplete;

● Tag Input;

● Checkbox List.

#### "User":

● Tag Input.

#### Control metadata ("Document type", "Has thumbnail" and others):

● Autocomplete;

● Tag Input;

● Checkbox List.

> Note: When you select a *filter type* to create, a sample screen is shown to illustrate the characteristics of each type of value input of the *filter*.
>
> Note: *GeoCoordinate* and *Compound* *metadata* do not have a filter of their own. In a *compound metadatum*, only the *child metadata* can have filters. In the *filters section*, in the list of available metadata, they are marked as children of a compound.

### Intersection Filter

Since version 0.21.7, the **Intersection** filter ("Dates Intersection" or "Numerics Intersection") uses two metadata at the same time, a start one and an end one, to find the items where a chosen value falls between the two. For example: with the "Opening date" and "Closing date" metadata of exhibitions, the visitor chooses a date and sees the exhibitions that were open on that day.

- When creating the filter, first choose the start metadatum and then, in the filter options, the end metadatum;
- Both metadata must be of the same type (two dates or two numbers, for example);
- The comparison operators are also set in the filter options.

## Set up Filters

1. Go to the *WordPress* dashboard;

      ![WordPress dashboard with the left sidebar highlighted](/_assets/images/Painel_Adm_WordPress-en.png)

2. In the left sidebar, click *"Tainacan"*:

      ![WordPress dashboard with the Tainacan item highlighted in the left sidebar](/_assets/images/Painel_Acesso_Tainacan-en.png)

  3. *Repository level filters*:

      ○ On the "Repository" card of the home screen (or in the "Repository" side menu), click "Filters" to set up "filters" inherited by all "collections". They should be planned to allow browsing by global information with objective vocabularies. For example: "File type", "Item registration date", "Conservation State", etc.

      ![Tainacan home screen with “Filters” highlighted on the Repository card](/_assets/images/Acessar_Filtros_Repositorio-en.png)

  4. Create Filters at **Collection** level.

      ○ "Collection level filters" apply only to the "items" created in this "collection". The view of the "collection filters" also inherits the "repository level filters";

      ○ Create or choose the "collection" where you want to create new filters. See [Collections](/collections) and [Metadata](/metadata) to learn more.

      ![Tainacan home screen with an arrow pointing to “Items list” on the collection card](/_assets/images/Selecao_Colecao-en.png)

      I. In the side menu of the selected "collection", click "Filters";

      ![Collection items list with “Filters” highlighted in the collection side menu](/_assets/images/Acessar_Filtros_Colecao-en.png)

      II. To create "collection level filters", "metadata" must first be created in that "collection" (see [Create Metadata](/metadata#create-metadata)); then these "metadata" are available to be set up as "filters".

5. On the *Filters edition* screen (at *repository level* or at *collection level*), you can see the *metadata* already created in the repository or collection, shown in the list on the right, in the *"Available Metadata"* section. In this list, you can see the *metadata types* already created and available to create a *Filter*.

## Create Filters

There is no difference in the process of creating *filters at repository level* or at *collection* level. However, remember to check at which level you want to create the *filter*. To reach the creation screen of *repository level filters* or the settings screen of *collection level filters*, see [Set up Filters](#set-up-filters).

1. Choose a *metadatum* in the *"Available Metadata"* list;

   ![Repository filters with the “Available Metadata” list highlighted](/_assets/images/Criar_FIltro_Repositorio_Metadados_Disponiveis-en.png)

  2. Click the *metadatum* or drag it to the left to create the *filter*. If the list is long, use the search at the top of *"Available Metadata"*:

     I. A screen is shown for you to choose the "filter type". The "filter types" vary according to the "metadata types". See [Filters available for each Metadata Type](#filters-available-for-each-metadata-type) to learn more;

     ![“Available Filter Types” window, with the list of types highlighted](/_assets/images/Criar_Filtro_Selecao_Tipo-en.png)

     II. You can preview how each "filter" will be shown on your "collection" page. For this, hover over each type available for the selected "metadatum", as seen in the previous image.

     ![“Available Filter Types” window with the preview of the Checkbox List type](/_assets/images/Criar_Filtro_Pre-visualizar_tipo-en.png)

  3. Select the *filter type* you want. A *filter* settings screen opens. Fill in the fields as you wish:

     - Name the *filter* (by default the *filter name* is the same as its *metadatum*);
     - Write a description for the *filter*;
     - Set the *filter status* to:
       - **"Public"**: the filter appears to everyone in the *collection* view;
       - **"Private"**: the filter appears only to *collection* editors, in the collection view from the *admin panel*.

     > **Note:** The settings available for each *filter* vary according to the *filter type* and the *metadata type*. If in doubt, click the *question mark icon* to learn more.

     ![New filter form, with the settings fields highlighted](/_assets/images/Criar_Filtro_Configuracoes-en.png)

  4. Click *"Save"*;

     ![New filter form with the “Save” button highlighted](/_assets/images/Criar_Filtro_Salvar-en.png)

5. Once saved, the new *filter* appears in the left sidebar in the *collection* view.

## Filter display options

Besides the name, the description and the status, each *filter* has options that change how it appears to the visitor:

- **Description** (since version 0.21.7): the description text is shown when hovering over a help button or, with the "Description below name" option checked, right below the *filter* name;
- **Placeholder** (since version 0.21.7): sample text for *filters* that have a typing field;
- **Display in repository level lists**: with this option checked, the *filter* also appears in repository level items lists, such as the list of all items and the items list of a term;
- **Initial display** (since version 1.3): "Default" shows the *filter* open; "Collapsed" shows the *filter* closed until the visitor opens it (it replaces the old option to start collapsed); "Hidden" removes the *filter* from the sidebar until the visitor adds it. When some *filter* is hidden, the **"Add filters"** button appears at the end of the list of filters;
- **Max options to show** (4, 8 or 12), in *filters* that list options, such as the "Checkbox List": how many options are loaded at first (the default is 4);
- **Max "View more" attempts** (since version 1.3), in the same *filters*: with `0`, only the "View all" button appears, which opens a window with all the options; with a number greater than zero, the "View more" button loads more options in the list itself up to this limit, and then "View all" appears.

> Note: In *filters* of control metadata (Collection, Document type, Has thumbnail, etc.), the search inside the *filter* looks for the labels shown, not for the internal values (since version 1.3).

### Horizontal filters and small screens

Since version 0.21.7, *filters* can also be shown **above the items list**, horizontally, instead of in the sidebar. The "Display filters horizontally" option is in the settings of the [Faceted Search](/blocks-items#faceted-search) block and, for theme lists, in the Customizer of the Tainacan Interface theme or of the Blocksy integration plugin. This layout works best with few *filters*, preferably of the autocomplete or selection types.

The same version brought two options that go well with horizontal *filters*:

- **Hide filter collapses button**: shows the *filters* without the collapse buttons;
- **Should not hide filters even on mobile**: by default, on small screens, the *filters* are hidden in a window. With this option, they appear directly on the page.

## Edit Filters

### Repository Level:

● On the "Repository" card of the Tainacan home screen (or in the "Repository" side menu), click "Filters":

■ Find the *filter* you want to change;

■ Click the *pencil icon* next to the *filter* title;

■ Change the fields you want;

> · **Note**:
>
> ○ In existing filters, you can change the "Name", the "Description", the "Status" and the options of the filter type, but not the type itself;
>
> ○ To change the type of a "filter", you must delete the existing filter and create a new one with the settings you want.

■ Click *"Save"*.

<iframe
    width="560"
    height="513" 
    src="https://www.youtube.com/embed/B1u8INbY4FU" title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
</iframe>

### Collection Level

> Note:
>
> *Inherited filters* (those created at repository level) can be disabled;
>
> *Disabled filters* are not shown in the collection view.

● In the side menu of the selected "collection", click "Filters":

■ Find the "filter" you want to change;

■ Click the "pencil icon" next to the "filter" title;

■ Change the fields you want.

> Note:
>
> Only the "Title", "Description" and "Status" of existing filters can be edited;
>
> To change the type of a "filter", you must delete the existing filter and create a new one with the settings you want.

■ Click "Save".

● To disable a "filter", click the "switch icon", next to the "pencil" and "trash" icons, near the "filter" title.

<iframe
    width="560"
    height="513" 
    src="https://www.youtube.com/embed/l7Wo48tL_8c" title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
</iframe>

## Delete Filters

!> **Attention:** When you click the *trash icon*, the *filter* is deleted immediately. If you just do not want to see an *active filter* for a while, consider only disabling it in the *collection level filters* section.

### Repository Level

1. On the *"Repository"* card of the Tainacan home screen (or in the *"Repository"* side menu), click *"Filters"*:
   1. Find the *filter* you want to delete;
   2. Click the *trash icon* next to the *filter* title.

<iframe
    width="560"
    height="513" 
    src="https://www.youtube.com/embed/VCtoRrnRxjo" title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
</iframe>

### Collection Level

1. In the side menu of the selected *collection*, click *"Filters"*:
   1. Find the *filter* you want to change;
   2. Click the *trash icon* next to the *filter* title

<iframe
    width="560"
    height="513" 
    src="https://www.youtube.com/embed/K65AhIu8zao" title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
</iframe>

> **Note:** *deleting the filter* only affects browsing in the *collection* view. This operation can only be undone by administrators. See [Activities](/activities) to learn more. The *filter* stops existing automatically if its *metadatum* is disabled or deleted.

- To *recover* a deleted *filter*, just create the *filter* again.

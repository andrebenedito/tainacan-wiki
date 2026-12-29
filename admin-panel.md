# Getting to Know the Admin Panel

Tainacan version 1.0 brought a new admin interface. This page presents the parts of the panel and how to navigate it. To customize what each user role sees, see [Admin Appearance](/admin-appearance).

To open the panel, go to the WordPress dashboard and click "Tainacan" in the left sidebar.

## Home

The Tainacan home screen (the "Home" link of the menu, also called the dashboard) is made of **cards**:

- A **Repository** card, with shortcuts to "Taxonomies", "Metadata", "Filters" and "Importers". The other areas of the repository, such as "Activities" and "Exporters", are in the side menu;
- A **Collections** card, with shortcuts to "Collections list", "Items list", "New collection" and "My Items list";
- A card for **each collection**, with shortcuts to its items list, metadata and settings, and a link to its public page;
- A card with **help content**, with links to this Wiki and to the community forum;
- A card with Tainacan **release news**.

![Tainacan home screen, with the Repository, Collections, Help content and tutorials and News and events cards, and the card of a collection](/_assets/images/painel-inicio-en.png)

The cards can be collapsed and reordered, and the arrangement is saved for each user. To hide a card, use "Screen Options", in the upper right corner, and uncheck the card. Developers can add their own cards.

![Screen Options open on the home screen, with the choice of cards and the integration with the WordPress dashboard](/_assets/images/painel-opcoes-de-tela-en.png)

## Side menu

All of Tainacan is reached through a single side menu, organized in sections:

- **Home**: the home screen, described above;
- **Repository**: "Metadata", "Filters", "Taxonomies", "Activities", **"[Processes](/activities#background-processes)"** (imports, exports and other background tasks), "Capabilities", "[Reports](/reports)", "Importers" and "Exporters";
- **Collections**: "Collections list", "All items" and **"My items"**. When a collection is opened, the menu shows the links of that collection (items, my items, settings, metadata, filters, activities, capabilities, exporters and reports);
- **Others**: "[Settings](/settings-page)", "User roles" (where the [Admin Appearance](/admin-appearance) of each role is also found), "System check" and "Management tools".

![Tainacan side menu, with the Repository section open](/_assets/images/painel-menu-lateral-en.png)

The "Processes" screen lists the imports, exports and other background tasks.

![Processes screen, with completed import and export processes](/_assets/images/painel-processos-en.png)

The menu can be collapsed; in that case, the submenus open as floating panels when clicked. In full screen mode, the menu also shows a link back to the WordPress dashboard and a link to the public site.

> Note: Each user can hide the WordPress navigation and keep only the Tainacan one. The option is in "Screen Options", in the part about integration with the WordPress dashboard.

## My items

The **"My items"** link, at repository level and in each collection, shows only the items created by the current user, with the filters and status tabs available. User roles can be set up to hide the "All items" button; in that case, when they finish editing an item, the user goes back to "My items".

## Links to the public site

On several screens, in the upper right corner of the white area, there are **external access links**, which open the public version of the content being viewed (the collection, the item, the term, etc.).

## Lists, sorting and status

- Lists have a single **"Sorting"** button, which opens a window to choose the metadatum and the direction of the order;
- The item, collection and taxonomy forms have a **status** selector that briefly explains what each one means (see [Items](/items));
- Deletion confirmation windows say the name of what will be removed.

## Command palette

Since version 1.0.2, with WordPress 6.9 or later, you can navigate with the keyboard: on any screen of the WordPress dashboard, press `Ctrl` + `K` (or `Cmd` + `K` on a Mac), type the name of a Tainacan screen and press Enter to go to it.

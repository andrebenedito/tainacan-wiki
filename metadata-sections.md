# Metadata Sections

Since version 0.19, Tainacan has **Metadata Sections**. They are a way to organize long lists of metadata into visual and structural groups, which give more power to cataloguing an item's data. In the admin panel, metadata sections are shown as _collapsible_ panels, but on the public page of an item they can be displayed in different ways, depending on the theme settings. They can, for example, be shown as tabs, or give one section more visual prominence than another.

In this article we describe:

- The [general features](#metadata-sections-features) of a metadata section;
- How to [create and edit](#creating-and-editing-sections) a metadata section;
- How to [remove a section](#removing-sections);
- How to [view the metadata section](#viewing-sections-on-the-item-page) on the public item page;

We assume here that you are already familiar with the concept and the editing flow of metadata. If not, [see Metadata](/metadata.md).

## Metadata Sections features

- Every section has a **Name and Description**, which are shown on the item filling page, if set;
- Every collection already has a section as soon as it is created, the **_Default Section_**, whose initial name is "Metadata".
- The **_default section_ cannot be removed**, and its privacy is always tied to the privacy of the collection;
- Other **sections can be public or private**, and their privacy applies to the metadata in them;
- Sections can be disabled, which means their metadata will not be shown when items are displayed or filled, even though the data still exists;
- Sections can hold any number of metadata, and these can be moved from one section to another at any time;
- Sections **can only be removed when they have no metadata** in them;
- The order of the sections can also be changed;
- Sections can be **conditional**, appearing only when a metadatum from another section has a certain value (since version 0.20). See [Conditional sections](#conditional-sections);
- **There are no sections in the repository-level metadata settings**. When inherited by collections, repository metadata appear in the _default section_. From there they can be moved to other sections if needed.

## Creating and Editing Sections

As mentioned before, unlike metadata, sections only exist at the collection level. There is also the default section, which already exists in every collection. So, to create a new section:

1. Go to the metadata settings page of a collection;
2. Below the "Available Metadata Types" list there is the "Add new section" button. It can be clicked, or dragged and dropped between sections.

   ![Add new section button](/_assets/images/metadata-sections-1-en.png)

3. Clicking it opens the section editing form, where you need to fill at least the section name. The other fields are optional;

   ![Metadata section form](/_assets/images/metadata-sections-2-en.png)

4. Once the section is created, a new area that can receive metadata becomes available below its title. You can bring to this area both new metadata (by dragging metadata types to it) and existing metadata, from the default section or from other sections.

   ![New section with its metadata](/_assets/images/metadata-sections-3-en.png)

5. You can also change the order of the sections, by dragging and dropping them or using the arrows next to the drag icon.

   ![Section arrows and drag icon](/_assets/images/metadata-sections-4-en.png)


## Conditional sections

Since version 0.20, a section can be shown only when a metadatum from another section gets a certain value. For example: a "Restoration data" section that only appears when the "Was it restored?" metadatum is filled with "Yes".

1. In one section, create the metadatum that will be the condition, for example of the Selection type, with the options "Yes" and "No";
2. Edit the other section, the one that should appear under the condition, and set the "Conditional section rules": choose the metadatum that will be the condition and the value (or values) that make the section appear;

   ![Conditional section rules](/_assets/images/metadata-sections-5-en.png)

3. Remember that metadata inside a conditional section cannot be required;
4. Save the section.

In the item editing form, the conditional section stays disabled until the condition is met. On the public item page, it is not shown while the condition is not met.

![Conditional section disabled in the item form](/_assets/images/metadata-sections-6-en.png)


> Note: Since version 1.5, when the condition uses a metadatum of a hierarchical taxonomy, a child term also meets the condition of its parent term. For example, a section conditioned on the term "Mammals" now appears for an item classified as "Cats".

## Removing Sections

A section can only be removed if it is not the default section and has no metadata in it.

1. First, move or delete the metadata in the section;
2. Click the trash button in the right corner of the section;

   ![Section trash button](/_assets/images/metadata-sections-7-en.png)


## Viewing Sections on the Item Page

In the Tainacan admin panel, sections are seen as the highest-level dividers in the metadata list of the item page. On the item editing page, these dividers can even be collapsed, hiding all their metadata. On the public item page, though, there are many ways you may want to see a section. It is up to [theme developers](/dev/creating-compatible-themes) to implement these sections, using the [functions that load the sections](https://github.com/tainacan/tainacan/blob/develop/src/classes/theme-helper/template-tags.php ":ignore"). Without this, metadata are displayed with no separation between sections, although still respecting their order in the sections. Fortunately, for both [Tainacan Interface](/theme.md#tainacan-interface) and [Blocksy](/theme.md#blocksy), some example displays have already been implemented. The demonstrations below use the Tainacan Interface theme, but sections are not limited to it:

1. With the Tainacan Interface theme active, go to your collection settings.
2. The settings form has a grey area with the theme settings. Choose there which layout you want to use to show the sections. The options are:
   1. Default - A simple division with indentation and a line separating the sections;
   2. Tabs - Each section is in a tab;
   3. _Collapses_ - Each section is in a collapsible panel, similar to the editor. Several panels can be open at once, but only the first one is open at first;
   4. Accordion - Like _collapses_, but only one can be open at a time;
3. Save the settings and open the public page of an item on your site with the theme active.

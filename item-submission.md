# Item Submission

Tainacan [version _0.17_](/releases#tainacan-beta-017) brings the possibility of opening collections to _public submission_ of items (also called _self-deposit_). This means that users without administrative privileges, or even site visitors, can create items in a Collection themselves, **widening the possibilities of a _collaborative_ collection built by many people**.

Behind the scenes, Item Submission is nothing more than taking the [item creation form](/items#create-items), with the [metadata set up in the collection](/metadata#metadata-types), to a public page of the site. This is done with a [Gutenberg block](/gutenberg-blocks) and a few extra settings. On this page we explain how to set up your public Item Submission form. We will cover:

1. The adjustments needed in the [collection settings](#setting-up-the-collection);
2. The process of [creating the form block](#creating-the-item-submission-block);
3. Some [advanced settings](#advanced-block-settings) for the block;
4. Protecting the site against attacks [using _reCAPTCHA_ verification](#recaptcha-verification-on-the-form);
5. Some [frequently asked questions](#frequently-asked-questions) about this feature;

## Setting up the Collection

The settings page of every Collection has a field that enables item submission.

1. Go to the collection where you want to enable item submission and click "Settings";

   ![Collection settings button](/_assets/images/120-en.png)

2. In the "Item submission options" section, turn on "Allows item submission";

   ![Item submission options in the collection settings](/_assets/images/121-en.png)

3. With this field on, this collection can be listed in the item submission block, which we will talk about soon. When you enable it, new options appear, as described below.

   ![New item submission options in the collection settings](/_assets/images/122-en.png)

**"Allows submission by anonymous user"**: this is about which users can send this form. By default, it is not anyone visiting the site, but at least people registered in your WordPress system who have this power. If enabled, even people who have never logged in to the site can send information.

If you want to open your collection to anonymous users, it is important to understand that the items will have no record of who created them. In the admin system, the "Created by" field will only show "anonymous". In this case it may be useful to create a metadatum that identifies the **author of the submission**, for example a Text metadatum called "User name", marked as required.

**"Default submission item status"**: Every item created by the form has a default status. To make sure items can be validated before they reach the public collection, we recommend not choosing "Published". Prefer "Pending", which keeps the item waiting for review before publishing. "Private" and "Draft" are alternatives. The main difference is that draft items do not need to be complete, so not every validation, such as that of required metadata, has been done. Private items will only be seen by logged-in users with permission to do so, possibly the reviewers of your item approval flow.

> Note: If the collection is set to "Require document" (since version 1.5), the submission form also only accepts submissions with a document filled in. See Collections to learn more.

**"Use reCAPTCHA verification on submission form"**: Finally, as with any form on the Web, it is important to protect your site against attacks by malicious users. We describe this option in more detail in a separate section.

## Creating the Item Submission Block

To make your form available to site visitors, you need to create a page or post in your WordPress admin panel. As explained in more detail on our Gutenberg Blocks page, this is the new WordPress content editor, where you can name the page or even add content to present your form to the user, such as a title and an explanatory text.

1. Go to the WordPress dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click "Posts" (if you want to insert the block in a post) or "Pages" (if you want to insert the block in a page);

   ![Adding a new page or post](/_assets/images/123-en.png)

3. Then search for the _"Tainacan Item Submission Form"_ block in the block list to insert the form;

   ![Inserting the item submission block in a new page](/_assets/gifs/bloco_submissao_de_itens_1-en.gif)

4. At first the block is empty, because it expects you to set which collection this form refers to. When you click the _"Select a target Collection"_ button, the modal shows only the collections set up to accept public item submission, as mentioned [in the previous section](#setting-up-the-collection);

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/m7B1Axx00bk" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

5. Once the collection is chosen, the block is filled with a _visual preview_ of the form. To actually see the form in action, you need to click _"Preview"_ or publish the page;

   ![Viewing the item submission block in a new page](/_assets/gifs/bloco_submissao_de_itens_2-en.gif)

6. After the data is filled in, depending on the collection settings, the item may be published directly or go to the _draft tab_ of the collection. In this tab it can be evaluated and, if approved, made public in the Tainacan panel.

## Advanced Block Settings

The _submission block_ has some additional settings.

Click the _item submission block_ and then the _gear_ in the upper right corner of the screen; the right side panel of the editor shows a series of _block settings_;

![Submission block options](/_assets/gifs/bloco_submissao_de_itens_3-en.gif ':class=alignright')

**"Submission feedback"**: Set the feedback fields shown to the user after filling in the form. The first one is the message shown when the item has been successfully submitted through the form;

![Submission feedback settings of the block](/_assets/images/128-en.png)

After sending, the message appears as in the image below. If you do not fill in these fields, the block uses a default text:

![Message shown after the submission](/_assets/images/form_submission-en.png)

This may be a good place to say, for example, that the submission is being evaluated by the admin team and that, if approved, the item will be available in the collection items list.

### Section labels

As you can see in the block preview, the _item submission form_ has four large sections, in this order:

![Section labels settings of the block](/_assets/images/129-en.png)

1. The "Main document of the item", which can be a file, plain text or an online address via URL link;
2. The "Thumbnail", which represents the item in lists and is generated automatically from the "Document" by default, but can be submitted by the user;
3. The "Attachments list", which can be one or more files related in some way to the item;
4. The "Metadata list", which holds the general information of the item and gives shape to the data required by the form.

> Note: Since version 0.20, if the collection has [metadata sections](/metadata-sections.md), the block has the "Show metadata sections as steps on the form." option, which shows each section as a step, as in multi-page forms. Each step ends with a next button, and the submit button only appears on the last one.

These labels may make sense in the Tainacan admin interface, but you may prefer terms that communicate better with your public. For example, "Information" may be clearer than "Metadata", and "Extra files" better than "Attachments". So in this section you can change these labels. You can also leave them blank, which hides these separations between sections, giving the form fields a sense of unity.

### Metadata Input

In the "Metadata Input" panel, you can see all fields set up on the metadata screen of the collection settings.

![Metadata Input settings of the block](/_assets/images/130-en.png)

Here you can hide some metadata you do not consider appropriate for this form. For example, a field that stores whether the item was approved after review certainly does not need to be in the public form. Note, though, that if the metadatum is required, it cannot be disabled, since that would prevent submission.

### Form elements

This panel groups all the "hide/show" features for the form elements other than metadata. With these options, you can bring the layout of your form closer to that of a simpler form on your site, instead of the complex and rich component found in the Tainacan admin panel:

![Form elements settings of the block](/_assets/images/131-en.png)

![More form elements settings of the block](/_assets/images/132-en.png)

1. **Hide any of the round buttons for choosing the document type**: Hiding all three removes the labeled section. Hiding two of the three, the form no longer shows the round buttons and directly shows the field for the document of the only remaining type:

   a. **"Hide the Document type file button"**;

   b. **"Hide the Document type text button"**;

   c. **"Hide the Document type link button"**;

2. **"Hide the thumbnail section"**: useful if you want to rely on automatic generation from the document, or if your items are mostly textual and need no image;

3. **"Hide the attachments section"**: if your items do not need it;

4. **Show "allow comments" section**: This is the only element of the items form that starts hidden by default. In the unusual case where you want the user to decide by themselves whether their item can receive comments, enable this option;

5. **"Hide the metadata collapses"**: The whole metadata list has little arrows beside the names and lines below the inputs, which mark the collapses, buttons that hide that metadatum when clicked, to save space. If you prefer this feature not to appear, use this option. This is probably ideal if your form has few metadata;

6. **"Hide help information"**: Next to every metadatum and form section, a small round button with a question mark offers the user a "tooltip with filling tips". These tips come from the description field of each metadatum's settings. If you think this information is not needed here, you can disable them with this option;

7. **"Hide metadata type"**: Every metadata field in the form has, next to its label, a lighter text showing the metadata type (text, relationship, numeric, taxonomy…). This information may not be interesting in the public form, so it can be disabled here.

### Colors and Size

Finally, you can change some of the look of the form. Although the style of the components may vary depending on the theme used, some adjustments can be made in this panel. You may want to change the base font size (the font used in the admin panel is typically smaller than the one found in posts and pages) and, of course, colors in general. The colors are mostly shades of grey for lines and text, and two primary colors, which come from the Tainacan Turquoise Blue interface. These are important for links, buttons, help tooltips and hover effects on items. It is worth watching the resulting effects in the block preview to get an idea. The colors are in the "Styles" tab of the block settings.

![Colors settings of the block](/_assets/images/133-en.png)

![Colors settings of the block](/_assets/images/134-en.png)

![Size settings of the block](/_assets/images/135-en.png)

## reCAPTCHA verification on the form

On sites that have forms like these, it is very common for malicious users to attack the server. One of the most common ways to do this is using robots (automated scripts) that submit information to the form many times, either to spread SPAM or to overload the server and possibly bring it down.

To protect your site from this kind of attack, we strongly recommend a verification mechanism that can validate submissions made by real users. Although there are many solutions for this, the plugin offers built in the one we consider one of the simplest and most effective, Google's reCAPTCHA. You have probably come across it in some form on the web, where you had to check its checkbox and complete a challenge to go on with the submission. There are two steps to make it work in your item submission form:

1. [Set up the site](#setting-up-recaptcha-on-your-site) to get the reCAPTCHA key;
2. [Enable the collection](#enabling-the-collection-to-use-recaptcha) to use it;

### Setting up reCAPTCHA on your site

In the Tainacan admin panel, go to "Others" -> "Settings" and look for the "Item Submission Forms with reCAPTCHA" section. There you will find two fields that need to be filled in: "Google reCAPTCHA Site Key" and "Google reCAPTCHA Secret Key".

![Screenshot of the panel where the site is set up to use reCAPTCHA in item submission forms](/_assets/images/submissao-itens-captcha-1-en.png)

Both fields are obtained on the reCAPTCHA site, when you register your site at this link: https://www.google.com/reCAPTCHA/admin/create. Do not forget to click "Save Changes" when you finish this step.

### Enabling the Collection to use reCAPTCHA

In the submission form settings inside the collection form, turn on the "Use reCAPTCHA verification on submission form" option. Then save the collection.

> [!NOTE] Note that if you had already created a submission block before making these settings, you will need to delete it and insert the block again;

## Frequently Asked Questions

### Where do I set which questions the form will have?

The item submission form is nothing more than a mapping of the item editing form of your collection. So, to set which fields it will have, you need to edit the metadata of your collection. On the metadata page you can change their order, labels, descriptions and details such as whether they are required. More information [on this page](/metadata).

### How do I build a validation flow for submissions?

There is no specific identifier saying "This item came from a submission". By default, items submitted via the form are sent to the items list tab for the [status set in the collection](#setting-up-the-collection). This is how you make sure they do not become public right away and can be reviewed and approved first. What you can do is create a private Selection or Taxonomy metadatum (that does not appear in the form) to help you identify possible sub-steps of an approval flow (such as "Under evaluation", "Needs review") before the item is finally approved.

### I cannot create new terms through the form. Why?

For now, it is not possible to create new terms of _taxonomy metadata_ directly in the _item submission form_. This limitation exists because _Taxonomies_ are _repository-level_ settings and need an extra layer of security so that outside users do not cause problems in your _controlled vocabularies_. The feature is, however, open for discussion for future development.

### I want a form with fields not related to the collection. Is that possible?

The item submission module is meant for items of Tainacan collections. If you want to get information from your user and do not consider it information of a specific collection of your repository, what you may need is a form plugin for your site. There are [many available for WordPress](https://wordpress.org/plugins/search/form/ ":ignore") that can even be inserted on the same page as your item submission block, while making clear that they are separate information.

### I already use a reCAPTCHA plugin. Is there any integration with item submission?

Indeed, there are [some plugins that already enable reCAPTCHA](https://wordpress.org/plugins/search/reCaptcha/ ":ignore") in most forms of your site. These plugins, however, do not integrate automatically with Tainacan. But once you use them, you can take the _site key_ and the _secret key_ generated for them and copy them into the [settings fields](#setting-up-recaptcha-on-your-site), so everything is protected by the same mechanism, and you can even follow attack and protection statistics in the Google reCAPTCHA admin panel.

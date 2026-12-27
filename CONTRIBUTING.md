# Improve this Wiki

If you reached this page, you are probably thinking about contributing to our Wiki :smile: . That's great! As a Free Software project, Tainacan is built on the principles of collaboration at many levels: in **research**, in **code**, in **translation** and also in **documentation**. As a user, you can bring valuable contributions to make our material clearer and more accessible.

To collaborate, however, you need to get a little familiar with our documentation tools. Don't worry: here we give you the help you need to make quality contributions without difficulty! On this page you will see:

* [How to edit files online through GitHub](#editing-files-directly-on-github)
* [How the syntax of Wiki articles works](#getting-familiar-with-markdown-formatting)
* [How to test and make advanced contributions to the Wiki](#advanced-contribution-with-docsify)
* [How the Wiki file structure works](#understanding-the-wiki-structure)

## Editing files directly on GitHub

Our Wiki is hosted entirely on GitHub, in the following repository: https://github.com/tainacan/tainacan-wiki. You don't need much experience with Git to make small contributions, since the platform itself simplifies most of the process. For example, if you saw a spelling mistake in an article, click the **Edit on github** button in the upper right corner of the page. You will be taken to the "source code" of this page:

By clicking the edit button, shaped like a brush, you can make the changes you want and, at the end of the form, explain which changes you are proposing. When you submit a change proposal, GitHub is, behind the scenes, creating a *Fork* for you and opening a *Pull Request*.

For more complex contributions, involving creating pages, adding images, tabs, videos, or even changes to the Wiki navigation structure, we suggest following our [instructions to run Docsify](#advanced-contribution-with-docsify).

## Getting familiar with markdown formatting

Many collaborative systems adopt formatting conventions to make the work of editors easier. In our wiki, we use the **`markdown`** language for this, plus some extra features. This system consists of specific syntax and keywords that tell the software how a given text should be displayed.

### Work anywhere in the text:

| What it is 	                              |  What you write 	                                      | What you see                          |
|---------------------------------------------|-----------------------------------------------------------|---------------------------------------|
| Italic, bold or both 	                      | `*italic*, **bold** or ***both***` 	                      | *italic*, **bold** or ***both*** |
| Preformatted text                	          | ``Here goes the name of a function``        	          | `Here goes the name of a function`       |
| Links to wiki pages 	                      | `[Home page](/README.md)`                                 | [Home page](/README.md)  |
| Links to a section 	                      | `[Creating Collections](/collections#create-collections)` | [Creating Collections](/collections#create-collections) |
| Reference to a website address 	          | `https://tainacan.org`                                    | https://tainacan.org                                   |
| Reference to a link with a custom name      |	`[Tainacan Official Site](https://tainacan.org/)`         | [Tainacan Official Site](https://tainacan.org/) |
| Comments in text 	                          | `<!--This comment will not be shown on the page, only in its source code-->` | <!--This comment will not be shown on the page, only in its source code-->  |

### Work only at the start of lines:

| What it is 	          |  What you write 	                   | What you see                                                      |
|-------------------------|----------------------------------------|-------------------------------------------------------------------|
| Section heading         | `## Level 2`                           | <h2>Level 2</h2>                                                  |
| Section heading         | `### Level 3`                          | <h3>Level 3</h3>                                                  |
| Section heading         | `#### Level 4`                         | <h4>Level 4</h4>                                                  |
| Section heading         | `##### Level 5`                        | <h5>Level 5</h5>                                                  |
| Section heading         | `###### Level 6`                       | <h6>Level 6</h6>                                                  |
| Bulleted lists          | `* This is a point`<br>`* This is another point`<br>&nbsp;&nbsp;`* Point inside a point` | <ul><li>This is a point</li><li>This is another point<ul><li>Point inside a point</li></ul></li></ul> |
| Numbered lists          | `1. This is a point`<br>`2. This is another point`<br>&nbsp;&nbsp;`1. Point inside a point` | <ol><li>This is a point</li><li>This is another point<ol><li>Point inside a point</li></ol></li></ol> |
| Checklists              | `- [ ] This is a point`<br>`- [x] This is another point`<br>&nbsp;&nbsp;`- [ ] Point inside a point` | <ul class="task-list"><li class="task-list-item"><label><input disabled="" type="checkbox">This is a point</label></li><li class="task-list-item"><label><input checked disabled="" type="checkbox">This is another point</label><ul class="task-list"><li class="task-list-item"><label><input disabled="" type="checkbox">Point inside a point</label></li></ul></li></ul> |
| Highlights              | `> This is an important remark.`       | <blockquote><p>This is an important remark.</p></blockquote> |
| Warnings                | `> [!WARNING] **Warning**: This is a sensitive remark.` | <div class="callout warning"><p><strong>Warning</strong> This is a sensitive remark.</p></div>              |
| Notes                   | `> [!NOTE] **Note**: This is a secondary remark.` | <div class="callout note"><p><strong>Note</strong>: This is a secondary remark.</p></div>  |
| Tips                    | `> [!TIP] **Tip**: This is a useful remark.` | <div class="callout tip"><p><strong>Tip</strong>: This is a useful remark.</p></div>  |
| Important               | `> [!IMPORTANT] **Important**: This is a key remark.` | <div class="callout important"><p><strong>Important</strong>: This is a key remark.</p></div>  |
| Caution                 | `> [!CAUTION] **Caution**: This is a risky remark.` | <div class="callout caution"><p><strong>Caution</strong>: This is a risky remark.</p></div>  |

### Lines

To simply separate sections with a line, use:

```
------
```

Which will be rendered as:

------

> Note: leave at least one blank line between this symbol and any other text, otherwise it will be read as a heading.

### Images
| What it is 	          |  What you write 	                   | What you see                                                      |
|-------------------------|----------------------------------------|-------------------------------------------------------------------|
| Image and description   | `![Tainacan logo](/_assets/images/logo_tainacan.png)` | ![Tainacan logo](/_assets/images/logo_tainacan.png) |
| Image and description, resized | `![Tainacan logo](/_assets/images/logo_tainacan.png ':size=50')` | ![Tainacan logo](/_assets/images/logo_tainacan.png ':size=50') |

In the same way you pass `:size=50` between single quotes, you can also pass a CSS class. We have three CSS classes:
- `:class=alignwide`: makes the image wider, so it goes a little beyond the limits of the page content;
- `:class=alignright`: lets the text flow along the left side of the image;
- `:class=alignleft`: lets the text flow along the right side of the image;

### Videos

We use an `iframe` to embed media, which is the standard option for most online video platforms. For example, to embed a YouTube video:

```html
<iframe 
    width="560" 
    height="513" 
    src="https://www.youtube.com/embed/gFJfyHRKaE0?start=18"
    frameborder="0" allow="accelerometer; 
    autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen>
```
> [!NOTE] Note that the width (560px), the height (513px) and the start time of the video (18s) are set.

The result will look like this:

<iframe width="560" height="513" src="https://www.youtube.com/embed/gFJfyHRKaE0?start=18" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Code snippets

`markdown` itself can show preformatted code snippets, but we can also add directives to highlight some languages: just wrap the code with three backticks ` ``` ` before and after its content. For `php` code, for example, start with ` ```php `. The result will look like this:

```php
<?php
function foo($arg_1, $arg_2, /* ..., */ $arg_n)
{
    echo "Example function.\n";
    return $retval;
}
?>
```

### Tabs

One of the extra things our Wiki can do beyond `markdown` is render tabs. They can be useful to split content into sections within the same page. For example, the code below:

```markdown
<!-- tabs:start -->

#### ** Tab 1 **

Content of Tab 1

#### ** Tab 2 **

Content of Tab 2

#### ** Tab 3 **

Content of Tab 3

<!-- tabs:end -->

```

Will be rendered as:
<!-- tabs:start -->

#### ** Tab 1 **

Content of Tab 1

#### ** Tab 2 **

Content of Tab 2

#### ** Tab 3 **

Content of Tab 3

<!-- tabs:end -->

### Collapses

To hide some long content in collapsible regions, we use the `HTML` tags `<details></details>` and `<summary></summary>`. For example:

```
<details>
<summary>A collapse (Click to expand)</summary>

- Markdown content in here
- And whatever else is needed

</details>
```

Will result in:
<details>
<summary>A collapse (Click to expand)</summary>

- Markdown content in here
- And whatever else is needed

</details>

> [!NOTE] Note that there is a blank line between the `HTML` code and the `markdown`.

### Tables

Creating tables is a little limited in `markdown`. Here is an example:

```
| Header 1      | Header 2      |
|---------------|---------------|
| Data 1        | Data 2        |
| Data 3        | Data 4        |
```

Which generates the following table:

| Header 1      | Header 2      |
|---------------|---------------|
| Data 1        | Data 2        |
| Data 3        | Data 4        |

To add line breaks inside `markdown` tables, we use the `HTML` tag `<br>`:

```
| Header 1      | Header 2           |
|---------------|--------------------|
| Data 1        | Data 2             |
| Data 3        | Data 4<br>Data 5   |
```

Which results in the following table:

| Header 1      | Header 2           |
|---------------|--------------------|
| Data 1        | Data 2             |
| Data 3        | Data 4<br>Data 5   |

## Advanced contribution with Docsify

Everything shown so far can be [edited directly through GitHub](#editing-files-directly-on-github), but it is hard to predict how some more advanced features will look, such as images or tabs, which can only really be seen once submitted to the Wiki. For these and other more advanced contributions, such as changing the navigation structure, we suggest testing the content on your local machine, which requires some extra knowledge.

### Preparing the environment

On your machine, you need to have installed:

* Git
* NodeJS

First, make a *Fork* of our repository on GitHub:

Clone and open your local copy. We assume here that you have already done the [initial Git setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup), using an account created on GitHub:

```
git clone https://github.com/YOUR_USERNAME/tainacan-wiki
cd tainacan-wiki
```

The next command makes sure your *Fork* can be synchronized in the future with updates from the original Wiki repository:

```
git remote add upstream https://github.com/tainacan/tainacan-wiki.git
```

Now install globally the Docsify `CLI`, the framework that helps us build the Wiki:

```
npm i docsify-cli -g
```

Make sure you are in the repository folder (`cd tainacan-wiki`, or whatever path is needed) and start the Docsify server:

```
docsify serve
```

This starts a local test server, usually at `http://localhost:3000`. When you open this address in your browser, you will have a preview of how the Wiki will look after the edits made in your local copy. Any change to a file inside the repository is reflected automatically at this address as soon as the file is saved.

### Making your first contribution through a Pull Request

The procedure above, except for the last command, only needs to be done once. Below we detail how to propose a change to a Wiki file. Suppose you want to add more information about [Hosting](/hosting). This file, in English, is at `/hosting.md`, as can be seen from the address in the browser bar.

A good practice is to start by updating your local repository with the changes that may have been made in the official wiki repository:

```
git fetch upstream
git merge upstream/master
```

Then make the changes you want and save the file. Update your *Fork*:

```
git add .
git commit -m "Update the hosting page with more options."
git push
```

You should be able to see the changes in your repository on GitHub. Then go to the [official Wiki repository](https://github.com/tainacan/tainacan-wiki) and click the "Create Pull Request" option:

You will choose your *Fork* as the source of the *Pull Request* and can write a description summarizing your changes.

Once the request is created, just wait for the team's review!

## Understanding the Wiki structure

Now that you are able to collaborate and test changes in our Wiki, it is time to understand a little better how Docsify works. It turns the `markdown` files in our repository into the site you see hosted at https://tainacan.github.io/tainacan-wiki/.

Looking at the file structure of the repository, we have the following pages and files, among others:

```
/_assets
/dev
    README.md
    _sidebar.md
/pt-br
    /_assets
    /dev
        README.md
        _sidebar.md
    CONTRIBUTING.md
    README.md
    _coverpage.md
    _navbar.md
    _sidebar.md
    collections.md
CONTRIBUTING.md
README.md
_coverpage.md
_navbar.md
_sidebar.md
collections.md
index.html
style.css
```
Let's comment on some of them:

* **/_assets**: the folder where we keep images and other media files. It exists at inner levels of the Wiki to keep files related to that scope;
* **/dev**: the folder with the part of the Wiki related to developer documentation. This separation helps organize the long content of the Wiki. In the future, other folders for specific parts of the Wiki may be created, as long as the references to the files in them are adjusted;
* **/pt-br**: the folder with the Wiki documentation translated into Brazilian Portuguese. Note that almost all files and folders of the rest of the Wiki are replicated here. When there is no translated version of a file in this folder, the user is redirected to the corresponding file in the root folder;
* **CONTRIBUTING.md**: instructions for those who want to collaborate with the Wiki. You are reading this file; its translated version is at `/pt-br/CONTRIBUTING.md`;
* **README.md**: the Wiki home page, loaded when you open `/`. We use the name README so that GitHub also recognizes this file as the presentation one. The translated version is at `/pt-br/README.md` and is loaded when you open `/pt-br`. Inside the `/dev` folders there is also a version of this file, which is the home page of the Developers section;
* **_coverpage.md**: the cover page, loaded above the home page;
* **_navbar.md**: the top bar of the Wiki; it currently has a link to the official site and a dropdown to choose the site language. This is a special page rendered by Docsify, which turns sublists, for example, into dropdowns;
* **_sidebar.md**: list of links shown in the sidebar. Note that there is one in the `/pt-br` folder with translated content, and there are also versions in the `/dev` and `/pt-br/dev` folders. This makes sure that, when browsing files of the developers section, a list of links dedicated to the subject is shown.
* **collections.md**: an example of one of the many ordinary pages of the Wiki. These pages usually have their own hierarchy defined by the section headings, which are also shown in the sidebar when you open the page;
* **index.html**: the file used to configure Docsify, plugins and imports. We do not recommend changing it unless you know what you are doing!
* **style.css**: the CSS stylesheet of the site, which customizes the look of the Wiki.

We strongly encourage exploring this structure and making changes with the local Docsify test server to get familiar with the concepts. For more details, see the [Docsify documentation](https://docsify.js.org/).

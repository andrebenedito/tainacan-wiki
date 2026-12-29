# Optimization

## Guides to optimize Tainacan

This page gathers tips and configuration guidelines to your server in order to optimize Tainacan performance.

Some of the things listed here can be performed directly in tha WordPress admin panel, while others might need you to edit some configuration files and have access to your server configuration. It might also be needed some knowledge on server administration.

------

## System check

Taincan has a **System Check** page that gives you important information on your installation:

1. Access the WordPress admin panel;
2. In the left menu, pass the mouse over Tainacan;
3. Select the subitem **System Check**;

This screen gives you the following information:

* **WordPress version**: Gives you the current WordPress version compared to the latest version
* **PHP version**: Gives you the version of the PHP installed on your server
* **Database version**: Gives you the version of the database server installed on your server
* **PHP modules**: Gives you information about required and recommended PHP modules installed on your server
* **Maximum exection time of PHP scripts**: Gives you the current value for the Maximum exection time of PHP scripts
* **Permalinks structure**: Informs you if your permalink strucutre is configured correctly
* **Uploads folder**: Informs you if the permission to write in your uploads folder is configured correctly
* **Upload limit**: Gives you the maximum file size an user can upload, as it is configured in your server
* **Cron**: Informs you about cron jobs configuration

Results have a small icon (▇) at the left indicating:

* <span style="color: #a23939">▇</span> - Incorrect configuration, Tainacan may not work;
* <span style="color: #e69810">▇</span> - Partially correct configuration, some functions might not work
* <span style="color: #25a189">▇</span> - Correct!

### Imagick module permissions (solves not generating thumbnails from PDF files)

Imagick module is used to extract the first page from a PDF file and automatically generate a thumbnail for the item. If it is not present, System check will throw a warning.

However, due to recent changes in Imagick package, it may come pre-configured in a way it does not have the rights to open and read PDF files.

In order to solve this you must do the following.

In file `/etc/ImageMagick-6/policy.xml` (or `/etc/ImageMagick/policy.xml`) find the following line

```
<policy domain="coder" rights="none" pattern="PDF" />
```

and change it to allow reading and writing by the PDF coder in ImageMagick:

```
<policy domain="coder" rights="read|write" pattern="PDF" />
```

Finally, don't forget to restart your web server.

------

## Performance guidelines

### Reduce the number of metadata shown by default in the list

If your items list is slow, especially in the "table" view, reduce the number of metadata shown by default in the list. The fewer metadata shown in the list, the faster it will be.

To do this, go to the metadata settings page of your collection, edit the metadata, look for the "Display on listing" option and choose "Optional". This option still lets users choose to see this metadatum in the list if they want, but removes it from the list by default, speeding up loading for visitors.

### Limit the maximum number of items in a list

By default, Tainacan has a limit of 96 items per page in any list or API request. Run some tests and check whether this number suits your server.

If this number is too high and requests are too slow, you can lower it to ensure a good user experience.

Likewise, if your server is more powerful, you can raise this number and offer more complete lists. This is especially useful for the links generated for visitors to access the collection in other formats, such as CSV. The more items per page, the fewer pages they will need to access to retrieve all items of a collection.

To change this setting, add the following line to your `wp-config.php` file:

```php
define('TAINACAN_API_MAX_ITEMS_PER_PAGE', 96);
```

Replacing 96 with the number you prefer.

### Improving text search speed

For small collections, the default Tainacan settings should work well, and the general keyword search can be efficient. For somewhat larger collections, however, this search, which looks for a term in all metadata of an item, can be quite inefficient.

For this bottleneck there is an ideal solution and a stopgap one.

The ideal solution is to integrate WordPress with a search server called Elastic Search. Installing and setting up Elastic Search is outside the scope of this documentation, at least for now, but once you have such a server running, just install the ElasticPress plugin. (This integration is still experimental but with excellent results. As soon as it is more mature we will write specific documentation. Meanwhile, it would be great to hear about your attempts.)

The stopgap solution is to restrict the search to the default WordPress behavior, which looks for terms only in the title and description of items. Although much less comprehensive, it is much faster.

To do this, add the following line to your `wp-config.php` file:

```php
define('TAINACAN_DISABLE_DEFAULT_SEARCH_ENGINE', true);
```

More information in the developer documentation of the [search engine](/dev/search-engine).

### Adjusting facets

By default, the values loaded for facets always take into account the current search. This means that, as filters are selected, the facets are reloaded and bring only the values that will still return items. This way, as the user filters, the options in the facets shrink, creating a search "funnel".

If this behavior does not suit you, you can set Tainacan to always show all possible values in a facet, ignoring the current search (in some cases this can also improve performance).

To do this, add the following line to your `wp-config.php` file:

```php
define('TAINACAN_FACETS_DISABLE_FILTER_ITEMS', true);
```

### Improving facets loading speed

Many facets, or filters, can also worsen the experience of your site depending on the size of your collection and the capacity of your server.

If your facets load slowly, the best thing is to look at the guidelines in the "Server settings adjustments" section of this page.

If you do not have access to or cannot change the server settings, here are some alternatives:

1. Consider reducing the number of facets, keeping only the essential ones. If some facets are essential for management work but unnecessary for general public browsing, mark them as "visible only to editors". This way you improve your visitor's experience.
2. Disable the item count per facet. To do this, add the following line to your `wp-config.php` file:

```php
define('TAINACAN_FACETS_DISABLE_COUNT_ITEMS', true);
```

More information about facets in the developer documentation of the [faceted search](/dev/faceted-search).

---

## Server settings adjustments

The adjustments in this section concern the settings of your Apache server. How you access and make these settings can vary a lot depending on the server or hosting service used. In some hosting services, you may not have access to all these options.

To know exactly how to make each of these settings, see the documentation of the server used, the responsible system administrator or the technical support of your hosting. The directives recommended here are based on a server with the following settings:

- Processor: Intel(R) Xeon(R) CPU E5-2609 0 @ 2.40GHz, 4 cores;
- Operating system: Ubuntu Linux 16.04.1;
- Real and virtual memory: 16 GB and 2 GB;
- Kernel and CPU: Linux 4.4.0-72-generic on x86_64
- Apache version: 2.4

### Increase your server _timeout_

By default, most servers are set with a timeout of `30 seconds`. This means that any request that takes more than 30 seconds to complete is canceled.

In general this time is enough, but it can be a bottleneck in some specific operations, such as some exports, imports and bulk editions of items.

To be safe, increase this value to something around `200` to `300 seconds`.

### Set up _KeepAlive_

This directive, if set to `on`, allows persistent connections to Apache. For better performance, it is recommended to set this option to `on` and allow more than one request per connection.

MaxKeepAliveRequests: This directive sets the number of requests allowed per connection when the KeepAlive option above is set to `on`. Set this option to `0` to mean an unlimited number.

KeepAliveTimeout: This directive sets how long, in seconds, Apache will wait for a further request before closing the connection. The value `10` is a good average to use.

### Set up _MPM Prefork_

On some Tainacan pages, especially the items list, many simultaneous requests are made to the server. To improve performance in these situations, it is recommended that you set up the MPM Prefork module of the Apache server.

To understand each configuration directive below, we recommend reading article [1](https://elias.praciano.com/2015/12/como-configurar-o-modulo-mpm-prefork-para-melhorar-a-performance-do-servidor-web-apache/) (in Portuguese), which explains all the aspects involved, and to determine the best setup for your environment, we recommend reading article [2](https://www.woktron.com/secure/knowledgebase/133/How-to-optimize-Apache-performance.html), which offers a simple and objective approach to these settings.

Below are the recommended settings, to be made in the `/etc/apache2/mods-availave/mpm_prefork.conf` file:

- **StartServers**: set the value to `4`.
- **MaxClients**: set the value to `256`.
- **MinSpareServers**: set the value to `15`.
- **MaxSpareServer**: set the value to `30`.
- **MaxRequestsPerChild**: set the value to `5`.
- **MaxRequestWorkers**: set the value to `250`.

Once these settings are made, another important aspect is hardening the WordPress installation where the Tainacan plugin and theme will run. The next section covers this.

---

## Hardening WordPress

The first step is to set the permissions of the installation files and directories correctly. This can be done with the following commands:

For directories:

```terminal
find /path/to/the/wordpress/folder/ -type d -exec chmod 755 {} \;
```

For files:

```terminal
find /path/to/the/wordpress/folder/ -type f -exec chmod 644 {} \;
```

Another protective measure can be added where scripts should generally not be accessed by any user. One way to do this is to use `mod_rewrite` to block the scripts in the `.htaccess` file.

```directive
RewriteEngine On
RewriteBase /
RewriteRule ^wp-admin/includes/ - [F,L]
RewriteRule !^wp-includes/ - [S=3]
RewriteRule ^wp-includes/[^/]+\.php$ - [F,L]
RewriteRule ^wp-includes/js/tinymce/langs/.+\.php - [F,L]
RewriteRule ^wp-includes/theme-compat/ - [F,L]
```

Blocking access to the `wp-config.php` file through `.htaccess` is another useful measure. To do this, just add the following code to the `.htaccess` file of the WordPress installation:

```php
<files wp-config.php>

order allow,deny

deny from all

</files>
```

Disable file listing and direct access to _.php_ files in the uploads directory. This can be done by adding an `.htaccess` file inside the `/wp-content/uploads` directory of the WordPress installation with the following content:

```php
Options -Indexes

<Files *.php>

Require all denied

</Files>
```

### Wordfence

To close the security recommendations, we recommend installing, activating and setting up the [Wordfence](https://wordpress.org/plugins/wordfence/) plugin, which has a range of features meant to protect the WordPress installation from many kinds of attacks and exploitation of vulnerabilities.

The plugin and its documentation can be found [here](https://wordpress.org/plugins/wordfence/).

## Cache

There are many cache plugins for WordPress that can greatly speed up page loading for your visitors.

There is one precaution to take when using a cache plugin. Since Tainacan uses "nonces", which are security codes to check the user's intention to perform certain actions, you need to set the cache to last no longer than 12 hours. These codes last that long and, if the cache lasts more than 12 hours, you may visit the site with an expired code and have permission problems.

For more details about this, see [these](https://medium.com/myatus/wordpress-caching-and-nonce-lifespan-bb357d984da9) [articles](https://joshpress.net/wordpress-nonces-and-wordpress-caching/).

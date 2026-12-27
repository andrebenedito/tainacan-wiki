# Tainacan User Roles

WordPress administrators usually find the following user roles by default:

* **Administrator** - The "boss" of the system, who can change any content and also manage plugins, themes and other site settings.
* **Editor** - Users with access and editing permission for site content such as Posts and Comments. They can also upload images, create categories and do similar tasks.
* **Author** - Users who can create content and edit their own Posts.
* **Contributor** - Similar to Author, but cannot publish the post; that is left to roles with more power. They cannot manage media such as images, nor create categories.
* **Subscriber** - Users with no power inside the WordPress admin panel, who only see what is public on the site. They exist only to keep track of logged-in users who can, for example, read posts reserved for subscribers.

When you install Tainacan, though, new user roles appear. Let's see what they are:

* **Tainacan Administrator**: Has administrative powers over the repository, its items and content, and can even set up new user roles and change their capabilities.
* **Tainacan Editor**: Can create, publish and edit items and collections, including those of other users.
* **Tainacan Author**: Can create and publish collections and items, but cannot edit published items nor edit other users' items.

Note that **Tainacan user roles do not grant any of the privileges that may be needed to work with the rest of the WordPress content**. This way, you can have a user who manages your repository without interfering with the blog content.

> [!NOTE]
> The opposite, however, depends on the level. While the *Tainacan Administrator* has no capability over the WordPress admin panel by default, the *WordPress Administrator* has all the capabilities of the *Tainacan Administrator*, plus their own. The *WordPress Editor* also has all the capabilities that the *Tainacan Administrator* has. On the other hand, the *Tainacan Author* has, by default, the same level of permission as a *WordPress Subscriber* in the WordPress admin panel.

Let's look at some situations that may come up and the best kind of role to give a user in each:

1. If a user should only be able to create and edit their own items in Tainacan - without changing other users' items - and without touching the blog or site content, the right role is probably *Tainacan Author*;
2. If a user should be able to fully manage a Tainacan repository, but not change anything on the WordPress site, their role should be *Tainacan Administrator*;
3. If a user should be able to create and edit items in Tainacan and, at the same time, create and moderate posts in WordPress, the most suitable role would be *Editor* (from WordPress);
4. If a user should have control over the whole Tainacan repository, but in WordPress should only edit their own posts, they should be an *Author* (from WordPress) and their role should be edited, using [the Tainacan role settings page](/manage-user-roles.md), to grant the Tainacan capabilities they need.

Tainacan capabilities were designed this way because it is not possible, *by default*, to change which WordPress capabilities a user role has. This is entirely possible, though, with one of the many WordPress plugins for setting up capabilities and roles ([see some here](https://wordpress.org/plugins/search/user+roles/ ':ignore')).

Learn more about:

* The [Tainacan Capabilities](/capabilities.md)
* How to [Manage User Roles](/manage-user-roles.md)
* How to [Manage Specific Capabilities](/manage-specific-capabilities.md) in certain collections
* How to [Change parts of the admin appearance](/admin-appearance.md) by user role

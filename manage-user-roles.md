# Manage User Roles

Since Tainacan version 0.15, you can set up **user roles** with regard to [the Tainacan capabilities](/capabilities.md). This makes it easy to limit *Tainacan Editors'* access to some settings, or even to give *Authors* of your WordPress site some editing capabilities in your repository's admin panel.

This feature is in the Tainacan menu, under "Others" > "User roles":

![User Roles management screen](/_assets/images/manage-user-roles-1-en.png)

Only users with the [Manage Users](/capabilities#repository-in-general) capability can open this screen.

## WordPress capabilities vs. Tainacan capabilities

Note that, besides the user roles created for Tainacan, the default WordPress roles are also listed. You cannot delete these roles, and the capabilities you set here only concern Tainacan. To manage other capabilities by role, such as "Edit posts" or "Switch themes", there are specific WordPress plugins. Here we only deal with what affects Tainacan.

With this split, users who only have Tainacan roles will not have access to other capabilities of the site. You can change that by giving the user more than one role, or by assigning Tainacan capabilities to WordPress roles.

## Editing a User Role

Clicking the pencil icon of any of the roles above opens the following screen:

![User Role settings screen, Repository tab](/_assets/images/manage-user-roles-2-en.png)

Besides the name, in the "Role name" field, you can check the boxes for each capability assigned to that user role. Note that, as explained in the [capabilities page](/capabilities), some capabilities affect others. The "Manage Tainacan" capability, in this case, already grants the role all other capabilities by default.

In the "Collections" tab, we can manage not only capabilities that affect all collections, but also set, for certain collections, whether that role will have a capability or not:

![User Role settings screen, Collections tab](/_assets/images/manage-user-roles-3-en.png)

In this case, any capability checked for all collections will affect the capability of the same name when you switch to specific collections.

## Creating roles from scratch, or from other roles

![Creating a user role based on another one](/_assets/images/manage-user-roles-4-en.png ':size=220 :class=alignright')

You may want to create a new user role with very specific capabilities. In this case, just click the "New role" button, next to the title of the User roles screen, and choose "Blank". This creates a clean role, with no capabilities.

But if what you want is a role with capabilities very similar to those of a "Tainacan Editor", with a few exceptions, there is a simpler way: in the same "New role" button menu, under "Create a role based on:", choose one of the Tainacan roles as a *template*. The new role will then have the same capabilities as the template you chose.

## Setting up specific capabilities

The process described on this page takes you through a settings path with this flow:

> User Role > Capability > Repository > Collection

This works well for most cases. But there may be situations where you want to remove or add a capability for a role in one specific collection. In this case, a better flow would be:

> Collection > Capability > User Role

To learn how to do that, see the documentation on how to [Manage Specific Capabilities](/manage-specific-capabilities.md)

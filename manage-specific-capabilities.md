# Manage Specific Capabilities

Since Tainacan version 0.15, in the Tainacan Admin Panel you can open the Capabilities settings screen, both at the repository level and at the level of a collection:

![Capabilities screen related to a collection.](/_assets/images/manage-specific-capabilities-1-en.png)

This screen lists every capability that is in some way related to that repository or that collection. You can also filter the list by the user roles that have each capability.

When you edit a capability, you can see which roles have it. Roles are split into two groups:
 * **Inherited roles** are those that do not have this capability specifically, but have another, more important capability that covers it. For example, Administrators usually have the "Manage Tainacan" capability, which makes any other capability unnecessary, since it grants access to all the others. To remove this kind of capability, you first need to uncheck the more important capability, and then set which specific ones the role should have.
 * **Associated roles** are those that can actually be associated, or not, with this capability.

![Editing the roles associated with a specific capability.](/_assets/images/manage-specific-capabilities-2-en.png)

To reach these screens, the user needs a role with the [Manage Users](/capabilities#repository-in-general) or [Edit users permissions](/capabilities#collection) capability.

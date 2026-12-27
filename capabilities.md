# Tainacan Capabilities

Tainacan capabilities are split into two levels: *repository* and *collections*. The main difference is that collection capabilities can apply to all collections in the repository or to each collection specifically.

Some capabilities can grant access equivalent to other capabilities, because they are considered "super capabilities". For example, a user who has the "Manage Tainacan" capability does not need any other capability, since it gives them access to every feature. See their descriptions below:

<!-- tabs:start -->

### ** Repository Level **

## Repository

### Repository in general
| Name						    	| Description		|
|-----------------------------------|---------------|
| Manage Tainacan	    		| Manage all Tainacan features and all Collections |
| Manage Users	| [Manage users roles and permissions](/manage-user-roles.md) |

### Taxonomies
| Name					 	   | Description    |
|------------------------------|--------------|
| Create and edit taxonomies		  	   | Create new taxonomies and edit their terms |
| Delete Taxonomies	  	   | Delete taxonomies and their terms |
| Edit all Taxonomies  | Edit taxonomies and terms created by other users |
| Delete all Taxonomies | Delete taxonomies and terms created by other users |
| View private taxonomies 	   | Access private taxonomies and their terms |

### Metadata
| Name					 | Description	|
|------------------------|--------------|
| Manage Repository Metadata		 | Create and edit repository-level metadata |
| Delete Repository Metadata		 | Delete repository-level metadata |
| View private repository metadata | Access private repository-level metadata |

### Filters
| Name				   | Description	  |
|----------------------|--------------|
| Manage Repository Filters	   | Create and edit repository-level filters |
| Delete Repository Filters	   | Delete repository-level filters |
| View private repository filters | Access private repository-level filters |

### Activities
| Name				   | Description	  |
|----------------------|--------------|
| View Logs	   | Access activity logs and system events. Note that activities may contain information about private collections, items and taxonomies. |

#### ** Collections Level **

## Collections

Collection-level capabilities exist in two instances: the **general** one, which affects all collections, and the **specific** one, which affects only one collection. This way, you can set up user roles that have access to all collections or only to some. So all of the following capabilities can vary between these instances:

### Collection
| Name								| Description		|
|-----------------------------------|---------------|
| Manage Collection					| Set up the collection and manage all its items, metadata and filters |
| Edit users permissions	| Manage user roles and capabilities with regard to this collection |
| Bulk edit items 			| Run bulk edition or bulk addition operations on items of this collection. Note that without other capabilities such as "Edit items" or "Edit others items", this capability has no effect. |

### Metadata
| Name					 | Description	|
|------------------------|--------------|
| Manage metadata		 | Create and edit metadata in this collection |
| Delete metadata		 | Delete metadata in this collection |
| View private metadata | Access private metadata in this collection |

### Filters
| Name				   | Description	  |
|----------------------|--------------|
| Manage filters	   | Create and edit filters in this collection |
| Delete filters	   | Delete filters in this collection |
| View private filters | Access private filters in this collection |

### Items
| Name					 	    | Description    |
|-------------------------------|--------------|
| Edit items		  	   		| Create and edit items in this collection  |
| Delete items	  	   			| Delete items in this collection  |
| Edit others items  		| Edit items created by other users in this collection |
| Edit published items  		| Edit published items in this collection |
| Delete others items 		| Delete items created by other users in this collection |
| Delete published items 		| Delete published items in this collection |
| View others private items 	   		| Access private items in this collection |
| Publish items				| Publish items in this collection. Without this capability, the user can only save their own items as draft or pending |
| Edit private items			| Edit private items in this collection. Split from "Edit others items" since version 0.21.14 |
| Delete private items		| Delete private items in this collection. Split from "Delete others items" since version 0.21.14 |

<!-- tabs:end -->

These are the Tainacan-related capabilities. See [here](/manage-user-roles.md) how to edit user roles so they have more or fewer of them, and [here](/manage-specific-capabilities.md) how to remove or add exceptions in certain collections.

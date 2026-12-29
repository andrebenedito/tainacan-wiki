# Activity Log

Every action taken in Tainacan is logged and can be checked at the repository level, the collection level, in each item and, since version 1.1, in each metadatum of an item.

> Note: Since version 1.1, activities are shown as a **timeline**, grouped by day, with an icon for each kind of action, direct links to what was changed and a clearer "View changes" window. See also [Value history of a metadatum](#value-history-of-a-metadatum) and [Migrating the legacy logs](#migrating-the-legacy-logs).

Clicking "View changes" on an activity opens a window with:

![“View changes” window of an activity, with the values before and after the change](/_assets/images/103-en.png)

	a. The **activity description**;

	b. The **date and time** of the activity;

	c. The **author** of the activity;

	d. **Two lists**:

		○ On the left, the panel shows the information before the change;

		○ On the right, the panel shows the information after the change.

	e. The **"Close"** button. A change cannot be reverted from this window.

## Repository activity log

Gathers activities such as creating, editing and deleting collections, repository-level metadata and filters, and taxonomies. Since version 1.0, import, export and bulk edition processes are followed on a page of their own, "Processes". See [Background processes](#background-processes).

1. Go to the *WordPress* dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click Tainacan;

   ![Go to the dashboard](/_assets/images/051-en.png)

3. In the "Repository" side menu, click "Activities";

   ![Tainacan home screen with “Activities” highlighted in the “Repository” side menu](/_assets/images/104-en.png)

4. On this page you can filter the activities by:

   a. **"Range of dates"**;

   b. **User**, in the "Search users to filter..." field;

   c. **General search**, in the "Type and press Enter..." field.

   ![Repository activities, with arrows pointing to the general search, the user search and the date range](/_assets/images/105-en.png)

## Collection activity log

Gathers activities such as creating, editing and deleting items, collection-level metadata and filter settings, and collection settings.

1. Go to the *WordPress* dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click Tainacan;

   ![Go to the dashboard](/_assets/images/051-en.png)

3. On the card of the collection you want, click "Items list" and then, in the collection side menu, "Activities";

   ![Items list of a collection with “Activities” highlighted in the collection side menu](/_assets/images/106-en.png)

4. On this page you can filter the activities by:

   ![Collection activities, with arrows pointing to the general search, the user search and the date range](/_assets/images/107-en.png)

   a. **"Range of dates"**;

   b. **User**, in the "Search users to filter..." field;

   c. **General search**, in the "Type and press Enter..." field.

## Item activity log

Gathers activities such as creating, editing and deleting values in the item.

1. Go to the *WordPress* dashboard;

   ![Go to the dashboard](/_assets/images/050-en.png)

2. In the left sidebar, click Tainacan;

   ![Go to the dashboard](/_assets/images/051-en.png)

3. On the card of the collection you want, click "Items list" and then open the item whose activities you want to check;

   ![Collection items list, with an arrow pointing to the item to open](/_assets/images/108-en.png)

4. At the bottom of the item, click "View activity logs";

   ![Item page with the “View activity logs” button highlighted in the footer](/_assets/images/109-en.png)

5. On this page you can filter the activities by:

   ![Item activities, with arrows pointing to the search, the user search and the date range](/_assets/images/110-en.png)

   a. **"Range of dates"**;

   b. **User**, in the "Search users to filter..." field;

   c. **General search**, in the "Type and press Enter..." field.

## Value history of a metadatum

Since version 1.1, once the legacy logs have been migrated (see below), the item page in the admin panel shows an icon next to the title of each metadatum. Clicking it opens a window with every value that metadatum has had, who made each change and when.

## Migrating the legacy logs

Up to version 1.0, activities were stored in the same database table as WordPress posts, which made queries slow. Since version 1.1 they have their own table and, since version 1.5, that table is always used. So, on sites that come from earlier versions, the old history may look empty until it is migrated.

To migrate from the admin panel (version 1.5 and later):

1. In the Tainacan menu, go to "Others" → "Management Tools";
2. On the "Legacy logs migration" card, set the "Batch size", that is, how many records are handled at a time (default 500, maximum 1000);
3. Click "Run". The migration runs as a background process, which can be followed in "Processes". Running it again is safe, because records that were already migrated are skipped;
4. Check the history. Only then, if you want, run it again with the "Delete migrated legacy records from wp_posts" option checked.

!>**Warning**: Deleting the legacy records is permanent. Back up the database first.

The migration can also be run from the command line, with `wp tainacan logs migrate`. See [Tainacan CLI](/tainacan-cli).

## Background processes

Imports, exports, bulk editions, document indexing and migrations run in the background, so the browser is not blocked. Since version 1.0 they are followed on the **"Processes"** page, in the Tainacan menu. It shows the progress of each process, the log file and, when there are errors, the error log file.

Since version 1.4, the processes table shows the state of each one more clearly, and processes that get stuck (such as an interrupted bulk edition) get more waiting time, automatic retries and a watchdog that resumes or ends them more safely.

> Note: If a process seems stuck for a long time, first check the "Processes" page and the log file. Problems with the server task scheduler (WP-Cron) may be the cause. See also the [FAQ](/faq) and the [community forum](https://tainacan.discourse.group ':ignore').

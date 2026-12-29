# Testing Guide

This section describes the guide for integrity tests when installing or updating the Tainacan Plugin for WordPress:

## Flow for releasing an RC _(Release Candidate)_ version

These are the procedures for new versions of the Tainacan plugin to be validated beforehand by the community, so that the plugin is not sent to the WordPress repository with bugs:

1. Announce the RC in the [Tainacan community](https://tainacan.discourse.group) so that usage tests are carried out;
2. Run tests following the [Testing Guide](#plugin-testing-guide) below;
3. Fix any problems found and release a new RC _(Release Candidate)_ version until the tests find no problems.
4. From there, follow the steps to [release a new version](/dev/release.md) to WordPress.

## Plugin Testing Guide

This guide is meant for tests that check that the Tainacan Plugin features work properly and that its processes run.

> [!NOTE]
> Problems found can be reported as an [issue on GitHub](https://github.com/tainacan/tainacan/issues ":ignore") or in the Tainacan [community forum](https://tainacan.discourse.group ":ignore"). Some common errors, such as pages not loading, can be better described using the [tips on the FAQ page](/faq#i-think-i-found-an-error-how-should-i-proceed).

There are several kinds of tests that can be done to cover as many features as possible. They all start with these basic steps:

![Tainacan Admin menu](/_assets/images/release-testing-1-en.png ':class=alignright')

1. Go to the **WordPress dashboard** where your test version of the Tainacan plugin is installed and activated (usually, your site address + `/wp-admin`);
2. In the Tainacan menu, open **Others** and click **System check**;
3. Check that the installation meets the recommended requirements for the _Tainacan Plugin_ to work.
4. Download the log file with the download button, to **attach this information** to the Test Report.
5. In the left sidebar, click Tainacan:

- [x] Note how long the home screen takes to load;
- [x] Note whether every element of the page was displayed correctly;
- [x] Check these aspects again after finishing the processes below, to report any substantial change in screen loading time or incorrect display of elements.

Once this is done, choose a topic you want to test in depth. These guides are in Portuguese:

<div style="column-count: 2; column-width: 250px;">

- [Collections](/pt-br/testing-collections.md)
- [Taxonomies](/pt-br/testing-taxonomies.md)
- [Metadata](/pt-br/testing-metadata.md)
- [Filters](/pt-br/testing-filters.md)
- [Items](/pt-br/testing-items.md)
- [Faceted Search](/pt-br/testing-search.md)
- [Importers](/pt-br/testing-importers.md)
- [Exporters](/pt-br/testing-exporters.md)
- [Capabilities](/pt-br/testing-capabilities.md)
- [Gutenberg Blocks](/pt-br/testing-gutenberg-blocks.md)
- [Item Submission](/pt-br/testing-item-submission.md)

</div>

Active Tags adds a new option to free tagging taxonomies. If selected the taxonomy widget is replaced by a new jQuery enabled tag entry widget.

**Works with core Taxonomy module and Content Taxonomy module.**

This module came about through work on a site where some users found separating tags with commas confusing. Some users got it, and some didn't. This resulted in a site littered with concatenated tags. Wordpress has a similar tag entry mechanism where tags are entered separately. It has been implemented here using jQuery to rewrite the standard taxonomy entry form.

## What Active Tags Is NOT

Active Tags is NOT a module that creates, stores, selects, or any other action related to handling taxonomy or server side data. If you have an issue with taxonomy performance, storage, autocomplete, or anything else not related to the front end widget, please file an issue with your respective taxonomy module(Taxonomy or Content Taxonomy).

## What Active Tags Is

Active Tags is a pure JavaScript widget for changing how users enter taxonomy terms by piggy backing onto taxonomy modules, such as Taxonomy and/or Content Taxonomy. This keeps Active Tags simple and small.

This module is a field widget. That means to use the Active Tags style you need to set your field to use the "Active Tags autocomplete term widget (tagging)" widget.

## Configuration

* Edit the taxonomy reference field of a content type for a free tagging taxonomy to enable active tags.

admin/structure/types/manage/{content_type}/fields/{your_field}

* If you do not have a vocabulary, create one and check the active tags option.

## Customization

You can change the appearance of the tag display by overriding the active_tags.css file in your theme. To do this enter the following in your theme.info file:

  stylesheets[all][] = active_tags.css

then create a copy of active_tags.css within your theme folder.

## Differences to the last Drupal release

Active Tags for Backdrop includes the following patches:
* [#1371736 Active Tags typo: "CSV mode: Multiple tags with comma seperation"](https://www.drupal.org/project/active_tags/issues/1371736)
* [#2626802 JQuery: $.browser not supported past v1.9](https://www.drupal.org/project/active_tags/issues/2626802)
* [#2684609 Support non-core autocomplete widgets](https://www.drupal.org/project/active_tags/issues/2684609)
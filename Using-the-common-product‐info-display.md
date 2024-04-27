Starting with v3.7.0 of the template, _**all**_ `{_product_type}_info` pages' displays are rendered by the `tpl_product_info_display.php` module. The display-templates for each of the additional product_type pages:
- document_general_info
- document_product_info
- product_free_shipping_info
- product_music_info

... provide their "setup" and then
```php
require $template->get_template_dir('/tpl_product_info_display.php', DIR_WS_TEMPLATE, $current_page_base, 'templates') . '/tpl_product_info_display.php';
```

Each product_type page's template can _optionally_ provide the following "setup" for the display:
1. Set the variable `$html_id_prefix` to contain the page-identifying string used to prefix the HTML `id` attribute on various `<div>` elements, allowing product-type-specific styling to be applied.  If not supplied, the prefix used is `productInfo`.
2. Provide an override to the display of a product's "details" (like model-number, in-stock quantity, etc.), via a template file named `tpl_{info-page-name}_display_details.php`.  At this time, only the `product_music_info` page uses this override: `tpl_product_music_info_display_details.php`.
3. Identify an additional module to render information blocks below the ask-a-question block, indicated by the `$product_info_display_extra` variable.   At this time, only the `product_music_info` page provides this extra module, setting that variable to `/tpl_product_music_info_display_extra.php`.  Note that the leading `/` is required for the file to be successfully loaded!
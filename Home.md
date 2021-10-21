Welcome to the shopify-theme-log wiki!


Update the file `product-images.liquid` page at line 2

Original is 

`assign featured_media = product.selected_or_first_available_variant.featured_media | default: product.featured_media`

Change to

`assign featured_media = product.media[3] | default: product.featured_media`
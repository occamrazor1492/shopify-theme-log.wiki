Welcome to the shopify-theme-log wiki!


Update the file `product-images.liquid` page at line 2

Original is 

`assign featured_media = product.selected_or_first_available_variant.featured_media | default: product.featured_media`

Change to

`assign featured_media = product.media[3] | default: product.featured_media`


-----

`product-images.liquid` update line 50.

Orignall

`class="product__thumbs product__thumbs--{{ thumbnail_position }} product__thumbs-placement--{{ image_position }}{% if product.media.size == 1 %} medium-up--hide{% endif %} small--hide"`

I remove the small--hide class to let it show even when is on mobile.

-----

`theme.css.liquid`

line 9871, `display:block` to `display:none` to hide the ugly dot.
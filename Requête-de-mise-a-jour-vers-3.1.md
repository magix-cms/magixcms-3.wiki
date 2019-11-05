## champs SEO news, catégories et produits
### Pour les catégories :
```sql
ALTER TABLE `mc_catalog_cat_content`ADD`seo_title_cat`VARCHAR(180) NULL AFTER`caption_img`, ADD `seo_desc_cat`TEXT NULL AFTER`seo_title_cat`;
```
### Pour les produits :
```sql
ALTER TABLE `mc_catalog_product_content`ADD`seo_title_p`VARCHAR(180) NULL AFTER`content_p`, ADD `seo_desc_p`TEXT NULL AFTER`seo_title_p`;
```
### Pour les actualités :
```sql
ALTER TABLE `mc_news_content`ADD`seo_title_news`VARCHAR(180) NULL AFTER`caption_img`, ADD `seo_desc_news`TEXT NULL AFTER`seo_title_news`;
```
## Champs images
### Page
```sql
ALTER TABLE `mc_cms_page_content`  ADD `alt_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `content_pages`,  ADD `title_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `alt_img`,  ADD `caption_img` VARCHAR(125) NULL DEFAULT NULL  AFTER `title_img`;
```
### News
```sql
ALTER TABLE `mc_news_content`  ADD `alt_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `content_news`,  ADD `title_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `alt_img`,  ADD `caption_img` VARCHAR(125) NULL DEFAULT NULL  AFTER `title_img`;
```
### Catégorie
```sql
ALTER TABLE `mc_catalog_cat_content`  ADD `alt_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `content_cat`,  ADD `title_img` VARCHAR(70) NULL DEFAULT NULL  AFTER `alt_img`,  ADD `caption_img` VARCHAR(125) NULL DEFAULT NULL  AFTER `title_img`;
```
### Produit
```sql
ALTER TABLE `mc_catalog_product_img_content` ADD `caption_img` VARCHAR(125) NULL AFTER `title_img`;
```
### longname
```sql
ALTER TABLE `mc_catalog_product_content`  ADD `longname_p` VARCHAR(125) NULL DEFAULT NULL  AFTER `name_p`;
```
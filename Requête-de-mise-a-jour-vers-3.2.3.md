### Update mc_homecatalog for sort option:

```sql
ALTER TABLE `mc_homecatalog` ADD `sort_hc` SMALLINT(1) NOT NULL DEFAULT '0' AFTER `limit_hc`;
```

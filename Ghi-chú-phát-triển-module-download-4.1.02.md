## Cấu hình ai được đăng tài liệu theo chủ đề

```sql
ALTER TABLE `nv4_vi_download_categories` ADD `groups_upload` VARCHAR(255) NOT NULL DEFAULT '' AFTER `groups_download`;
```
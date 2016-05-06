Bài viết này liệt kê các thay đổi của module phiển bản 4.0.28
### Thêm cấu hình quyền xem trực tuyến
```sql
ALTER TABLE  `nv4_vi_download_categories` ADD  `groups_onlineview` VARCHAR( 255 ) NOT NULL DEFAULT  '' AFTER  `groups_view` ;
ALTER TABLE  `nv4_vi_download` ADD  `groups_onlineview` VARCHAR( 255 ) NOT NULL DEFAULT  '' AFTER  `groups_view` ;
```

### Thêm một số cấu hình module
```sql
INSERT INTO `nv4_vi_download_config` VALUES
        ('delfile_mode', '0'),
        ('structure_upload', 'Ym'),
        ('scorm_handle_mode', '0')
```

### Thêm phần file Scorm
```sql
ALTER TABLE  `nv4_vi_download` ADD  `scormpath` TEXT NOT NULL AFTER  `linkdirect` ;
```
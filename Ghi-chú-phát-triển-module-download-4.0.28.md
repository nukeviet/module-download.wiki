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
        ('scorm_handle_mode', '0'),
        ('fileserver', 0)
```

### Tách phần fileupload ra để quản lý
Thêm bảng mới
```sql
CREATE TABLE IF NOT EXISTS nv4_vi_download_files (
    file_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    download_id int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'ID file download',
    server_id smallint(5) unsigned NOT NULL DEFAULT '0' COMMENT 'ID fileserver hoặc 0 nếu là local',
    file_path varchar(255) NOT NULL DEFAULT '',
    scorm_path varchar(255) NOT NULL DEFAULT '',
    filesize int(11) NOT NULL DEFAULT '0',
    weight smallint(4) unsigned NOT NULL DEFAULT '0',
    status tinyint(1) unsigned NOT NULL DEFAULT '0',
    PRIMARY KEY (file_id),
    KEY download_id (download_id),
    KEY server_id (server_id)
)ENGINE=MyISAM
```
Bỏ fileupload
```sql
ALTER TABLE  `nv4_vi_download` DROP  `fileupload` ;
```
Các trường để thống kê
```sql
ALTER TABLE  `nv4_vi_download` ADD  `num_fileupload` SMALLINT( 4 ) UNSIGNED NOT NULL DEFAULT  '0' AFTER  `copyright` ,
ADD  `num_linkdirect` SMALLINT( 4 ) UNSIGNED NOT NULL DEFAULT  '0' AFTER  `num_fileupload` ;
```

### Thêm phần upload server
```sql
CREATE TABLE nv4_vi_download_server (
    server_id smallint(5) unsigned NOT NULL AUTO_INCREMENT,
    server_name varchar(250) NOT NULL DEFAULT '',
    upload_url varchar(255) NOT NULL DEFAULT '',
    access_key varchar(255) NOT NULL DEFAULT '',
    secret_key varchar(255) NOT NULL DEFAULT '',
    status tinyint(1) unsigned NOT NULL DEFAULT '0',
    UNIQUE KEY server_name (server_name),
    PRIMARY KEY (server_id)
)ENGINE=MyISAM
```

### Mở rộng bảng để hỗ trợ CSDL lớn
```sql
ALTER TABLE `nv4_vi_download` CHANGE `id` `id` INT(11) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `nv4_vi_download_report` CHANGE `fid` `fid` INT(11) UNSIGNED NOT NULL DEFAULT '0';
ALTER TABLE `nv4_vi_download_tags` CHANGE `did` `did` INT(11) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `nv4_vi_download_tags_id` CHANGE `did` `did` INT(11) UNSIGNED NOT NULL DEFAULT '0';
```
Đánh index (Câu lệnh này chạy rất lâu nếu CSDL lớn)
```sql
ALTER TABLE `nv4_vi_download` ADD INDEX `title` (`title`), ADD INDEX status (status), ADD INDEX uploadtime (uploadtime), ADD INDEX updatetime (updatetime)
```

## Tách bảng download detail
```sql
CREATE TABLE IF NOT EXISTS nv4_vi_download_detail (
    id int(11) unsigned NOT NULL,
    description mediumtext NOT NULL,
    linkdirect text NOT NULL,
    groups_comment varchar(255) NOT NULL,
    groups_view varchar(255) NOT NULL,
    groups_onlineview varchar(255) NOT NULL,
    groups_download varchar(255) NOT NULL,
    rating_detail varchar(255) NOT NULL,
    PRIMARY KEY (id)
)ENGINE=MyISAM
```

Xóa các trường ở bảng rows

```sql
ALTER TABLE `nv4_vi_download`
  DROP `description`,
  DROP `linkdirect`,
  DROP `groups_comment`,
  DROP `groups_view`,
  DROP `groups_onlineview`,
  DROP `groups_download`,
  DROP `rating_detail`;
```

### Để cập nhật các site đang có dữ liệu dùng các câu lệnh sau

```sql
INSERT INTO `nv4_vi_download_files` (`download_id`, `file_path`, `filesize`, `weight`, `status`)
SELECT `id`, `fileupload`, `filesize`, 1, 1 FROM `nv4_vi_download` 
WHERE `fileupload`!='';

INSERT INTO `nv4_vi_download_detail` (`id`, `description`, `linkdirect`, `groups_comment`, `groups_view`, `groups_onlineview`, `groups_download`, `rating_detail`)
SELECT `id`, `description`, `linkdirect`, `groups_comment`, `groups_view`, `groups_onlineview`, `groups_download`, `rating_detail`
FROM `nv4_vi_download`;
```

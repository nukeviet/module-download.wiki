1) Cập nhật các file mới

2) Nâng cấp dữ liệu bằng cách chạy đoạn SQL sau:
```
INSERT INTO `nv4_vi_download_config` (`config_name`, `config_value`) VALUES ('indexfile', 'viewcat_main_bottom');

ALTER TABLE `nv4_vi_download_categories` ADD `viewcat` VARCHAR( 100 ) NOT NULL DEFAULT 'viewcat_main_bottom' AFTER `groups_download` ;

`````


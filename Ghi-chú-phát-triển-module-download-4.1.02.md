## Cấu hình ai được đăng tài liệu theo chủ đề

```sql
ALTER TABLE `nv4_vi_download_categories` ADD `groups_addfile` VARCHAR(255) NOT NULL DEFAULT '4' AFTER `groups_download`;
```

```sql
INSERT INTO `nv4_vi_download_config` (`config_name`, `config_value`) VALUES 
        ('arr_dis_ad_author_name', '1'),
        ('arr_dis_ad_author_email', '1'),
        ('arr_dis_ad_author_url', '1'),
        ('arr_dis_ad_fileimage', '1'),
        ('arr_dis_ad_introtext', '1'),
        ('arr_dis_ad_description', '1'),
        ('arr_dis_ad_linkdirect', '1'),
        ('arr_dis_ad_filesize', '1'),
        ('arr_dis_ad_version', '1'),
        ('arr_dis_ad_copyright', '1'),
        ('arr_req_ad_author_name', '0'),
        ('arr_req_ad_author_email', '0'),
        ('arr_req_ad_author_url', '0'),
        ('arr_req_ad_fileimage', '0'),
        ('arr_req_ad_introtext', '0'),
        ('arr_req_ad_description', '0'),
        ('arr_req_ad_linkdirect', '0'),
        ('arr_req_ad_filesize', '0'),
        ('arr_req_ad_version', '0'),
        ('arr_req_ad_copyright', '0'),
        ('arr_dis_ur_author_name', '1'),
        ('arr_dis_ur_author_email', '1'),
        ('arr_dis_ur_author_url', '1'),
        ('arr_dis_ur_fileimage', '1'),
        ('arr_dis_ur_introtext', '1'),
        ('arr_dis_ur_description', '1'),
        ('arr_dis_ur_linkdirect', '1'),
        ('arr_dis_ur_filesize', '1'),
        ('arr_dis_ur_version', '1'),
        ('arr_dis_ur_copyright', '1'),
        ('arr_req_ur_author_name', '0'),
        ('arr_req_ur_author_email', '0'),
        ('arr_req_ur_author_url', '0'),
        ('arr_req_ur_fileimage', '0'),
        ('arr_req_ur_introtext', '0'),
        ('arr_req_ur_description', '0'),
        ('arr_req_ur_linkdirect', '0'),
        ('arr_req_ur_filesize', '0'),
        ('arr_req_ur_version', '0'),
        ('arr_req_ur_copyright', '0');
```
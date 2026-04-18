### Cấu hình chuyển alias về chữ thường

```
INSERT INTO nv4_vi_download_config (config_name, config_value) VALUES ('convert_alias_to_lower', '1');
```

### Thêm cấu hình captcha

```
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'download', 'captcha_area_comm', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'download', 'captcha_type_comm', 'captcha');
```
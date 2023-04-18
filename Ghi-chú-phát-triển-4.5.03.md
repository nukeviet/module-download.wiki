### Cấu hình chuyển alias về chữ thường

```
INSERT INTO nv4_vi_download_config (config_name, config_value) VALUES ('convert_alias_to_lower', '1');
```

### Thêm cấu hình captcha

```
$sql_create_module[] = 'INSERT INTO ' . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'captcha_area_comm', '1')";
$sql_create_module[] = 'INSERT INTO ' . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'captcha_type_comm', 'captcha')";
```
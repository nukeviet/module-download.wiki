## 1) Cập nhật các file mới

## 2) Nâng cấp dữ liệu bằng cách chạy đoạn SQL sau:
```
INSERT INTO `nv4_vi_download_config` (`config_name`, `config_value`) VALUES ('indexfile', 'viewcat_main_bottom');

INSERT INTO `nukeviet_nukeviet4_download`.`nv4_vi_download_config` (`config_name`, `config_value`) VALUES ('viewlist_type', 'list');

ALTER TABLE `nv4_vi_download_categories` ADD `viewcat` VARCHAR( 100 ) NOT NULL DEFAULT 'viewcat_main_bottom' AFTER `groups_download` ;

ALTER TABLE `nv4_vi_download_categories` ADD `numlink` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '3' AFTER `viewcat`;
`````

## 3. Thay đổi giao diện

1, Xóa **themes/ten-theme/modules/download/main_page.tpl**

2, Copy **themes/default/modules/download/viewcat_list.tpl**, **themes/default/modules/download/viewcat_main.tpl** và **themes/default/modules/download/viewcat_table.tpl** vào giao diện của bạn, với đường dẫn tương ứng.

3, Mở **themes/ten-theme/modules/download/viewfile.tpl**

Tìm
```
	<!-- BEGIN: introtext -->
	<div class="introtext">
		{ROW.description}
	</div>
	<!-- END: introtext -->
```

Thay bằng
```
			<!-- BEGIN: introtext -->
			<div class="introtext m-bottom">
				{ROW.description}
			</div>
			<p class="text-center"><button id="expand" class="btn btn-primary btn-xs">{LANG.expand}</button></p>
			<script>
				if( $.trim( $(".introtext").html() ).length <= 100 )
				{
					$('#expand').hide();
				}

				$('#expand').click(function() {
					if( $(this).hasClass('expand') ){
						$(this).removeClass('expand');
						$(this).html('{LANG.expand}');
					}
					else{
						$(this).addClass('expand');
						$(this).html('{LANG.collapse}');
					}
					$('.introtext').toggleClass("expand");
				});
			</script>
			<!-- END: introtext -->
```

Tìm
```
	<script type="text/javascript">
		var sr = 0;
		var file_your_rating = '{LANG.file_your_rating}';
		var rating_point = '{LANG.rating_point}';
		var id = '{ROW.id}';
	</script>
```

Thay bằng
```
	<script type="text/javascript">
		var sr = 0;
		var file_your_rating = '{LANG.file_your_rating}';
		var rating_point = '{LANG.rating_point}';
		var id = '{ROW.id}';

		$(document).ready(function() {
		    $("#pop").on("click", function() {
		       $('#imagepreview').attr('src', $('#imageresource').attr('src'));
		       $('#imagemodal').modal('show');
		    });

			$('.hover-star').rating({
				focus : function(value, link) {
					var tip = $('#hover-test');
					if (sr != 2) {
						tip[0].data = tip[0].data || tip.html();
						tip.html(file_your_rating + ': ' + link.title || 'value: ' + value);
						sr = 1;
					}
				},
				blur : function(value, link) {
					var tip = $('#hover-test');
					if (sr != 2) {
						$('#hover-test').html(tip[0].data || '');
						sr = 1;
					}
				},
				callback : function(value, link) {
					if (sr == 1) {
						sr = 2;
						$('.hover-star').rating('disable');
						nv_sendrating(id, value);
					}
				}
			});

			$('.hover-star').rating('select', rating_point);
		});
	</script>
```

4, Mở **themes/ten-theme/modules/download/viewcat_page.tpl**

Tìm
```
<!-- BEGIN: listsubcat -->
<div class="panel panel-default">
	<div class="panel-heading">
		<h4 class="panel-title"><a href="{listsubcat.link}">{listsubcat.title}</a></h4>
	</div>
	<!-- BEGIN: itemcat -->
	<div class="panel-body">
		<!-- BEGIN: image -->
		<div class="col-xs-12 col-md-4">
			<a href="{itemcat.more_link}"> <img src="{itemcat.imagesrc}" alt="{itemcat.title}" class="img-thumbnail" /> </a>
		</div>
		<!-- END: image -->
		<h4><a href="{itemcat.more_link}">{itemcat.title}</a></h4>
		<small>
			<em class="fa fa-eye">&nbsp;</em> {LANG.viewcat_view_hits} {itemcat.view_hits}
			<span class="count-down"><em class="fa fa-download">&nbsp;</em> {LANG.viewcat_download_hits} {itemcat.download_hits}</span>
		</small>
		<p>
			{itemcat.introtext}
		</p>
		<p class="pull-right">
			<a href="{itemcat.more_link}">{LANG.readmore}...</a>
		</p>
	</div>
	<!-- BEGIN: related -->
	<ul class="list-group">
		<!-- BEGIN: loop -->
		<li class="list-group-item">
			<a href="{loop.more_link}">{loop.title}</a>
			<div class="text-right"><em class="fa fa-download">&nbsp;</em> {LANG.viewcat_download_hits} {loop.download_hits}</div>
		</li>
		<!-- END: loop -->
	</ul>
	<!-- END: related -->
	<!-- END: itemcat -->
</div>
<!-- END: listsubca -->
```

Thay bằng
```
	<!-- BEGIN: viewcat_main -->{SUBCAT}<!-- END: viewcat_main -->

	<!-- BEGIN: viewcat_list -->
	<div class="text-center">{SUBCAT_DATA.title}</div>
	{SUBCAT}
	<!-- END: viewcat_list -->
```

5, Mở **themes/ten-theme/css/download.css**

Tìm
```
.block_download .introtext {
	font: normal 13px arial, verdana, sans-serif;
	padding: 10px 5px 5px 10px;
	text-align: justify
}
```

Thay bằng
```
.block_download .introtext {
	font: normal 13px arial, verdana, sans-serif;
	padding: 10px 5px 5px 10px;
	text-align: justify;
    max-height: 105px;
    overflow: hidden;
    -webkit-transition: all .5s ease-in-out;
    -moz-transition: all .5s ease-in-out;
    transition: all .5s ease-in-out;
}

.block_download div.expand {
    max-height: 900px;
}
```

Thêm cuối file
```
.viewcat_list .list-title{
	margin: 5px
}

.viewcat_list .list-content{
	border-top: 1px dotted #DDDDDD;
	margin: 0 5px 0 5px;
	padding: 5px 0 5px 0;
}

.viewcat_list .pagination{
	margin-top: 0
}

/* div table */
.divTable {
	width: 100%;
	display: table;
	border-collapse: collapse;
	border-spacing: 0;
}
.divTable .divTitle {
	display: table-caption;
	text-align: center;
	font-weight: bold;
	font-size: larger;
}
.divTable .divHeading {
	display: table-row;
	font-weight: bold;
	border-bottom-width: 2px;
}
.divTable .divHeading .Cell {
	border-bottom-width: 2px;
}
.divTable .Row {
	display: table-row;
}
.divTable .Row:nth-of-type(odd) {
    background-color: #f9f9f9;
}
.divTable .Row:hover {
	background-color: #f5f5f5;
	cursor: default
}
.divTable .Cell {
	display: table-cell;
	border: 1px solid #ddd;
	border-width: thin;
	padding: 8px;
}
```

6, Mở **themes/ten-theme/js/download.js**

Tìm và xóa
```
// Viewfile
$(document).ready(function() {
    $("#pop").on("click", function() {
       $('#imagepreview').attr('src', $('#imageresource').attr('src'));
       $('#imagemodal').modal('show');
    });

	$('.hover-star').rating({
		focus : function(value, link) {
			var tip = $('#hover-test');
			if (sr != 2) {
				tip[0].data = tip[0].data || tip.html();
				tip.html(file_your_rating + ': ' + link.title || 'value: ' + value);
				sr = 1;
			}
		},
		blur : function(value, link) {
			var tip = $('#hover-test');
			if (sr != 2) {
				$('#hover-test').html(tip[0].data || '');
				sr = 1;
			}
		},
		callback : function(value, link) {
			if (sr == 1) {
				sr = 2;
				$('.hover-star').rating('disable');
				nv_sendrating(id, value);
			}
		}
	});

	$('.hover-star').rating('select', rating_point);
});
```

7, Nếu tồn tại **themes/ten-theme/modules/download/theme.php**

Tìm
```
function theme_main_download( $array_cats, $list_cats, $download_config )
```

Thay bằng
```
function theme_viewcat_main( $viewcat, $array_cats )
```

Tìm
```
	$xtpl = new XTemplate( 'main_page.tpl', NV_ROOTDIR . '/themes/' . $module_info['template'] . '/modules/' . $module_file . '/' );
```

Thay bằng
```
	$xtpl = new XTemplate( $viewcat . '.tpl', NV_ROOTDIR . '/themes/' . $module_info['template'] . '/modules/' . $module_file . '/' );
```

Tìm
```
function theme_viewcat_download( $array, $download_config, $subs, $generate_page )
```

Thay bằng
```
function theme_viewcat_catmain( $viewcat, $array, $subs, $generate_page )
```

Trong hàm **theme_viewcat_catmain**, tìm
```
	global $global_config, $lang_module, $lang_global, $module_info, $module_name, $module_fil
```

Thay bằng
```
	global $global_config, $lang_module, $lang_global, $module_info, $module_name, $module_file, $download_config, $list_cats;
```

Trong hàm **theme_viewcat_catmain**, tìm
```
	#view cat
	if( ! empty( $subs ) )
	{
		$i = 1;
		foreach( $subs as $cat )
		{
			$cat['current'] = 'current-cat';
			$xtpl->assign( 'listsubcat', $cat );
			if( ! empty( $cat['posts'] ) )
			{
				//post in subcat
				$items = $cat['posts'];
				#parse the first items
				$thefirstcat = current( $items );
				$xtpl->assign( 'itemcat', $thefirstcat );
				if( ! empty( $thefirstcat['imagesrc'] ) )
				{
					$xtpl->parse( 'main.listsubcat.itemcat.image' );
				}
				foreach( $items as $item )
				{
					if( $item['id'] != $thefirstcat['id'] )
					{
						$xtpl->assign( 'loop', $item );
						$xtpl->parse( 'main.listsubcat.itemcat.related.loop' );
					}
				}
				$xtpl->parse( 'main.listsubcat.itemcat.related' );
				$xtpl->parse( 'main.listsubcat.itemcat' );
				//post in subcat
			}

			$xtpl->parse( 'main.listsubcat' );
			$i = 0;
		}
	}
```

Thay bằng
```
	// Hien thi chu de con
	if( ! empty( $subs ) )
	{
		if( $viewcat == 'viewcat_main_bottom' )
		{
			$xtpl->assign( 'SUBCAT', theme_viewcat_main( $viewcat, $subs ) );
			$xtpl->parse( 'main.viewcat_main' );
		}
		elseif( $viewcat == 'viewcat_list_new' )
		{
			foreach( $subs as $subcat )
			{
				if( !empty( $subcat['items'] ) )
				{
					$xtpl->assign( 'SUBCAT', theme_viewcat_list( $subcat['items'], '', $subcat ) );
					$xtpl->parse( 'main.viewcat_list' );
				}
			}
		}
	}
```

Thêm vào cuối file
```
/**
 * theme_viewcat_list()
 *
 * @param mixed $array_files
 * @param mixed $page
 * @param mixed $cat_data
 * @return
 */
function theme_viewcat_list( $array_files, $page = '', $cat_data = array() )
{
	global $global_config, $lang_module, $lang_global, $module_info, $module_name, $module_file, $my_head, $download_config;

	$viewcat = $download_config['viewlist_type'] == 'list' ? 'viewcat_list' : 'viewcat_table';

	$xtpl = new XTemplate(  $viewcat. '.tpl', NV_ROOTDIR . '/themes/' . $module_info['template'] . '/modules/' . $module_file . '/' );
	$xtpl->assign( 'LANG', $lang_module );
	$xtpl->assign( 'GLANG', $lang_global );
	$xtpl->assign( 'CAT', $cat_data );

	if( !empty( $array_files ) )
	{
		foreach( $array_files as $file )
		{
			$file['title0'] = nv_clean60( $file['title'], 30 );
			$xtpl->assign( 'FILE', $file );
			$xtpl->parse( 'main.loop' );
		}
	}

	if( !empty( $cat_data ) )
	{
		$xtpl->parse( 'main.cat_data' );
	}

	if( !empty( $page ) )
	{
		$xtpl->assign( 'PAGE', $page );
		$xtpl->parse( 'main.page' );
	}

	$xtpl->parse( 'main' );
	return $xtpl->text( 'main' );
}
```
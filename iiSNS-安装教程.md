安装方法
--------
需保证以下目录可读写

- common/cache
- frontend/runtime
- frontend/web/assets
- frontend/web/uploads
- backend/runtime
- backend/web/assets

###方法一：
下载解压后，访问目录下的requirements.php文件查看环境需求

把 common\config 目录下的 db.new.php 文件重命名为 db.php，并在该文件中配置数据库信息

将 install 目录下的“data.sql”文件导入数据库

配置好后，backend\web\为后台根目录，frontend\web\为前台根目录

用浏览器访问 backend\web\index.php 可配置站点信息

###方法二：
用浏览器访问 install ，按照提示进行安装。
├─backend                  后台
│  ├─assets
│  ├─config                应用配置
│  ├─controllers           控制器类
│  ├─messages              语言翻译
│  ├─models                模型类
│  ├─modules               模块
│  │  ├─forum               论坛模块
│  │  └─setting             系统设置模块
│  ├─runtime               Yii 在运行时生成的文件，例如日志和缓存文件
│  ├─views                 视图文件
│  │  ├─explore
│  │  ├─forum
│  │  ├─layouts
│  │  ├─site
│  │  └─user
│  └─web                   后台应用根目录，包含 Web 入口文件
│      ├─adminlte           AdminLTE 模板
│      ├─assets             Yii 发布的资源文件（javascript 和 css）
│      ├─css
│      ├─js
│      └─uploads
│          └─umeditor
├─common                   通用
│  ├─cache                 缓存出的文件
│  ├─components            组件
│  ├─config                通用配置
│  ├─mail
│  ├─models                通用模型
│  └─widgets               通用小部件
├─console                  控制台
│  ├─config
│  ├─controllers
│  ├─migrations
│  ├─models
│  └─runtime
├─environments
├─frontend
│  ├─assets
│  ├─components
│  ├─config                应用配置
│  ├─controllers           控制器类
│  ├─messages              语言翻译
│  ├─models                模型类
│  ├─modules               模块
│  │  ├─forum               论坛模块
│  │  ├─home                家模块
│  │  └─user                用户中心模块
│  ├─runtime               Yii 在运行时生成的文件，例如日志和缓存文件
│  ├─themes                主题（视图文件）
│  │  └─basic               基本主题
│  │      ├─explore         探索页面视图
│  │      ├─layouts         视图布局
│  │      ├─modules         模块视图
│  │      │  ├─forum         论坛
│  │      │  │  ├─assets      资源文件（CSS、JS等）
│  │      │  │  └─views       视图文件
│  │      │  ├─home          家
│  │      │  └─user          用户
│  │      │      ├─assets     资源文件（CSS、JS等）
│  │      │      └─views      视图文件
│  │      └─site
│  ├─web                   前台应用根目录，包含 Web 入口文件 
│  │  ├─assets             Yii 发布的资源文件（javascript 和 css）
│  │  ├─css                CSS文件
│  │  ├─images             图像
│  │  ├─js                 JS文件
│  │  └─uploads            应用上传目录
│  │      ├─forum
│  │      │  └─icon
│  │      │      └─default
│  │      ├─home
│  │      │  └─photo
│  │      ├─umeditor       使用umeditor时上传的目录
│  │      └─user           用户上传的目录
│  │          ├─xxxxx      xxxxx 表示用户ID，相册图片储存文件夹
│  │          └─avatar     用户上传头像存储文件夹
│  │              └─default 用户系统头像文件夹
│  └─widgets
├─install                  安装器
│  └─assets                 安装器资源文件
│      ├─css
│      └─js
├─tests                    各种测试的高级应用
└─vendor                   已经安装的 Composer 包，包括 Yii 框架自身
    ├─bin
    ├─bower
    ├─cebe
    │  └─markdown
    ├─composer
    ├─ezyang
    │  └─htmlpurifier
    ├─fzaninotto
    │  └─faker
    ├─imagine
    │  └─imagine
    ├─justinvoelker
    │  └─yii2-tagging
    │      └─css
    ├─phpspec
    │  └─php-diff
    ├─shiyang
    │  ├─yii2-infinite-scroll
    │  ├─yii2-login-widget
    │  ├─yii2-masonry
    │  ├─yii2-umeditor
    │  └─yii2-webuploader
    ├─swiftmailer
    │  └─swiftmailer
    └─yiisoft
        ├─yii2
        ├─yii2-bootstrap
        ├─yii2-codeception
        ├─yii2-composer
        ├─yii2-debug
        ├─yii2-faker
        ├─yii2-gii
        ├─yii2-imagine
        └─yii2-swiftmailer

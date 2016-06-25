Welcome to the ueditor-wp wiki!


 Ueditor1.4.3.3 for wordpress
 
  此版本为完整功能ueditor1_4_3_3-utf8-jsp版本。在wordpress4.5.2上测试，理论上是不支持wordpress3.3以下版本，由于百度官方在Ueditor1.4.3以上版本放弃支持ie6/ie7，在使用过程中请注意版本。
  
  使用说明：
  安装：请上传压缩包至插件目录解压后启用即可。
  卸载：请停用或删除插件目录下本文件夹。
  更新：理论上在百度官方下载ueditor1_4_3_3-utf8-jsp.zip解压将utf8-jsp该名ueditor，下载ueditor1_4_3_3-utf8-php.zip复制文件夹php到ueditor目录。
  
  改进及个性化：
  修改main.php里(H18--H40)相关选项。
  文件上传路径修改在ueditor/php/config.json 看说明修改相关路径即可。

  请修改ueditor目录下配置文件：ueditor.config.js相关选项，里面有详细注释。
  
  本插件个性化内容：（修改相关行数：H77指ueditor.config.js文件第77行。）
  1、（H77 ）修改初始化编辑器的内容：H77
  2、（H330）源码的查看方式,codemirror 是代码高亮，textarea是文本框,默认是codemirror
  3、（H350）webAppKey 百度应用的APIkey
  4、（H33 ）服务器统一请求接口路径serverUrl: URL + "php/controller.php"
  5、（H92 ） 初始化编辑器宽度、高度
  6、 (H99 )  自动保存相关
  7、（H296） 远程图片抓取到本地相关
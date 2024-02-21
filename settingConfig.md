# 浏览器设置配置信息
获取配置信息

```
const settingConfig = webview.Setting.settingConfig
```

设置浏览器

```
webview.Setting.settingConfig = {
	pullLoad: false, //下拉刷新
	videoPLay: false, //外部播放器打开
	...
}
```

详细配置信息

```
{
	pullLoad: false, //下拉刷新
	videoPLay: false, //外部播放器打开
	resLog: false, //是否记录资源日志
	dormancy: false, //后台窗口休眠
	downloadCurrent: 0, //下载器选择
	redirect: true, //是允许重定向
	clipboard: true, //访问剪切板
	defaultHome: { //默认主页
		title: '开源夸克主页',
		url: 'ScriptBrowser://html/quarkHomePage/index.html',
		uuid: 'eh34bx88',
		visible: true,
		active: true,
		parent: null
	}, //默认主页
	location: false,//开启定位
	cookies: false, //是否允许浏览器使用cookie
	clipboard: true, //访问剪切板
	timer: true, //使用定时器
	addScript: true, //动态添加脚本
	nonstandardTag: true, //添加非标准节点
	otherWebsite: false, //跳转第三方网站
	fingerprint: false, //指纹追踪
	autoDownload: false, //自动下载
	lastPage: true, //记录浏览器离开前的最后一个页面
	bingImage: false, //每日背景
	langCurrnt: 0, //默认语言
	blank: false, //全部新窗口打开页面
	language: [{
		label: '中文',
		code: 'zh-Hans'
	}, {
		label: 'English',
		code: 'en'
	}]
}
```
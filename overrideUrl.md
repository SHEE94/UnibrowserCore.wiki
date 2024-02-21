## 拦截url地址
```
webview.Setting.overrideUrl(wv:webview, url:string):boolean
```
在安装了setting插件后，可以通过 实例化后的 的```webview.Setting```调用setting插件

通过重写```overrideUrl```方法来拦截对应的url，返回一个布尔值，true则通过，false表示拦截

示例
```
webview.Setting.overrideUrl(wv, url) {
	//表示拦截带baidu的url地址
	if(url.indexOf('baidu')>-1){
		return false;
	}
	return true;
}
```
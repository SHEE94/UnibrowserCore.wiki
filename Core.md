## openNewWindow
打开新窗口
```
webview.openNewWindow(url,component)
```
要打开的```url```地址，```component```为要在那个组件或页面打开，如果只需要在单独的页面打开，可以在实例化的时候就传入,```new WebView(component)```;

## openBGWindow
在后台打开窗口

```
webview.openBGWindow(url, component)
```

## switchingWindow
切换活动窗口
```
/**
 * @description 切换活动窗口
 * @param {string} id 窗口的id
 */
webview.switchingWindow(id)
```

## getURL
获取当前活动的url地址
```
webview.getURL()
```

## loadURL
在当前活动窗口加载网络地址
```
webview.loadURL(url)
```

## closeWindow
关闭指定窗口
```
/**
 * @description 关闭指定窗口
 * @param {Object} id 窗口id
 */
webview.closeWindow(id)
```

## closeAllWindow
关闭所有窗口
```
webview.closeAllWindow()
```

## getScreenBitmap
获取指定窗口的截图
```
/**
 * @description 获取截图
 * @param {string} id webview的id
 */
webview.getScreenBitmap(id)
```

## installWebapp
将网页安装为应用
```
webview.installWebapp(options)
```

参数详情
```
{
	name: '安装名',
	icon: '图标',
	toast: '安装提示',
	extra: {
		'url': '要打开的链接'
	}
}
```

## getIco
获取网页图标
```
webview.getIco()
```

## setCookie
设置cookie
```
/**
 * 获取cookie
 * @param {String} name
 * @param {String} value
 * @param {Number} days
 * @param {String} path
 * @param {String} id 要添加到的窗口id，默认当前窗口
 */
webview.setCookie(name, value, days = 7, path = '/', id)
```

## getCookie
获取cookie
```
/**
 * 获取cookie
 * @param {Object} url 获取cookie的地址，默认当前网页
 * @param {Object} id 获取指定webview窗口
 */
webview.getCookie(url, id)
```
## getRES
获取嗅探资源

```
webview.getRES()
```

## plusInstall
安装插件
```
webview.plusInstall(plusFunc)
```
传入一个函数或对象，如果是对象，则该对象中必须包含一个```install```方法

## setActive
设置当前活动webview
```
webview.setActive(id)
```
传入对应webview的```id```

## checkedActiveWebview
检查当前活动的窗口,返回当前活动的窗口

```
webview.checkedActiveWebview()
```

## checkedVisibleWebview
查询当前显示的窗口
```
webview.checkedVisibleWebview()
```

## back
返回上一页

```
webview.back()
```

## forward
前进一页
```
webview.forward()
```

## show
显示网页
```
webview.show()
```

## hide
隐藏网页
```
webview.hide()
```

## webviews
后去所有webview窗口

```
const webviews = webview.webviews;
```
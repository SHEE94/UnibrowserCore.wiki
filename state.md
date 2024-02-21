# 浏览器状态管理

```
webview.state
```

设置状态数据,可通过```setData```方法传入一个对象

```
webview.state.setData({
	userinfo:{...}
})
```
或通过```.```运算符赋值
```
webview.state.data.userinfo = {...}
```

通过```webview.state.data```获取状态信息，如：
```
const userinfo = webview.state.data.userinfo;
console.log(userinfo)
```

监听数据变化,通过```watch```方法可以监听通过```setData```方法或直接赋值的数据
```
webview.state.watch('userinfo',(val)=>{
	console.log(val)
})
```

获取数据且监听数据

```
webview.state.getData('userinfo',(val)=>{
	console.log(val)
})
```
### 消息列队```messageQueuing```

添加消息列队
```
webview.state.messageQueuing.add(key,[])
```


处理消息列队
```
webview.state.messageQueuing.handler(key,callback)
```

清除消息列队

```
webview.state.messageQueuing.clear(key)
```
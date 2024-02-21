## 监听浏览器事件
引入监听事件类型```EVENT_TYPE```
```
	import { EVENT_TYPE } from '@/libs/browser.core.js'
	
```
示例：
```
webview.on(EVENT_TYPE['HISTORY-STATE'],(obj)=>{
	console.log('网页路由变化',obj)
})
```

| 事件名					|     说明					|  参数/值	|
| -------------				| :-----------:				| ----:		|
| ```['WEB-MESSAGE']```		| 网页数据					| Object	|
| ``` ['HISTORY-STATE'] ```	|   网页路由变化				|   Object	|
| ```['POST-MESSAGE']```	|   网页消息					|    Object	|
| ```['WEB-ACTION'']```		|   来自长按网页数据			|    Object	|
| ```['CREATE-WEBVIEW']```	|   创建窗口时发送消息		|    webview|
| ```['CLOSE-WINDOW']```	|   关闭窗口	时发送消息		|    webview|
| ```['CLOSE-WINDOW-ALL']```|   关闭所有窗口时发送消息	|    Object	|
| ```['loading']```			|   网页加载时发送消息		|    Object	|
| ```['ACTIVE-WEBVIEW']```	|   活动窗口变化				|    Object	|
| ```['WEBVIEW-RESOURCE']```|   嗅探资源发生变化时		|    Object	|
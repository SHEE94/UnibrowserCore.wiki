# 浏览器历史记录操作
该功能模块包含在了setting插件中

## 调用示例
```
webview.History.get()
```

## 获取浏览历史记录

```
webview.History.get()
```

## 添加历史记录
```
webview.History.add({url:string,title:string})
```

## 删除历史记录

```
//id从历史列表中的某一条
webview.History.del(id)
```

## 清空历史记录
```
webview.History.clear()
```

## 开启隐私模式
```
webview.History.privacyMode = true;
```
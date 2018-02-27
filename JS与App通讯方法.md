Welcome to the jsWebviewBridge wiki!

与原生App通讯使用的是[WebViewJavascriptBridge](https://github.com/marcuswestin/WebViewJavascriptBridge)

# 1.获取与原生通信的bridge
```javascript
const setupWebViewJavascriptBridge = function(callback) {
  if (window.WebViewJavascriptBridge) {
    return callback(window.WebViewJavascriptBridge)
  } else {
    document.addEventListener(
      'WebViewJavascriptBridgeReady',
      function() {
        callback(window.WebViewJavascriptBridge)
      },
      false
    )
  }
  if (window.WVJBCallbacks) {
    return window.WVJBCallbacks.push(callback)
  }
  window.WVJBCallbacks = [callback]
  var WVJBIframe = document.createElement('iframe')
  WVJBIframe.style.display = 'none'
  WVJBIframe.src = 'wvjbscheme://__BRIDGE_LOADED__'
  document.documentElement.appendChild(WVJBIframe)
  setTimeout(function() {
    document.documentElement.removeChild(WVJBIframe)
  }, 0)
}
```

可以包装成通过Promise调用：

```javascript
const getBridge = function() {
  return new Promise((reolve, reject) => {
    setupWebViewJavascriptBridge((bridge) => {
      if (!bridge) {
        return reject(new Error('无法获取bridge'))
      }
      resolve(bridge)
    })
  })
}
```

# 2.调用bridge
```javascript
getBridge().then(bridge => {
  // 在此处获取bridge
  // 可以通过bridge.registerHandler方法注册handler供App调用
  // 也可以通过bridge.callHandler方法调用App中提供的handler
}).catch(err => {

})
```

# 3.bridge的用法

## ①注册handler供App调用

```javascript
// registerHandler有两个参数，第一个是App中提供的handler名，第二个是返回数据的回调函数
// responseData为App返回的数据
// responseCallback为返回给App的数据
bridge.registerHandler("handlerName", function(responseData, responseCallback) { ... })
```

**示例：**
```javascript
bridge.registerHandler("showAlert", function(data) { alert(data) })
bridge.registerHandler("getCurrentPageUrl", function(data, responseCallback) {
	responseCallback(document.location.toString())
})
```

**应用场景：**

在H5中调用App的支付功能，用户支付完成后，App获取支付结果，然后调用js注册号的handler，将支付结果传给H5

```javascript
bridge.registerHandler('getPayResult', (res) => {
  try {
    let result = res
    if (typeof res == 'string') {
      result = JSON.parse(res)
    }
    console.log('获取支付结果', result)
  } catch (e) {
    alert(e)
  }
})
```

## ②调用App提供的handler

```javascript
// callHandler的第一个参数为调用App的handler名
// 第二个参数为发送的数据
// 第三个参数为App返回的数据
bridge.callHandler("handlerName", data)
// 或者
bridge.callHandler("handlerName", data, function responseCallback(responseData) { ... })
```

**示例：**
```javascript
bridge.callHandler("Log", "Foo")
bridge.callHandler("getScreenHeight", null, function(response) {
	alert('Screen height:' + response)
})
```

**应用场景：**

H5中获取App中的用户信息
```javascript
bridge.callHandler('getUser', {}, res => {
  try {
    let user
    if (typeof res === 'string') {
      user = JSON.parse(res)
    } else {
      user = res
    }
    console.log('获取用户成功', user)
  } catch (e) {
    alert('用户信息获取失败，请重新登录')
  }
})
```

# 4.在Vue中的应用
可以在`main.js`中调用`getBridge()`，在获取bridge后，执行
```javascript
Object.defineProperty(Vue.prototype, '$bridge', {
  value: bridge,
  writable: false
})
```
之后在每个组件中都可以通过`this.$bridge`来使用bridge

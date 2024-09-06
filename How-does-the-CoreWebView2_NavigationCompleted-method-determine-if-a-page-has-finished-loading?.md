Question: How does the CoreWebView2_NavigationCompleted method determine if a page has finished loading?

ChatGpt: 
```
The CoreWebView2_NavigationCompleted event in the Microsoft Edge WebView2 control is triggered when the WebView has completed a page navigation. This indicates that the main content of the webpage has been successfully loaded into the WebView.

The CoreWebView2_NavigationCompleted method determines if a page has finished loading through the following steps:

Completion of Navigation Request: This event is fired when a navigation request (e.g., webView.CoreWebView2.Navigate()) ends, whether it successfully loads or fails due to an error. It is also triggered if the navigation is canceled.

HTTP Status Code: The method checks the HTTP response status code to determine if the navigation was successful. For example, a 200 OK status code indicates successful page loading, whereas a 404 Not Found status code indicates that the page does not exist.

Loading Errors: If errors occur during the loading process, such as network timeouts or resource not found errors, the CoreWebView2_NavigationCompleted event will still fire but will have the IsSuccess property set to false and may include error codes.

It's important to note that this method does not guarantee that all page resources (like images, scripts, etc.) are fully loaded. It only indicates that the main HTML document has finished loading. For ensuring all resources are loaded, you might need to listen for other events, such as CoreWebView2.DOMContentLoaded, or use JavaScript to listen for the window.onload event.
```

----- 
----- 
----- 

问：CoreWebView2_NavigationCompleted这个方法是如何判断该页面是否load完成的？

ChatGPT:
```
CoreWebView2_NavigationCompleted 事件在 Microsoft Edge WebView2 控件中触发，当WebView完成页面导航时会调用此方法。这意味着网页的主要内容已经成功加载到WebView中。

CoreWebView2_NavigationCompleted 方法通过以下几个步骤来判断页面是否加载完成：

完成导航请求: 当导航请求（例如 webView.CoreWebView2.Navigate()）结束时，无论是成功加载还是因错误失败，都会触发此事件。如果导航被取消，也会触发此事件。

HTTP 状态代码: 该方法会根据 HTTP 响应状态码来判断导航是否成功。例如，如果收到 200 OK 的状态码，则表示页面加载成功。若为 404 Not Found，则表示导航到的页面不存在。

加载错误: 如果加载过程中发生错误，例如网络超时或找不到资源，CoreWebView2_NavigationCompleted 也会触发，但会带有 IsSuccess 属性标记为 false，并可能包含错误代码。

需要注意的是，这个方法并不意味着页面上所有的资源（如图片、脚本等）都已经完全加载，而是仅指导航到的主要HTML文档已经完成了加载。因此，如果你需要确保所有页面资源都加载完成，你可能需要监听其他事件，如 CoreWebView2.DOMContentLoaded 或使用JavaScript来监听 window.onload 事件。
```
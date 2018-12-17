# 控制台打印
1. ie11浏览器，js方法使用了console.log(),出现的情况是F12可以正常执行，关闭调试js方法不执行。正式环境应该移除console。
# js方法重名
1. 由于疏忽，js命名的方法与一个前端框架命名的JS方法重名，也出现了F12可以正常执行，关闭调试js方法不执行的情况。
# XMLHttpRequest
1. ajax多次相同url的请求会不生效,通常要在url后面加随机数。
2. [xmlhttprequest资源](http://www.w3school.com.cn/xml/xml_http.asp)
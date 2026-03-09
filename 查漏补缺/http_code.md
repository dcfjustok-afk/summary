HTTP 状态码分类

🧭 一、HTTP 状态码总体结构

HTTP 状态码是服务器对客户端请求的响应结果标识符，由 3 位数字组成，按首位数字分为五大类：

分类	范围	含义
1xx	100–199	信息性状态码，表示请求已接收，继续处理
2xx	200–299	成功类状态码，表示请求已成功被接收、理解并接受
3xx	300–399	重定向状态码，表示需要客户端进一步操作以完成请求
4xx	400–499	客户端错误，表示请求有问题（语法错误、权限不足等）
5xx	500–599	服务器错误，表示服务器处理请求时出错



⚙️ 二、1xx 信息响应类（了解）

这些状态码通常只在一些底层协议场景（如 HTTP/2、代理服务器）中使用。

状态码	名称	解释
100 Continue	继续	客户端应继续其请求（通常用于分块上传）
101 Switching Protocols	切换协议	服务器同意客户端的协议切换请求（如从 HTTP/1.1 升级到 WebSocket）
102 Processing	正在处理	WebDAV 扩展，表示请求正在被处理，但还没完成
103 Early Hints	早期提示	告诉客户端可以先加载资源（HTTP/2 推送场景）

💡 面试点：
101 常出现在 WebSocket 握手阶段（Upgrade: websocket）。



三、2xx 成功响应类（重点）

状态码	名称	解释
200 OK	成功	请求成功，最常见的状态码。响应体中通常包含请求的资源
201 Created	已创建	请求成功并且创建了新资源（常用于 POST 创建）
202 Accepted	已接受	请求已接收但尚未处理完成（异步任务）
203 Non-Authoritative Information	非授权信息	返回的信息来自第三方（缓存、代理）
204 No Content	无内容	请求成功但服务器不需要返回内容（常用于删除操作）
205 Reset Content	重置内容	要求客户端重置视图（表单清空等）
206 Partial Content	部分内容	用于分块下载（Range 请求）

⚡ 常见组合使用：

POST /user → 201 Created

DELETE /user/1 → 204 No Content

GET /file → 206 Partial Content （断点续传）



🔁 四、3xx 重定向响应类（重点）
状态码	名称	解释
300 Multiple Choices	多种选择	请求有多个可供选择的响应
301 Moved Permanently	永久重定向	资源已永久移动（浏览器缓存此结果）
302 Found	临时重定向	临时跳转（默认重定向 POST→GET）
303 See Other	查看其他位置	常用于重定向到另一个 URL（如表单提交后跳转成功页）
304 Not Modified	未修改	告诉客户端缓存可继续使用（协商缓存）
307 Temporary Redirect	临时重定向（请求方法保持）	与 302 类似但不会改动请求方法
308 Permanent Redirect	永久重定向（请求方法保持）	与 301 类似但保持方法一致

⚡ 面试高频：
301 vs 302 vs 307 vs 308 区别：

301：永久跳转，可能改变请求方法。

302：临时跳转，浏览器可能改成 GET。

307：临时跳转，但请求方法不变。

308：永久跳转，请求方法不变。




🚫 五、4xx 客户端错误类（高频）
状态码	名称	解释
400 Bad Request	错误请求	请求语法或参数错误（通用客户端错误）
401 Unauthorized	未授权	需要身份验证（JWT、Basic Auth等）
403 Forbidden	禁止访问	有身份但无权限访问资源
404 Not Found	未找到	资源不存在或路径错误
405 Method Not Allowed	方法不允许	请求方法不被支持（如 POST 了只能 GET 的接口）
406 Not Acceptable	不可接受	服务端无法返回客户端要求的格式
408 Request Timeout	请求超时	客户端请求超时
409 Conflict	冲突	请求与资源状态冲突（如重复注册）
410 Gone	已删除	资源永久被删除
413 Payload Too Large	请求体太大	上传文件超过服务器限制
414 URI Too Long	URL 太长	GET 请求参数过多
415 Unsupported Media Type	不支持的媒体类型	Content-Type 不被接受
429 Too Many Requests	请求过多	触发限流或防爬虫机制

⚡ 高频对比：

401 vs 403

401：未登录（无令牌 / 认证失败）

403：登录了，但没有权限

404 vs 410

404：资源不存在（可能以后会出现）

410：资源永久删除（不会再出现）



💥 六、5xx 服务器错误类（面试重点）
状态码	名称	解释
500 Internal Server Error	服务器内部错误	通用错误，代码异常最常见
501 Not Implemented	未实现	请求的方法未被服务器支持
502 Bad Gateway	网关错误	网关代理收到无效响应（Nginx <-> 上游服务）
503 Service Unavailable	服务不可用	服务器过载、维护中
504 Gateway Timeout	网关超时	代理未及时从上游服务得到响应
505 HTTP Version Not Supported	不支持的 HTTP 版本	请求的 HTTP 版本不被支持
507 Insufficient Storage	存储不足	WebDAV 扩展，服务器磁盘空间不足
511 Network Authentication Required	需要网络认证	例如需登录网络门户（酒店 Wi-Fi 登录页）

⚡ 高频面试题：

502 vs 504 区别

502: 网关收到无效响应

504: 网关等待超时（没收到响应）



🧩 七、浏览器行为 & 缓存相关状态码
状态码	含义	应用场景
200	请求成功，返回最新资源	普通访问
304	缓存命中（协商缓存）	If-Modified-Since / ETag
206	部分内容	断点续传
301/302/307/308	重定向	页面跳转、SEO优化
401/403	权限问题	登录态验证
429	频率限制	接口防爬、防滥用
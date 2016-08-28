# XMLHttpRequest对象
  XMLHttpRequest一开始只是微软浏览器提供的一个接口，后来各大浏览器纷纷效仿也提供了这个接口，再后来W3C对它进行了标准化，提出了 XMLHttpRequest标准。XMLHttpRequest标准又分为Level 1和Level 2。XMLHttpRequest Level 1主要存在以下缺点：
* 受同源策略的限制，不能发送跨域请求；
* 不能发送二进制文件（如图片、视频、音频等），只能发送纯文本数据；
* 在发送和获取数据的过程中，无法实时获取进度信息，只能判断是否完成；
  
# XMLHttpRequest使用
## 1 请求(Request)
###  1.1 open()方法
 open(method, url [, async = true [, username = null [, password = null]]])，
 * method:指定请求的方法名，取值有"CONNECT, DELETE, GET, HEAD, OPTIONS, POST, PUT, TRACE,  TRACK",大小写不敏感；
 * url：请求的路径；
 * async:是否异步，布尔值，true表示异步，false表示同步；
 * username:用户名，标识一个用户；
 * password:密码，标识一个用户的凭证；

###  1.2 设置request header
可以使用setRequestHeader(header, value)来设置一些请求的头部信息。
* 第一个参数header大小写不敏感，例如可以写成content-type，也可以写成Content-Type，甚至写成content-Type。
* setRequestHeader必须在open()方法之后，send()方法之前调用，否则会抛错InvalidStateError。
* setRequestHeader可以调用多次，最终的值不会采用覆盖override的方式，而是采用追加append的方式。
        
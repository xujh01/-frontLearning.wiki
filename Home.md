# XMLHttpRequest对象
  XMLHttpRequest一开始只是微软浏览器提供的一个接口，后来各大浏览器纷纷效仿也提供了这个接口，再后来W3C对它进行了标准化，提出了 XMLHttpRequest标准。XMLHttpRequest标准又分为Level 1和Level 2。XMLHttpRequest Level 1主要存在以下缺点：
* 受同源策略的限制，不能发送跨域请求；
* 不能发送二进制文件（如图片、视频、音频等），只能发送纯文本数据；
* 在发送和获取数据的过程中，无法实时获取进度信息，只能判断是否完成；

Level 2对Level 1 进行了改进，XMLHttpRequest Level 2中新增了以下功能：
* 可以发送跨域请求，在服务端允许的情况下；
* 支持发送和接收二进制数据；
* 新增formData对象，支持发送表单数据；
* 发送和获取数据时，可以获取进度信息；
* 可以设置请求的超时时间；

# XMLHttpRequest接口
 ` [Exposed=(Window,DedicatedWorker,SharedWorker)]

interface XMLHttpRequestEventTarget : EventTarget {
    // event handlers
    attribute EventHandler onloadstart;
    attribute EventHandler onprogress;
    attribute EventHandler onabort;
    attribute EventHandler onerror;
    attribute EventHandler onload;
    attribute EventHandler ontimeout;
    attribute EventHandler onloadend;
};

[Exposed=(Window,DedicatedWorker,SharedWorker)]

interface XMLHttpRequestUpload : XMLHttpRequestEventTarget {
};

enum XMLHttpRequestResponseType {
  "",
  "arraybuffer",
  "blob",
  "document",
  "json",
  "text"
};

[Constructor,
 Exposed=(Window,DedicatedWorker,SharedWorker)]
interface XMLHttpRequest : XMLHttpRequestEventTarget {
  // event handler
  attribute EventHandler onreadystatechange;

  // states
  const unsigned short UNSENT = 0;

  const unsigned short OPENED = 1;

  const unsigned short HEADERS_RECEIVED = 2;

  const unsigned short LOADING = 3;

  const unsigned short DONE = 4;

  readonly attribute unsigned short readyState;

  // request
  void open(ByteString method, USVString url);

  void open(ByteString method, USVString url, boolean async, optional USVString? username = null, optional USVString? password = null);

  void setRequestHeader(ByteString name, ByteString value);

           attribute unsigned long timeout;

           attribute boolean withCredentials;

  readonly attribute XMLHttpRequestUpload upload;

  void send(optional (Document or BodyInit)? body = null);

  void abort();

  // response
  readonly attribute USVString responseURL;

  readonly attribute unsigned short status;

  readonly attribute ByteString statusText;

  ByteString? getResponseHeader(ByteString name);

  ByteString getAllResponseHeaders();

  void overrideMimeType(DOMString mime);

           attribute XMLHttpRequestResponseType responseType;

  readonly attribute any response;

  readonly attribute USVString responseText;

  [Exposed=Window] readonly attribute Document? responseXML;
};`

# XMLHttpRequest使用
## 1 请求(Request)
###  1.1 open()方法
 open(method, url [, async = true [, username = null [, password = null]]])，设置请求的方法名，请求的url和异步标志。
 * method:指定请求的方法名，取值有"CONNECT, DELETE, GET, HEAD, OPTIONS, POST, PUT, TRACE,  TRACK",大小写不敏感；
 * url：请求的路径；
 * async:表示请求是否异步，布尔值，true表示异步请求，false表示同步请求。当请求为同步请求时，有如下限制：
   + xhr.timeout必须为0
   + xhr.withCredentials必须为false
   + xhr.responseType必须为""(注意"text"也不允许）
 * username:用户名，标识一个用户；
 * password:密码，标识一个用户的凭证；

###  1.2 设置request header
可以使用setRequestHeader(header, value)来设置一些请求的头部信息。
* 第一个参数header大小写不敏感，例如可以写成content-type，也可以写成Content-Type，甚至写成content-Type。
* setRequestHeader必须在open()方法之后，send()方法之前调用，否则会抛错InvalidStateError。
* setRequestHeader可以调用多次，最终的值不会采用覆盖override的方式，而是采用追加append的方式。

### 1.3 设置请求的超时时间
通过设置timeout属性来设置请求的超时时间，主动结束终止请求。
* 单位：milliseconds 毫秒。
* 默认值：0，即不设置超时。
* 从请求开始算起，若超过timeout时间请求还没有结束（包括成功或失败），则会触发ontimeout事件，主动结束该请求。
* 请求开始是指调用send()方法的时刻，可以在send()之后再设置timeout值，但是计时起点还是调用send()方法的时刻。
* 请求结束是指onloadend事件触发的时刻。
* 当请求为同步请求时，timeout的值必须设置为0，否则会抛错。

### 1.4 send()方法
 send([body = null]),发送请求，参数data用于设置请求体(request entity body)。
* body可选类型有"ArrayBuffer,Blob,Document,string,FormData,null"。
* 当请求方法是GET或HEAD的时候，body参数的值会被忽略。
* body参数的数据类型会影响请求头部content-type的默认值：
   + 如果body是 Document 类型，同时也是HTML Document类型，则content-type默认值为text/html;charset=UTF-8;否则为application/xml;charset=UTF-8；
   + 如果body是 DOMString 类型，content-type默认值为text/plain;charset=UTF-8；
   + 如果body是 FormData 类型，content-type默认值为multipart/form-data; boundary=[xxx]
   + 如果body是其他类型，则不会设置content-type的默认值
* 在断网状态下调用send()方法，会抛错，抛错后程序不会继续执行后面的代码，所用调用send()方法时，应该用try-catch捕捉错误。

    `try{`
         `xhr.send(body);`
    `}catch(e){`
         `//do something`
    `}`

### 1.5 请求的当前状态readyState
属性readyState表示请求的当前状态，是只读属性，总共有5种状态，每种状态对应一个整数值。每次readyState的值发生变化时，都会触发xhr.onreadystatechange事件。
* UNSENT(0):       初始状态，未打开，此时xhr对象被成功构造，open()方法还未被调用
* OPENED (1):	  已打开，未发送，open()方法已被成功调用，send()方法还未被调用。注意：只有xhr处于OPENED状态，才能调用xhr.setRequestHeader()和xhr.send(),否则会报错
* HEADERS_RECEIVED (2):	    已获取响应头，send()方法已经被调用, 响应头和响应状态已经返回
* LOADING (3):	      正在下载响应体，响应体(response entity body)正在下载中，此状态下通过xhr.response可能已经有了响应数据
* DONE(4):             整个数据传输过程结束，不管本次请求是成功还是失败

### 1.6 withCredentials属性
    当浏览器在发送跨域请求的时候，该属性用于确定浏览器能否发送认证信息（credentials），例如"cookies"。属性值为true时，可以发送；为false时，不能发送，默认值为false.
    cookies也是一种认证信息，在跨域请求中，client端必须手动设置withCredentials=true，且server端必须设置response header中Access-Control-Allow-Credentials的值为true），这样浏览器才会自动将cookie加在request header中。另外要注意一点，server端一定不能将Access-Control-Allow-Origin设置为*，否则就会面临攻击危险。

## 2 response(响应）
### 1.1 获取响应的http状态码
    获取http状态的属性有status和statusText,前者是数字形式，后者是文本形式。
* 如果当前请求状态为UNSENT或OPEND，返回为0
* 如果请求失败，返回0
* 其他情况，返回http状态码

### 1.2 获取响应头部（response header）
    获取响应头部的方法有两个：getAllResponseHeaders和getResponseHeader。
* getAllResponseHeaders是获取 response 中**限制以外**（即被视为safe）的所有header字段，不是全部字段。
* getResponseHeader是获取response 中**限制以外**的某个指定 header 字段的值，否则会抛Refused to get unsafe header的错误。另外header参数不区分大小写。

### 1.3 指定response的数据类型
    指定响应的数据类型（content-type）方法两种：调用overrideMimeType(type)和设置responseType属性。
*  overrideMimeType()是XMLHttpRequest level 1 提供的方法，responseType是XMLHttpRequest level 2 新增的属性，用来取代overrideMimeType()，overrideMimeType()能做到的responseType都能做到。
*  responseType可以设置以下值：
   + "": String字符串，默认值（即不设置responseType）;
   + "text": String字符串;
   + "document":Document对象,希望返回 XML 格式数据时使用;
   + "json":javascript 对象，存在兼容性问题，IE10/IE11不支持;
   + "blob":Blob对象(BLOB (binary large object)，表示二进制大对象,用于文件的二进制传输，构造函数 new Blob(arraybuffer,type)
   + "arraybuffer":ArrayBuffer对象(ArrayBuffer表示二进制数据的原始缓冲区，该缓冲区用于存储各种类型化数组的数据,简单来说就是装着2进制数据的对象，与Blob的区别：可以用ArrayBuffer生成Blob)
* 如果当前请求状态为LOADING或DONE，调用overrideMimeType()或设置responseType抛错。

### 1.4 获取响应(response)数据
XMLHttpRequest提供了3个属性来获取请求返回的数据，分别是：response、esponseText、responseXML。
* response
  + 默认值：空字符串""
  + 当请求完成时，此属性才有正确的值
  + 请求未完成时，此属性的值可能是""或者 null，具体与 responseType有关：当responseType为""或"text"时，值为""；responseType为其他值时，值为 null
* responseText
  + 默认值为空字符串""
  + 只有当 responseType 为"text"、""时，xhr对象上才有此属性，此时才能调用responseText，否则抛错
  + 只有当请求成功时，才能拿到正确值。以下2种情况下值都为空字符串""：请求未完成、请求失败
* responseXML
  + 默认值为 null
  + 只有当 responseType 为"text"、""、"document"时，xhr对象上才有此属性，此时才能调用xhr.responseXML，否则抛错
  + 只有当请求成功且返回数据被正确解析时，才能拿到正确值。以下3种情况下值都为null：请求未完成、请求失败、请求成功但返回数据无法被正确解析时

## 3 事件
xhr相关事件有很多，下面是XMLHttpRequest接口定义代码：

`interface XMLHttpRequestEventTarget : EventTarget {`

  `// event handlers`
  `attribute EventHandler onloadstart;`

  `attribute EventHandler onprogress;`

  `attribute EventHandler onabort;`

  `attribute EventHandler onerror;`

  `attribute EventHandler onload;`

  `attribute EventHandler ontimeout;`

  `attribute EventHandler onloadend;`

`};`

`interface XMLHttpRequestUpload : XMLHttpRequestEventTarget {`

`};`

`interface XMLHttpRequest : XMLHttpRequestEventTarget {`

  `// event handler`
  `attribute EventHandler onreadystatechange;`

  `readonly attribute XMLHttpRequestUpload upload;`
`};`

1. XMLHttpRequestEventTarget接口定义了7个事件：
   + **onloadstart**：调用xhr.send()方法后立即触发，若xhr.send()未被调用则不会触发此事件。
   + **onprogress**： xhr.upload.onprogress在上传阶段(即xhr.send()之后，xhr.readystate=2之前)触发，每50ms触发一次；xhr.onprogress在下载阶段（即xhr.readystate=3时）触发，每50ms触发一次。
   + **onabort**：当调用xhr.abort()后触发
   + **ontimeout**：xhr.timeout不等于0，由请求开始即onloadstart开始算起，当到达xhr.timeout所设置时间请求还未结束即onloadend，则触发此事件。
   + **onload**： 当请求成功完成时触发，此时xhr.readystate=4。
   + **onloadend**：当请求结束（包括请求成功和请求失败）时触发。
   + **onerror**: 在请求过程中，若发生Network error则会触发此事件（若发生Network error时，上传还没有结束，则会先触发xhr.upload.onerror，再触发xhr.onerror；若发生Network error时，上传已经结束，则只会触发xhr.onerror）。注意，只有发生了网络层级别的异常才会触发此事件，对于应用层级别的异常，如响应返回的xhr.statusCode是4xx时，并不属于Network error，所以不会触发onerror事件，而是会触发onload事件。
2. 每一个XMLHttpRequest里面都有一个upload属性，而upload是一个XMLHttpRequestUpload对象。
3. XMLHttpRequest和XMLHttpRequestUpload都继承了同一个XMLHttpRequestEventTarget接口，所以xhr和xhr.upload都有第一条列举的7个事件
4. onreadystatechange是XMLHttpRequest独有的事件

  **onreadystatechange**:每当xhr.readyState改变时触发；但xhr.readyState由非0值变为0时不触发。

总结：xhr一共有8个相关事件：7个XMLHttpRequestEventTarget事件+1个独有的onreadystatechange事件；而xhr.upload只有7个XMLHttpRequestEventTarget事件。

### 事件触发顺序
当请求一切正常时，相关的事件触发顺序如下：

1. 触发xhr.onreadystatechange(之后每次readyState变化时，都会触发一次)

2. 触发xhr.onloadstart
   //上传阶段开始(如果send(data)中的data不为null)：

3. 触发xhr.upload.onloadstart

4. 触发xhr.upload.onprogress

5. 触发xhr.upload.onload

6. xhr.upload.onloadend
   //上传结束：

7. 触发xhr.onprogress

8. 触发xhr.onload

9. 触发xhr.onloadend

### 发生abort/timeout/error异常的处理
在请求的过程中，有可能发生 abort/timeout/error这3种异常。一旦发生这些异常，后续处理如下：

1. 一旦发生abort或timeout或error异常，先立即中止当前请求

2. 将 readystate 置为4，并触发 xhr.onreadystatechange事件

3. 如果上传阶段还没有结束，则依次触发以下事件：
   + xhr.upload.onprogress
   + xhr.upload.[onabort或ontimeout或onerror]
   + xhr.upload.onloadend

4. 触发 xhr.onprogress事件

5. 触发 xhr.onabort或ontimeout或onerror]事件

6. 触发xhr.onloadend 事件



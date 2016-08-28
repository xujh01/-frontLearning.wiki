# XMLHttpRequest对象
  XMLHttpRequest一开始只是微软浏览器提供的一个接口，后来各大浏览器纷纷效仿也提供了这个接口，再后来W3C对它进行了标准化，提出了 XMLHttpRequest标准。XMLHttpRequest标准又分为Level 1和Level 2。XMLHttpRequest Level 1主要存在以下缺点：
* 受同源策略的限制，不能发送跨域请求；
* 不能发送二进制文件（如图片、视频、音频等），只能发送纯文本数据；
* 在发送和获取数据的过程中，无法实时获取进度信息，只能判断是否完成；
# XMLHttpRequest使用
    function sendAjax() {
        //创建XMLHttpRequest对象
        var xhr = new XMLHttpRequest();
        //设置超时时间
        xhr.timeout=3000;
        
        
    }
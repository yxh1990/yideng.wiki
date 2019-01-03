1.前端跨域解决方案
  
2.浏览器同源策略
  域名 协议 端口都相同
  为了保证用户信息的安全 防止恶意的网站窃取数据
  cookie            20KB
  localstorage      5M
  IndexDB           50M
  webSQL            50M
  提交表单不受同源策略的限制 导致出现跨站脚本攻击

3.处理跨域的HTML标签
   script  iframe  img